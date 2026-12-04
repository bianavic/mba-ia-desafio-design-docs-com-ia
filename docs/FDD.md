# FDD — Sistema de Webhooks de Notificação de Pedidos

## 0. Metadados

| Campo | Valor |
| --- | --- |
| **Autor** | bianavic |
| **Status** | Rascunho |
| **Data** | 2026-12-04 (revisado em 2026-12-04) |
| **RFC** | [RFC — Sistema de Webhooks de Notificação de Pedidos](RFC.md) |
| **ADRs** | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) · [ADR-002](adrs/ADR-002-worker-separado-com-polling.md) · [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) · [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) · [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) · [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes.md) |

**Nota de leitura.** Este documento diz como construir a feature. O porquê de cada decisão está nos ADRs, e aqui cada decisão aparece só com a consequência para a implementação. Marcadores:

- **(a criar)**: arquivo, tabela, script ou rota que não existe hoje (`src/worker.ts`, `src/modules/webhooks/`, as tabelas `webhook_outbox` e `webhook_dead_letter`, o script `npm run worker`).
- **Proposta do FDD**: nome de implementação que a reunião não fixou (código de erro, evento de log, nome de arquivo). São só nomes; valores e políticas não entram nessa marca.
- **em aberto (Q-Fnn)**: as fontes não decidem. Cada item tem uma linha em "Questões em aberto" (seção 14).
- **(ilustrativo)**: UUIDs, datas, nomes de campos e valores de exemplo que a reunião não definiu.

## 1. Contexto e motivação técnica

Hoje o status do pedido muda em `OrderService.changeStatus`, `src/modules/orders/order.service.ts:126-179`, na seguinte ordem:

1. `PATCH /api/v1/orders/:id/status` chega em `order.routes.ts:19-23` e segue para `OrderController.changeStatus` (`src/modules/orders/order.controller.ts:38-46`).
2. `changeStatus` abre `this.prisma.$transaction(async (tx) => ...)` (`order.service.ts:131`), sem opções.
3. Lê o pedido com os itens (`:132-135`) e rejeita pedido inexistente (`NotFoundError`, `:136`), status igual ao atual (`ConflictError` com `INVALID_STATUS_TRANSITION`, `:140-146`) e transição não permitida (`InvalidStatusTransitionError`, `:147-149`).
4. Ajusta estoque: debita em PENDING→PAID (`:151-153`) e repõe em cancelamento vindo de PAID ou PROCESSING (`:154-156`), segundo `src/modules/orders/order.status.ts:24-37`.
5. Atualiza `orders` (`:158`) e insere em `order_status_history` (`:159-167`).
6. Relê o pedido com itens, histórico e cliente (`:169-177`) e devolve o resultado.

Três clientes B2B pediram notificação quando o status dos seus pedidos muda, porque hoje consultam `GET /orders` periodicamente ([09:00] Marcos). O que a feature acrescenta a esse fluxo é um registro na tabela de outbox dentro da mesma transação do passo 5.

**Por que a chamada HTTP ao cliente não pode ficar dentro dessa transação.** Um HTTP call no meio da transação faz um cliente lento travar a mudança de status de outros pedidos, e um cliente fora do ar não permite desfazer a mudança já feita ([09:04] Bruno; [09:06] Diego). A chamada sai da transação e é feita pelo worker (seção 5).

**Divergências entre transcrição e código.** Cada linha descreve o código como ele está hoje.

| Assunto | Transcrição | Código hoje | Efeito na implementação |
| --- | --- | --- | --- |
| Estoque na transição | a transação "decrementa stock_quantity" ([09:04] Bruno) | débito só em PENDING→PAID e reposição só no cancelamento vindo de PAID ou PROCESSING (`src/modules/orders/order.status.ts:24-37`) | a regra de estoque não muda; o evento de status não depende dela |
| `customer_id` | "Customer_id implícito do JWT" ([09:31] Marcos), corrigido para body ou path ([09:32] Larissa) | o JWT traz só `sub`, `email` e `role` (`src/middlewares/auth.middleware.ts:19-25`); não há relação `User`↔`Customer` (`prisma/schema.prisma:25-54`) | posse de webhook por customer não é verificável pelo código (Q-F06, Q-F20) |
| Error middleware | "trata AppError, Zod e Prisma" e pega os erros do módulo "sem precisar mudar nada" ([09:29] Bruno) | trata Prisma só em P2002 e P2025 (`src/middlewares/error.middleware.ts:37-53`); o resto vira 500 (`:56-64`) | falha de escrita na outbox chega ao cliente como 500 `INTERNAL_SERVER_ERROR` |
| Códigos `WEBHOOK_*` | mesmo padrão das classes existentes ([09:28] Bruno) | `NotFoundError`, `ValidationError`, `UnauthorizedError` e `ForbiddenError` fixam o código (`src/shared/errors/http-errors.ts:9-31`) | a seção 7 indica a classe usada por código |
| Prefixo das rotas | `POST /admin/webhooks/dead-letter/:id/replay` ([09:18] Diego) e `GET /webhooks/:id/deliveries` ([09:34] Marcos) | todos os routers ficam sob `/api/v1` (`src/app.ts:67`); não existe `/admin` | caminhos finais em Q-F21 |
| Role ADMIN | o replay exige ADMIN ([09:36] Sofia) | `POST /api/v1/auth/register` é público e aceita `role` no corpo (`src/modules/auth/auth.routes.ts:10`; `src/modules/auth/auth.schemas.ts:7`) | o gate de ADMIN depende de Q-F25 |
| Nomes e formato | colunas em snake_case (`stock_quantity`, `created_at`, [09:08] Diego); payload em snake_case ([09:43] Diego) | colunas em camelCase, como `stockQuantity` (`prisma/migrations/20260519182739_init/migration.sql:38`) e `createdAt` (`:60`); API em camelCase (`src/modules/orders/order.schemas.ts:18-21`) | payload em snake_case é contrato novo (seção 6.8); nomes das colunas novas em Q-F17 |
| UUID | "Tudo é uuid" ([09:51] Larissa) | `OrderNumberSequence` usa `Int` (`prisma/schema.prisma:133-138`) | tabelas novas usam UUID `CHAR(36)` |
| Ordem por `created_at` | um único worker processa em ordem de `created_at` ([09:12] Diego) | precisão `DATETIME(3)` e ids UUID aleatórios, sem desempate (`prisma/schema.prisma:75`; `prisma/migrations/20260519182739_init/migration.sql:60`) | desempate de linhas no mesmo milissegundo em Q-F03 |

## 2. Objetivos técnicos

| ID | Objetivo verificável | Origem |
| --- | --- | --- |
| OT-01 | Gravar o evento na outbox na mesma transação de `changeStatus`: se a transação commita, o evento existe; se dá rollback, o evento some junto. | [09:06] Diego; [09:40] Bruno |
| OT-02 | Nenhuma chamada HTTP ao cliente ocorre dentro da transação de mudança de status. | [09:04] Bruno; [09:06] Diego |
| OT-03 | Entregar o evento em menos de 10 s de ponta a ponta, com polling de 2 s no worker. | [09:02] Marcos; [09:09] Diego |
| OT-04 | Tratar como falha qualquer chamada sem resposta em 10 s. | [09:42] Diego |
| OT-05 | Fazer o envio inicial e 5 retentativas, com intervalos de 1 min, 5 min, 30 min, 2 h e 12 h após cada falha; depois da 5ª retentativa com falha, mover o evento para a DLQ. | [09:17] Larissa; [09:17] Diego |
| OT-06 | Assinar o corpo com HMAC-SHA256 usando uma secret por endpoint, com rotação e grace period de 24 h. | [09:22] Sofia |
| OT-07 | Entregar com at-least-once, com `X-Event-Id` idêntico entre as tentativas do mesmo evento. | [09:26] Larissa; [09:25] Diego |
| OT-08 | Não enviar payload acima de 64 KB e tratar o caso como erro. | [09:24] Larissa |
| OT-09 | Permitir o replay de DLQ só para ADMIN, com registro de quem executou. | [09:36] Sofia |
| OT-10 | Rodar o worker como processo separado da API, com um único worker, e manter a ordem por `order_id`. | [09:11] Diego; [09:13] Larissa |
| OT-11 | Reusar `AppError`, Pino, o error middleware, o padrão de módulos, os schemas Zod e o `requireRole`, com códigos `WEBHOOK_`. | [09:30] Larissa; [09:28] Bruno |

## 3. Escopo e exclusões

**Dentro do escopo:**

- Tabela de outbox (`webhook_outbox`), tabela de DLQ (`webhook_dead_letter`), tabela de configuração de webhook e registro do histórico de entregas, com local em aberto (Q-F08) (seção 4).
- Inserção do evento em `changeStatus`, na mesma transação, com filtro por status de cada webhook ([09:34] Bruno; [09:40] Bruno).
- Worker em processo separado, com polling de 2 s, entry-point `src/worker.ts` e script `npm run worker` (a criar) ([09:11] Larissa).
- Retry com backoff, DLQ e replay manual por ADMIN ([09:17] Larissa; [09:18] Diego; [09:36] Larissa).
- CRUD de configuração (POST, GET, PATCH, DELETE), rotação de secret e histórico de entregas ([09:31] Marcos; [09:33] Bruno; [09:21] Sofia; [09:34] Marcos).
- HMAC-SHA256 sobre o corpo, secret por endpoint e URL `https` ([09:22] Sofia; [09:23] Sofia).
- Limite de 64 KB, timeout de 10 s e entrega at-least-once com `X-Event-Id` ([09:24] Larissa; [09:42] Diego; [09:26] Larissa).
- Módulo `src/modules/webhooks` (a criar) com prefixo `WEBHOOK_` nos códigos de erro ([09:27] Bruno; [09:29] Larissa).

**Fora do escopo.** Os itens abaixo não viram requisito. A situação segue a reunião.

| Item | Situação | Origem |
| --- | --- | --- |
| Webhooks de entrada (cliente enviando para a plataforma) | Fora de escopo | [09:02] Marcos; [09:03] Sofia |
| Disparo síncrono do HTTP dentro do service de orders | Descartado; ver [ADR-001](adrs/ADR-001-outbox-no-mysql.md) | [09:04] Bruno; [09:06] Diego |
| Redis Streams ou Redis Cluster para a fila | Descartado; ver [ADR-001](adrs/ADR-001-outbox-no-mysql.md) | [09:07] Larissa; [09:07] Diego |
| Arquivamento das linhas entregues da outbox (~30 dias) | Fora do escopo desta feature (Q-F30) | [09:08] Diego |
| Trigger de banco para acordar o worker | Descartado; ver [ADR-002](adrs/ADR-002-worker-separado-com-polling.md) | [09:09] Bruno; [09:09] Diego |
| Worker no mesmo processo da API | Descartado; ver [ADR-002](adrs/ADR-002-worker-separado-com-polling.md) | [09:11] Diego |
| Múltiplos workers (partição por `order_id` ou lock pessimista) | Adiado (Q-F31) | [09:13] Diego |
| Garantia de ordenação global | Não garantida; só por order_id com um worker. Descartado. | [09:13] Larissa |
| Retry indefinido com backoff | Descartado; ver [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) | [09:15] Diego |
| Apenas 3 tentativas | Descartado; ver [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) | [09:16] Bruno; [09:16] Diego; [09:17] Larissa |
| DLQ como status `failed` na própria outbox | Descartado; ver [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) | [09:17] Larissa; [09:18] Diego |
| Secret global da plataforma | Descartado; ver [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) | [09:21] Sofia |
| Truncar payload acima do limite | Descartado | [09:23] Sofia; [09:24] Larissa |
| Garantia exactly-once | Descartado; ver [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) | [09:25] Diego |
| Email ao cliente quando o webhook falha repetidamente | Adiado (próxima fase; Q-F32) | [09:37] Larissa; [09:38] Marcos |
| Endurecer as permissões do CRUD de webhooks | Adiado (Q-F06) | [09:37] Sofia |
| Rate limiting de envio por cliente | Adiado, "observar e decidir depois" (Q-F26) | [09:39] Diego; [09:39] Larissa |
| Injetar o repository de webhook inteiro no `OrderService` | Descartado; ver [ADR-001](adrs/ADR-001-outbox-no-mysql.md) | [09:41] Bruno; [09:41] Diego |
| Campo `items` no payload | Descartado | [09:43] Diego |
| Dashboard visual para o cliente | Fora de escopo (projeto separado do time de frontend) | [09:39] Marcos; [09:40] Larissa |
| ID auto incremental na outbox | Descartado | [09:51] Diego; [09:51] Larissa |
| Guardar só `order_id` e renderizar o payload no envio | Descartado; ver [ADR-001](adrs/ADR-001-outbox-no-mysql.md) | [09:51] Bruno; [09:52] Larissa |

## 4. Modelo de dados

Convenções de `prisma/schema.prisma` que as tabelas novas seguem:

- Chave primária `String @id @default(uuid()) @db.Char(36)` (`prisma/schema.prisma:26`, `:41`, `:75`), por decisão da reunião ([09:51] Larissa).
- Nome da tabela com `@@map` em snake_case (`prisma/schema.prisma:53`, `:96`, `:130`); colunas em camelCase no banco (`prisma/migrations/20260519182739_init/migration.sql:50-61`).
- Timestamps com `DateTime @default(now())`, que viram `DATETIME(3)` (`prisma/migrations/20260519182739_init/migration.sql:60`).
- Enum Prisma vira `ENUM` do MySQL (`prisma/schema.prisma:16-23`; `prisma/migrations/20260519182739_init/migration.sql:54`).
- Índices declarados com `@@index` (`prisma/schema.prisma:92-95`).
- Filhas com `onDelete: Cascade` (`prisma/schema.prisma:108`, `:125`).

As colunas aparecem descritas pela função. Os nomes não estão fechados (Q-F17).

### 4.1 `webhook_outbox` (a criar)

Tabela de eventos a entregar, com índices em status e `created_at` ([09:08] Diego).

| Coluna (função) | Tipo | Origem |
| --- | --- | --- |
| Identificador da linha (chave primária) | `CHAR(36)` UUID | [09:51] Larissa; nome em aberto (Q-F17) |
| Identificador do evento, enviado em `X-Event-Id` | `CHAR(36)` UUID, gerado ao entrar na outbox | [09:25] Diego; nome em aberto (Q-F17); relação com a chave primária em Q-F04 |
| Webhook de destino (cadastro que recebe o envio), se a outbox guardar um destino por linha | `CHAR(36)` | a existência desta coluna e sua forma dependem de Q-F04; nome em aberto (Q-F04) |
| Status da linha: `pendente`, `processando`, `falhou`, `entregue` | `ENUM` | [09:08] Diego |
| Payload já renderizado, snapshot do momento da mudança | tipo em aberto, JSON ou texto (Q-F17) | [09:52] Larissa; [09:43] Diego |
| Data de criação, usada na ordem de processamento | `DATETIME(3)` | [09:08] Diego (`created_at`); nome em aberto (Q-F17) |
| Número de tentativas já feitas, se ficar na outbox | tipo em aberto | local e nome em aberto (Q-F01) |
| Instante da próxima tentativa, se ficar na outbox | tipo em aberto | local e nome em aberto (Q-F01); intervalos em [09:17] Diego |

Pontos em aberto: Q-F01, Q-F04, Q-F17.

### 4.2 `webhook_dead_letter` (a criar)

Tabela separada da outbox, para eventos que esgotaram as tentativas ([09:18] Diego). Guarda payload, motivo da falha e timestamp, e serve de evidência para debug e reprocessamento.

| Coluna (função) | Tipo | Origem |
| --- | --- | --- |
| Identificador da linha (chave primária) | `CHAR(36)` UUID | [09:51] Larissa; nome em aberto (Q-F17) |
| Payload do evento | tipo em aberto (Q-F17) | [09:18] Diego |
| Motivo da falha | texto | [09:18] Diego; nome em aberto (Q-F17) |
| Timestamp | `DATETIME(3)` | [09:18] Diego; nome em aberto (Q-F17) |
| Referência ao evento e ao webhook de origem | `CHAR(36)` | nome em aberto; comportamento do replay em Q-F12 |

### 4.3 Configuração de webhook (a criar; nome da tabela em aberto, Q-F17)

A tabela guarda url, secret, customer e estado ativo ([09:21] Bruno, confirmado por [09:21] Sofia), e a lista de status de cada webhook ([09:33] Marcos).

| Coluna (função) | Tipo | Origem |
| --- | --- | --- |
| Identificador do cadastro (chave primária) | `CHAR(36)` UUID | [09:51] Larissa |
| URL de destino, só `https` | `VARCHAR` | [09:21] Bruno; [09:23] Sofia |
| Secret atual, uma por endpoint | texto; formato e armazenamento em aberto (Q-F11) | [09:21] Sofia; [09:31] Marcos |
| Secret anterior e instante em que expira (24 h após a rotação) | texto e `DATETIME(3)`; nomes em aberto (Q-F17); aplicação da expiração em Q-F09 | [09:21] Sofia |
| Customer dono do cadastro | `CHAR(36)` | [09:21] Bruno; forma de preenchimento em Q-F20 |
| Estado ativo | booleano | [09:21] Bruno |
| Lista de status que o webhook quer receber (valores do enum `OrderStatus`) | lista; forma de armazenamento e lista vazia em Q-F14 | [09:33] Marcos |

### 4.4 Histórico de entregas (local em aberto, Q-F08)

`GET /webhooks/:id/deliveries` precisa de, por envio: sucesso ou falha, payload, resposta e tempo de resposta ([09:34] Marcos). A reunião não diz em qual tabela essas tentativas ficam. A forma de guardá-las é Q-F08.

### 4.5 Migration e testes

- `npm run db:migrate` (`prisma migrate dev`, `package.json`) gera a nova migration a partir do schema e exige `SHADOW_DATABASE_URL`, lido em `shadowDatabaseUrl` (`prisma/schema.prisma`).
- `npx prisma migrate deploy` aplica a migration no banco.
- `tests/setup.ts` apaga tabela por tabela em `beforeEach`, em ordem de dependência (`orderStatusHistory` → … → `user`). As tabelas novas são limpas antes das tabelas que elas referenciam (`customer` e, se houver FK, `order`). A ordem entre as próprias tabelas novas segue as FKs, que dependem do esquema (Q-F17) e da tabela de tentativas (Q-F08).
- `tests/helpers/factories.ts` ganha um helper de criação de webhook para os testes de integração ([09:46] Larissa, "testes ponta a ponta"), no estilo de `createTestCustomer` (`tests/helpers/factories.ts:42-60`) e `bootstrapAuthenticatedUser` (`:76-83`). O nome do helper é Proposta do FDD.
- `prisma/seed.ts:181-187` também apaga tudo antes de semear. As tabelas novas entram na mesma lista.

## 5. Fluxos detalhados

### 5.1 Criação do evento na outbox

Implementa [ADR-001](adrs/ADR-001-outbox-no-mysql.md). Ponto de inserção: dentro do `$transaction` de `changeStatus` (`src/modules/orders/order.service.ts:131`), na mesma transação do update em `orders` e do insert em `order_status_history` ([09:40] Bruno; [09:41] Diego). Depois de `tx.orderStatusHistory.create` (`order.service.ts:159-167`) estão em escopo `tx`, `order` (lido em `:132-135`, com `orderNumber`, `customerId` e `totalCents`, `prisma/schema.prisma:76-81`), `from` e `to` (`order.service.ts:138-139`). A variável `order` guarda o pedido como estava antes do update (`:132-135`, `:158`): o status novo vem de `to`.

```mermaid
sequenceDiagram
    participant C as Usuario da API
    participant Ctl as OrderController.changeStatus
    participant S as OrderService.changeStatus
    participant DB as MySQL (transacao)
    participant P as publishWebhookEvent
    C->>Ctl: PATCH /api/v1/orders/:id/status
    Ctl->>S: changeStatus(id, input, userId)
    S->>DB: abrir transacao Prisma
    S->>DB: ler pedido com itens
    S->>DB: atualizar orders e inserir order_status_history
    S->>P: publishWebhookEvent(tx, order, from, to)
    P->>DB: ler webhooks ativos do customer que querem o status
    alt nenhum webhook quer o status
        P-->>S: nada inserido
    else ha webhook interessado
        P->>DB: inserir em webhook_outbox o evento com payload snapshot (cardinalidade em Q-F04)
    end
    alt falha na insercao
        S->>DB: rollback, status nao muda
        S-->>Ctl: erro
    else sucesso
        S->>DB: commit
        S-->>Ctl: pedido atualizado
    end
    Ctl-->>C: 200 ou erro
```

| Passo | O que faz | Se falhar |
| --- | --- | --- |
| 1 | `PATCH /api/v1/orders/:id/status` (`src/modules/orders/order.routes.ts:19-23`) chama `OrderController.changeStatus` (`order.controller.ts:38-46`). | 401 se o Bearer for inválido (`src/middlewares/auth.middleware.ts:27-47`). |
| 2 | `OrderService.changeStatus` abre o `$transaction` (`order.service.ts:131`). | Falha de conexão sobe como erro do Prisma e, fora de P2002 e P2025, vira 500 `INTERNAL_SERVER_ERROR` (`src/middlewares/error.middleware.ts:37-64`). |
| 3 | Lê o pedido e valida a transição (`:132-149`), depois ajusta estoque (`:151-156`) e grava `orders` e `order_status_history` (`:158-167`). | Erros existentes: 404, 409 e 422 de `order.service.ts`, sem mudança. |
| 4 | Chama `publishWebhookEvent(tx, order, from, to)` (nome do arquivo em aberto, Q-F21) com o `tx` da transação ([09:41] Bruno; [09:41] Diego). `order`, `from` e `to` já estão em escopo (`order.service.ts:132`, `:138-139`). | Se a inserção falhar, a exceção sobe e a transação dá rollback ([09:40] Bruno). |
| 5 | Lê os webhooks ativos do `customer` do pedido cujo filtro contém `to` (`order.customerId`, `prisma/schema.prisma:77`). Se nenhum quer o status, não insere nada ([09:34] Bruno). | Lista vazia não insere linha. Filtro vazio em Q-F14. |
| 6 | Insere em `webhook_outbox` o evento, com o payload já renderizado (snapshot, [09:52] Larissa), o `X-Event-Id` gerado como UUID ([09:25] Diego) e status `pendente` ([09:08] Diego). Quantas linhas são gravadas quando mais de um webhook é elegível: Q-F04. | Falha de escrita: rollback do status e, fora de P2002 e P2025, 500 `INTERNAL_SERVER_ERROR` pelo error middleware (`src/middlewares/error.middleware.ts:37-64`). Código `WEBHOOK_*` para esse caso em Q-F22. Payload acima de 64 KB em Q-F19. |
| 7 | `changeStatus` relê o pedido (`order.service.ts:169-177`), faz commit e responde 200 (`order.controller.ts:42`). | Timeout da transação em Q-F24. |

Pontos em aberto: Q-F04 (cardinalidade da outbox), Q-F07 (criação do pedido não passa por `changeStatus`, `src/modules/orders/order.service.ts:106-113`), Q-F17 (colunas), Q-F19 (limite de 64 KB), Q-F21 (nome do arquivo), Q-F24 (opções do `$transaction`).

### 5.2 Processamento pelo worker

Implementa [ADR-002](adrs/ADR-002-worker-separado-com-polling.md).

```mermaid
sequenceDiagram
    participant W as worker (src/worker.ts, a criar)
    participant DB as MySQL outbox
    participant E as Endpoint do cliente
    loop a cada 2 s
        W->>DB: selecionar pendentes mais antigos, em batch pequeno
        DB-->>W: lote de linhas
        W->>DB: reservar linhas (mecanismo em aberto, Q-F05)
        loop para cada linha
            W->>W: assinar corpo com HMAC-SHA256 usando a secret vigente
            W->>E: POST https com headers, timeout de 10 s
            alt entrega concluida (criterio em aberto, Q-F02)
                E-->>W: resposta
                W->>DB: marcar entregue
            else falha ou timeout
                W->>DB: registrar tentativa e agendar retry
            end
        end
    end
```

| Passo | O que faz | Se falhar |
| --- | --- | --- |
| 1 | `src/worker.ts` (a criar), iniciado por `npm run worker` (a criar), segue o modelo de `src/server.ts` (`src/server.ts:6-27`), sem `app.listen`. Usa uma instância própria de `PrismaClient`, que `createPrismaClient()` fornece (`src/config/database.ts:4-8`), por ser outro processo ([09:30] Bruno). Importar esse módulo também instancia o singleton `prisma` (`:10`) e valida o ambiente inteiro, inclusive `JWT_SECRET` (`src/config/env.ts:3-10`, `:27`). | Ambiente inválido encerra o processo (`src/config/env.ts:15-23`); falha no bootstrap segue o modelo de `src/server.ts:24-27`. |
| 2 | Lê a cada 2 s os pendentes mais antigos, em batch pequeno ([09:08] Diego; [09:09] Diego). O tamanho do batch não foi fixado (Q-F15). | Erro de leitura: não definido nas fontes (Q-F15). |
| 3 | Reserva as linhas, marcando `processando` ([09:08] Diego). O mecanismo de reserva e a recuperação de linhas presas não foram discutidos (Q-F05). | Sem o mecanismo, duas instâncias podem pegar a mesma linha (Q-F05). |
| 4 | Monta o corpo a partir do snapshot (sem recalcular do pedido, [09:52] Larissa) e assina o corpo do request com HMAC-SHA256 e a secret do endpoint ([09:22] Sofia). Secret vigente durante a rotação em Q-F09; conteúdo assinado e codificação em Q-F10. | Falha antes do envio (por exemplo, ao assinar): as fontes não dizem se conta como tentativa (Q-F02). |
| 5 | Faz `POST` na URL `https` com timeout de 10 s ([09:42] Diego). Headers na seção 6.8. Cliente HTTP em Q-F23. | Sem resposta em 10 s: falha de timeout, vai ao passo 7 ([09:42] Diego; [09:42] Sofia). |
| 6 | Resposta considerada sucesso: marca como `entregue` a linha correspondente ([09:08] Diego; granularidade em Q-F04) e grava a tentativa (Q-F08). | O que conta como sucesso é Q-F02. Se a marcação falhar, o estado em que a linha fica depende da reserva do passo 3 (Q-F05). Um reenvio é duplicata, que o cliente tem de tolerar ([09:24] Diego; [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)). |
| 7 | Falha: registra a tentativa e agenda o retry (fluxo 5.3). | Esgotadas as tentativas, vai para a DLQ (fluxo 5.4). |

Ordem: com um único worker, a entrega segue `created_at` da outbox, e a ordem vale só por `order_id` ([09:12] Diego; [09:13] Larissa). Retry e desempate entre pedidos: Q-F03.

Pontos em aberto: Q-F02, Q-F03, Q-F04, Q-F05, Q-F08, Q-F09, Q-F10, Q-F15, Q-F23, Q-F28.

### 5.3 Retry com backoff

Implementa [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md). Contagem: envio inicial e 5 retentativas, com intervalos de 1 min, 5 min, 30 min, 2 h e 12 h após cada falha ([09:17] Diego; [09:17] Larissa).

```mermaid
flowchart TD
    A["Envio HTTP da entrega"] --> B{"Entrega concluida?"}
    B -- "sim (criterio em aberto: Q-F02)" --> C["Marcar entregue"]
    B -- "nao (timeout ou outra falha)" --> D{"Ja houve 5 retentativas com falha?"}
    D -- "nao" --> E["Aguardar o proximo intervalo de backoff"]
    E --> A
    D -- "sim" --> F["Mover para webhook_dead_letter (semantica em Q-F12)"]
```

| Passo | O que faz | Se falhar |
| --- | --- | --- |
| 1 | O processamento do worker, em `src/modules/webhooks/` (a criar; nome do arquivo em Q-F21), trata como falha a chamada sem resposta em 10 s ([09:42] Diego) e identifica o caso com `WEBHOOK_DELIVERY_TIMEOUT` (seção 7.2). | Outras condições de falha: Q-F02. |
| 2 | Verifica se a 5ª retentativa já falhou. Se sim, segue o fluxo 5.4. | Onde a contagem é guardada: Q-F01. |
| 3 | Se não, agenda o próximo envio com o intervalo da tabela abaixo. | Onde o instante é guardado e qual status a linha tem durante a espera: Q-F01. |
| 4 | No instante agendado, o worker reenvia o mesmo snapshot ([09:52] Larissa) com o mesmo `X-Event-Id` ([09:25] Diego). | Volta ao passo 1. Efeito sobre os eventos seguintes do mesmo pedido: Q-F03. |

| Envio | Se falhar | Próxima tentativa após |
| --- | --- | --- |
| Envio inicial | retry | 1 min |
| 1ª retentativa | retry | 5 min |
| 2ª retentativa | retry | 30 min |
| 3ª retentativa | retry | 2 h |
| 4ª retentativa | retry | 12 h |
| 5ª retentativa | vai para a DLQ | não há |

Da primeira falha à 5ª retentativa passam 1 + 5 + 30 + 120 + 720 = 876 min (14 h 36 min), os "quase 15 horas" de [09:17] Diego.

Pontos em aberto: Q-F04 (se retry e DLQ são por evento ou por entrega), Q-F01 (onde guardar a contagem e o instante do próximo envio), Q-F02 (o que conta como falha: a reunião só citou timeout, [09:42] Diego), Q-F03 (se um evento em retry segura os seguintes do mesmo pedido), Q-F12 (semântica da DLQ).

### 5.4 DLQ e replay

Implementa [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md).

```mermaid
sequenceDiagram
    participant W as worker
    participant DB as MySQL
    participant A as Usuario autenticado
    participant API as Endpoint de replay
    W->>DB: gravar em webhook_dead_letter (payload, motivo, timestamp)
    W->>DB: atualizar a linha da outbox (forma em Q-F12)
    A->>API: POST /api/v1/admin/webhooks/dead-letter/:id/replay
    API->>API: authenticate e requireRole ADMIN
    alt role diferente de ADMIN
        API-->>A: 403 FORBIDDEN
    else ADMIN
        API->>DB: recolocar na outbox como pendente (Q-F12)
        API->>API: logar userId de quem executou
        API-->>A: 200 OK
    end
```

| Passo | O que faz | Se falhar |
| --- | --- | --- |
| 1 | Ao esgotar as tentativas, grava em `webhook_dead_letter` payload, motivo e timestamp ([09:18] Diego); granularidade (por evento ou por entrega) em Q-F04. | Falha de escrita na DLQ: comportamento não definido (Q-F12). |
| 2 | O evento é considerado falha permanente e movido para a DLQ ([09:15] Diego; [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md)). O destino da linha na outbox (removida ou marcada) não foi dito (Q-F12). | Falha entre a gravação na DLQ e a atualização da linha da outbox: comportamento não definido (Q-F12). |
| 3 | `POST /api/v1/admin/webhooks/dead-letter/:id/replay` passa por `authenticate` e `requireRole('ADMIN')` (`src/middlewares/auth.middleware.ts:49-61`), no mesmo padrão de `src/modules/users/user.routes.ts:12-18`. | 401 sem token (`auth.middleware.ts:27-47`); 403 `FORBIDDEN` com a mensagem "Insufficient permissions" (`auth.middleware.ts:56`). |
| 4 | Recoloca o evento na outbox como `pendente` ([09:18] Diego; [09:19] Larissa). Replay mantém `X-Event-Id`? contador zerado? secret usada? em Q-F12. | Id inexistente: `WEBHOOK_DEAD_LETTER_NOT_FOUND` (nome é Proposta do FDD), com status em Q-F22. |
| 5 | Registra em log quem executou (`userId`) ([09:36] Sofia), com o mesmo campo que o `requestLogger` já usa (`src/middlewares/request-logger.middleware.ts:12-24`). | Falha no registro: comportamento não definido (Q-F12). |

Pontos em aberto: Q-F04 (DLQ por evento ou por entrega), Q-F12 (semântica do replay), Q-F21 (caminho com `/admin`), Q-F22 (status HTTP), Q-F25 (quem recebe ADMIN).

### 5.5 Rotação de secret

Implementa [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md).

```mermaid
sequenceDiagram
    participant C as Cliente
    participant API as Endpoint de rotacao (caminho em Q-F21)
    participant DB as MySQL configuracao
    participant W as worker
    C->>API: pedir nova secret
    API->>DB: gerar nova secret e guardar a anterior com validade de 24 h
    API-->>C: nova secret
    Note over DB: nas 24 h as duas secrets valem (assinatura em Q-F09)
    Note over DB: depois das 24 h so a nova vale
    W->>DB: ler secret vigente antes de assinar
```

| Passo | O que faz | Se falhar |
| --- | --- | --- |
| 1 | Cliente pede nova secret pela API ([09:21] Sofia). | 401 sem token (`src/middlewares/auth.middleware.ts:27-47`); cadastro inexistente: `WEBHOOK_NOT_FOUND`, com status em Q-F22. |
| 2 | Gera a nova secret e mantém a antiga válida por 24 h, para o cliente migrar os sistemas ([09:21] Sofia). | Tamanho e fonte de aleatoriedade: Q-F11. |
| 3 | Depois de 24 h, a antiga deixa de valer ([09:21] Sofia). A reunião não disse como o fim da validade é aplicado (Q-F09). | Q-F09. |
| 4 | Enquanto a antiga vale, a assinatura usa uma ou as duas secrets, e isso não foi decidido (Q-F09). | Q-F09. |

Pontos em aberto: Q-F09, Q-F10, Q-F11, Q-F21.

## 6. Contratos públicos

- **Prefixo**: todas as rotas ficam sob `/api/v1` (`src/app.ts`: `app.use('/api/v1', buildApiRouter(controllers))`). A reunião citou rotas sem prefixo `[09:18] Diego`, `[09:34] Marcos`; o caminho final vem do código.
- **Autenticação**: `Authorization: Bearer <jwt>` via `authenticate` (`src/middlewares/auth.middleware.ts`). Sem token ou com token inválido → `401 UNAUTHORIZED`.
- **CRUD**: qualquer role autenticada `[09:37] Sofia`. **Replay**: `ADMIN` `[09:36] Larissa`; sem a role → `403 FORBIDDEN`.
- **Erro**: `{ "error": { "code", "message", "details"? } }` (`src/middlewares/error.middleware.ts`). Falha de schema → `400 VALIDATION_ERROR` com `details: [{ path, message }]` (`src/middlewares/validate.middleware.ts`).
- **Status de sucesso** seguindo os controllers existentes: `201` na criação (`src/modules/orders/order.controller.ts:32`), `200` em leitura e edição (`:13`, `:22`, `:42`) e em ação por `POST` que não cria recurso, como rotação e replay (`src/modules/auth/auth.controller.ts:24`), `204` na remoção (`order.controller.ts:51`). Os status de erro dos códigos `WEBHOOK_*` seguem em aberto (Q-F22).
- **Campos da API** em camelCase, como no resto do código (`customerId`, `totalCents`). Os nomes não citados na reunião são ilustrativos; valores como UUIDs e datas nos exemplos são ilustrativos.
- **`customerId`**: no body ou no path, não no JWT `[09:32] Larissa`. Os exemplos usam body na criação e path na listagem, só como ilustração; a forma final está em aberto (Q-F20).
- **Secret**: gerada pela plataforma e devolvida na criação ([09:31] Marcos); na rotação, o cliente pede uma nova pela API ([09:21] Sofia). Se outra resposta devolve a secret e se a redação do logger a cobre estão em aberto (Q-F11).

### 6.1 Cadastrar webhook (`POST /api/v1/webhooks`)

Cadastro de endpoint, com URL e lista de status ([09:31] Marcos). A secret é gerada pela plataforma e devolvida na criação ([09:31] Marcos).

```http
POST /api/v1/webhooks
Authorization: Bearer <token>
Content-Type: application/json

{
  "customerId": "<uuid ilustrativo>",
  "url": "https://cliente.exemplo.com/hooks/pedidos",
  "statuses": ["SHIPPED", "DELIVERED"]
}
```

Resposta `201`:

```json
{
  "id": "<uuid ilustrativo>",
  "customerId": "<uuid ilustrativo>",
  "url": "https://cliente.exemplo.com/hooks/pedidos",
  "statuses": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "<secret ilustrativa>"
}
```

| Status | Código | Quando |
| --- | --- | --- |
| `201` | — | Webhook criado; a resposta devolve a secret gerada ([09:31] Marcos). |
| `400` | `VALIDATION_ERROR` | Corpo inválido pelo schema Zod, ou URL que não é `https` ([09:23] Sofia). Erro de validação é o que a reunião pediu. |
| em aberto (Q-F22) | `WEBHOOK_INVALID_URL` | Código citado pela reunião; status e forma de tratamento em Q-F22 (seção 7.3). |
| `401` | `UNAUTHORIZED` | Sem Bearer válido (`src/middlewares/auth.middleware.ts:27-47`). |

Semântica:

- Autorização: qualquer role autenticada ([09:37] Sofia); posse do cadastro por customer em Q-F06.
- Idempotência: as fontes não definem chave de idempotência nem unicidade de URL por customer (Q-F17).
- Efeitos colaterais: cria o cadastro e gera a secret; não altera pedidos. O `customerId` vem no corpo ou no path, não do JWT ([09:32] Larissa; Q-F20). Para customer inexistente, o precedente do código é `NotFoundError('Customer')` (`src/modules/orders/order.service.ts:59-60`); código e status nas rotas novas em Q-F22.
- Secret: devolvida nesta resposta ([09:31] Marcos). Se outra leitura a devolve, em Q-F11.

### 6.2 Listar webhooks de um customer (`GET /api/v1/customers/:customerId/webhooks`)

Lista os cadastros de um customer ([09:33] Bruno). O `customerId` vem no body ou no path ([09:32] Larissa); o exemplo usa o path só como ilustração, e a forma final está em Q-F20, o caminho em Q-F21, o envelope e o tamanho da página em Q-F18.

```http
GET /api/v1/customers/<uuid ilustrativo>/webhooks?page=1&pageSize=20
Authorization: Bearer <token>
```

Resposta `200`:

```json
{
  "data": [
    {
      "id": "<uuid ilustrativo>",
      "url": "https://cliente.exemplo.com/hooks/pedidos",
      "statuses": ["SHIPPED", "DELIVERED"],
      "active": true
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

| Status | Código | Quando |
| --- | --- | --- |
| `200` | — | Lista do customer (envelope de `src/shared/http/response.ts:1-24`). |
| `400` | `VALIDATION_ERROR` | `customerId` que não é UUID ou query inválida pelo schema Zod (padrão de `src/modules/orders/order.schemas.ts:4`, `:23-30`). |
| `401` | `UNAUTHORIZED` | Sem Bearer válido. |

Semântica: qualquer role autenticada ([09:37] Sofia; Q-F06). Leitura, sem efeito colateral, e repetir a chamada não altera estado. Se a listagem exibe a secret, em Q-F11. Paginação em Q-F18.

### 6.3 Editar webhook (`PATCH /api/v1/webhooks/:id`)

Edição de URL, lista de status ou estado ativo ([09:33] Bruno). A secret não muda por aqui; a rotação é o endpoint 6.5.

```http
PATCH /api/v1/webhooks/<uuid ilustrativo>
Authorization: Bearer <token>
Content-Type: application/json

{
  "statuses": ["PAID", "PROCESSING", "SHIPPED"],
  "active": true
}
```

Resposta `200`:

```json
{
  "id": "<uuid ilustrativo>",
  "url": "https://cliente.exemplo.com/hooks/pedidos",
  "statuses": ["PAID", "PROCESSING", "SHIPPED"],
  "active": true
}
```

| Status | Código | Quando |
| --- | --- | --- |
| `200` | — | Cadastro atualizado. |
| `400` | `VALIDATION_ERROR` | `:id` ou corpo inválido pelo schema Zod, ou URL que não é `https` ([09:23] Sofia). |
| em aberto (Q-F22) | `WEBHOOK_INVALID_URL` | Código citado pela reunião; status e forma de tratamento em Q-F22 (seção 7.3). |
| `401` | `UNAUTHORIZED` | Sem Bearer válido. |
| em aberto (Q-F22) | `WEBHOOK_NOT_FOUND` | Cadastro inexistente; status em Q-F22 (seção 7.3). |

Semântica: qualquer role autenticada ([09:37] Sofia; Q-F06). Reaplicar o mesmo corpo leva ao mesmo estado do cadastro. Não altera a secret nem pedidos. O efeito sobre eventos pendentes ou em retry de um cadastro alterado ou desativado está em Q-F13; filtro vazio em Q-F14; exposição da secret em Q-F11.

### 6.4 Remover webhook (`DELETE /api/v1/webhooks/:id`)

Remoção do cadastro ([09:33] Bruno). Sucesso sem corpo, como o `DELETE` de pedidos (`src/modules/orders/order.controller.ts:51`, `204`).

```http
DELETE /api/v1/webhooks/<uuid ilustrativo>
Authorization: Bearer <token>
```

| Status | Código | Quando |
| --- | --- | --- |
| `204` | — | Cadastro removido. |
| `400` | `VALIDATION_ERROR` | `:id` não é UUID (padrão de `src/modules/orders/order.schemas.ts:4`). |
| `401` | `UNAUTHORIZED` | Sem Bearer válido. |
| em aberto (Q-F22) | `WEBHOOK_NOT_FOUND` | Cadastro inexistente; status em Q-F22 (seção 7.3). |

Semântica: qualquer role autenticada ([09:37] Sofia; Q-F06). Se a remoção é física ou lógica, o destino dos eventos pendentes ou em retry e o do histórico do cadastro removido não foram definidos, assim como o resultado de repetir a chamada (Q-F13).

### 6.5 Rotacionar secret (caminho em Q-F21)

Cliente pede nova secret pela API; a antiga vale por 24 h ([09:21] Sofia). O caminho exato não foi definido (Q-F21). O nome `rotate-secret` abaixo é ilustrativo.

```http
POST /api/v1/webhooks/<uuid ilustrativo>/rotate-secret
Authorization: Bearer <token>
```

Resposta `200`:

```json
{
  "id": "<uuid ilustrativo>",
  "secret": "<nova secret ilustrativa>",
  "previousSecretExpiresAt": "2026-12-05T10:00:00.000Z"
}
```

| Status | Código | Quando |
| --- | --- | --- |
| `200` | — | Nova secret gerada; a antiga vale por 24 h. |
| `400` | `VALIDATION_ERROR` | `:id` não é UUID (padrão de `src/modules/orders/order.schemas.ts:4`). |
| `401` | `UNAUTHORIZED` | Sem Bearer válido. |
| em aberto (Q-F22) | `WEBHOOK_NOT_FOUND` | Cadastro inexistente; status em Q-F22 (seção 7.3). |

Semântica: `authenticate`; a reunião não tratou a role desta rota em separado do CRUD (Q-F06). Não é idempotente: cada chamada pede uma nova secret ([09:21] Sofia). Efeito: a anterior passa a ter validade de 24 h. A resposta devolve a nova secret; se outra leitura a devolve, em Q-F11. Assinatura durante as 24 h e nova rotação dentro dessa janela em Q-F09.

### 6.6 Histórico de entregas (`GET /api/v1/webhooks/:id/deliveries`)

O cliente vê os últimos envios do cadastro (se cada registro é um evento ou uma entrega, em Q-F04): sucesso ou falha, payload, resposta e tempo de resposta ([09:34] Marcos). A reunião citou "últimos 100" ([09:34] Marcos). O local de armazenamento está em Q-F08; a janela em Q-F18.

```http
GET /api/v1/webhooks/<uuid ilustrativo>/deliveries
Authorization: Bearer <token>
```

Resposta `200`:

```json
{
  "data": [
    {
      "eventId": "<uuid ilustrativo>",
      "success": false,
      "attempt": 2,
      "responseStatus": 503,
      "response": "<corpo da resposta, ilustrativo>",
      "responseTimeMs": 812,
      "payload": { "event_id": "<uuid ilustrativo>", "event_type": "order.status_changed" },
      "createdAt": "2026-12-04T10:00:00.000Z"
    }
  ]
}
```

Os nomes de campos são ilustrativos. Sucesso ou falha, payload, resposta e tempo de resposta vêm de [09:34] Marcos.

| Status | Código | Quando |
| --- | --- | --- |
| `200` | — | Histórico do cadastro. |
| `400` | `VALIDATION_ERROR` | `:id` não é UUID (padrão de `src/modules/orders/order.schemas.ts:4`). |
| `401` | `UNAUTHORIZED` | Sem Bearer válido. |
| em aberto (Q-F22) | `WEBHOOK_NOT_FOUND` | Cadastro inexistente; status em Q-F22 (seção 7.3). |

Semântica: `authenticate`; a reunião não tratou a role desta rota em separado do CRUD (Q-F06). Leitura, sem efeito colateral, e repetir a chamada não altera estado. Não há secret no que a reunião pediu para o histórico ([09:34] Marcos). Retenção e janela em Q-F18.

### 6.7 Replay de DLQ (`POST /api/v1/admin/webhooks/dead-letter/:id/replay`)

Reprocessamento manual de um evento da DLQ, restrito a ADMIN ([09:36] Larissa). O caminho foi citado com `/admin` ([09:18] Diego), e o código não tem esse prefixo (Q-F21).

```http
POST /api/v1/admin/webhooks/dead-letter/<uuid ilustrativo>/replay
Authorization: Bearer <token de ADMIN>
```

Resposta `200`:

```json
{
  "deadLetterId": "<uuid ilustrativo>",
  "outboxId": "<uuid ilustrativo>",
  "status": "pendente"
}
```

| Status | Código | Quando |
| --- | --- | --- |
| `200` | — | Evento recolocado na outbox como `pendente`. |
| `400` | `VALIDATION_ERROR` | `:id` não é UUID (padrão de `src/modules/orders/order.schemas.ts:4`). |
| `401` | `UNAUTHORIZED` | Sem Bearer válido (`src/middlewares/auth.middleware.ts:27-47`). |
| `403` | `FORBIDDEN` | Role diferente de ADMIN (`requireRole`, `src/middlewares/auth.middleware.ts:49-61`; `ForbiddenError`, `src/shared/errors/http-errors.ts:21-25`). |
| em aberto (Q-F22) | `WEBHOOK_DEAD_LETTER_NOT_FOUND` | Id inexistente na DLQ; status em Q-F22 (seção 7.1). |

Semântica:

- Autorização: somente ADMIN, via `requireRole` ([09:36] Larissa).
- Idempotência: o resultado de repetir o replay do mesmo id depende do que acontece com a linha da DLQ (Q-F12).
- Efeito colateral: o evento volta à outbox como `pendente` ([09:18] Diego). A resposta não envolve secret.
- Quem executou fica em log ([09:36] Sofia).
- Semântica do replay: contador de tentativas, linha da DLQ, secret usada e `X-Event-Id` mantido, em Q-F12.
- A emissão de role ADMIN pelo cadastro público não é restringida no código hoje (Q-F25).

### 6.8 Contrato de saída (OMS para o cliente)

Método e URL: `POST` na URL `https` cadastrada pelo cliente ([09:23] Sofia), com corpo JSON ([09:44] Diego). A chamada tem timeout de 10 s ([09:42] Diego).

Payload (valores ilustrativos):

```json
{
  "event_id": "<uuid ilustrativo>",
  "event_type": "order.status_changed",
  "timestamp": "2026-12-04T10:00:00.000Z",
  "order_id": "<uuid ilustrativo>",
  "order_number": "ORD-000123",
  "from_status": "PAID",
  "to_status": "PROCESSING",
  "customer_id": "<uuid ilustrativo>",
  "total_cents": 25500
}
```

- Campos em snake_case, como citados na reunião: `event_id`, `event_type` com o valor `order.status_changed`, `timestamp` em ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e `total_cents` ([09:43] Diego). Os demais campos básicos do pedido não foram listados (Q-F29).
- `event_id` é o mesmo identificador enviado em `X-Event-Id` ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md); [09:25] Diego; [09:43] Diego).
- O corpo é o snapshot gravado na inserção da outbox ([09:52] Larissa).
- `items` não vai no payload; o cliente usa `GET /orders/:id` para detalhes ([09:43] Diego; [09:44] Bruno).
- `order_number` tem o formato `ORD-` com seis dígitos, como em `src/modules/orders/order.service.ts:245-254`.
- Mapeamento: `from_status` e `to_status` vêm de `from` e `to` de `changeStatus` (`order.service.ts:138-139`); `total_cents` vem de `totalCents` (`prisma/schema.prisma:81`); `customer_id` vem de `customerId` (`prisma/schema.prisma:77`).
- Tamanho: até 64 KB; acima disso o evento não é enviado e vira erro ([09:23] Sofia; [09:24] Larissa). O momento da checagem está em Q-F19.

| Header | Valor | Origem |
| --- | --- | --- |
| `X-Event-Id` | UUID gerado quando o evento entra na outbox; unicidade entre vários webhooks em Q-F04 | [09:25] Diego; [09:44] Diego |
| `X-Signature` | HMAC-SHA256 do corpo com a secret do endpoint | [09:20] Sofia; [09:44] Diego |
| `X-Timestamp` | Momento do envio, para o cliente detectar replay attack se quiser; formato e entrada no conteúdo assinado em Q-F10 | [09:44] Diego |
| `X-Webhook-Id` | Id do cadastro do endpoint, para o cliente com vários cadastros | [09:44] Sofia; [09:45] Diego |
| `Content-Type` | `application/json` | [09:44] Diego |

Assinatura, até onde a reunião definiu ([ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)):

1. O corpo do request é assinado com HMAC-SHA256 usando a secret do endpoint ([09:22] Sofia).
2. A assinatura vai no header `X-Signature`, e o cliente verifica do lado dele ([09:20] Sofia).
3. Codificação da assinatura, composição do conteúdo assinado e assinatura durante a rotação: em aberto (Q-F09; Q-F10).

Resposta esperada do cliente: o que conta como sucesso está em Q-F02.

Entrega at-least-once: o cliente pode receber o mesmo evento mais de uma vez e deduplica pelo `X-Event-Id` ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md); [09:25] Diego).

## 7. Matriz de erros

Códigos de erro do módulo começam com `WEBHOOK_`. Os erros que já existem e continuam valendo nas rotas novas (`VALIDATION_ERROR`, `UNAUTHORIZED`, `FORBIDDEN`, `INTERNAL_SERVER_ERROR`) vêm do código atual e não são redefinidos aqui. Os códigos citados pela reunião trazem o timestamp; os demais são Proposta do FDD.

### 7.1 Erros da API

| Código | HTTP | Quando | Implementação | Origem |
| --- | --- | --- | --- | --- |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | em aberto (Q-F19, Q-F22) | Payload do evento acima de 64 KB | Se a checagem ficar na inserção, a classe segue o status decidido em Q-F22: `BadRequestError`, `ConflictError` e `UnprocessableEntityError` aceitam código (`src/shared/errors/http-errors.ts:3-7`, `:33-43`); para outro status, `AppError` direto (`src/shared/errors/app-error.ts:3-16`). Se ficar no envio, é falha do worker, sem resposta HTTP (Q-F19). | regra em [09:24] Larissa; nome do código: Proposta do FDD |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | em aberto (Q-F22) | Replay de id que não existe na DLQ | `NotFoundError` fixa `NOT_FOUND` (`http-errors.ts:27-31`); usar `new AppError(message, <status em aberto>, 'WEBHOOK_DEAD_LETTER_NOT_FOUND')` (`src/shared/errors/app-error.ts:3-16`). | Proposta do FDD |

Erros de validação da entrada (corpo, query e params) passam por `validate` (`src/middlewares/validate.middleware.ts:11-37`). Todo `ZodError` vira `ValidationError('Validation failed', details)` com `VALIDATION_ERROR` (`:25-32`), e um código `WEBHOOK_*` não sai dele sem tratamento próprio (Q-F22).

### 7.2 Falhas do worker

Falhas do worker não chegam a nenhum chamador da API. Os códigos identificam a falha na implementação. Se são gravados no histórico (Q-F08) ou no log (Q-F16) não foi definido.

| Código | HTTP | Quando | Implementação | Origem |
| --- | --- | --- | --- | --- |
| `WEBHOOK_DELIVERY_TIMEOUT` | — (falha de saída) | Chamada HTTP sem resposta em 10 s | Trata a tentativa como falha e agenda retry (fluxo 5.3). | [09:42] Diego (timeout como falha); nome do código: Proposta do FDD |
| `WEBHOOK_DELIVERY_FAILED` | — (falha de saída) | Falha de entrega que não é timeout, como o cliente offline. Quais respostas e erros contam como falha está em Q-F02. | Mesmo tratamento do timeout (fluxo 5.3). | [09:14] Larissa (cliente offline); nome do código: Proposta do FDD |

### 7.3 Códigos citados na reunião sem contrato definido

| Código | HTTP | Quando | Implementação | Origem |
| --- | --- | --- | --- | --- |
| `WEBHOOK_NOT_FOUND` | em aberto (Q-F22) | Cadastro de webhook inexistente em GET, PATCH, DELETE, deliveries e rotação | `NotFoundError` fixa `NOT_FOUND` (`http-errors.ts:27-31`). Usar `AppError` direto com esse código, ou subclasse nova (a confirmar em Q-F22). | [09:28] Bruno (exemplo de nome) |
| `WEBHOOK_INVALID_URL` | em aberto (Q-F22) | URL que não é `https` no cadastro | `ValidationError` fixa `VALIDATION_ERROR` (`http-errors.ts:9-13`), então o código exige tratamento próprio, com classe que aceite código (`BadRequestError`, `http-errors.ts:3-7`, ou `AppError` direto), conforme o status decidido em Q-F22. A reunião disse "erro de validação" ([09:23] Sofia). | [09:28] Bruno (exemplo de nome) |
| `WEBHOOK_SECRET_REQUIRED` | em aberto (Q-F28) | Situação de uso não definida; a secret é gerada pela plataforma ([09:31] Marcos) | Sem implementação até Q-F28 ser respondida. | [09:28] Bruno ("etc."); situação em Q-F28 |

Falha de escrita na outbox dentro de `changeStatus` não tem código `WEBHOOK_*` definido. Ela chega como 500 `INTERNAL_SERVER_ERROR` pelo error middleware (`src/middlewares/error.middleware.ts:56-64`), e o código específico está em Q-F22.

## 8. Estratégias de resiliência

### 8.1 Mecanismos

| Mecanismo | Definição | Origem |
| --- | --- | --- |
| Timeout | 10 s por chamada HTTP do worker; sem resposta nesse prazo, falha e retry | [09:42] Diego; [09:42] Sofia |
| Retry com backoff | Envio inicial e 5 retentativas, com intervalos de 1 min, 5 min, 30 min, 2 h e 12 h após cada falha | [09:17] Larissa; [09:17] Diego |
| Fallback: DLQ e replay | Após o teto, evento vai para `webhook_dead_letter`; replay manual por ADMIN, que recoloca na outbox | [09:18] Diego; [09:36] Larissa |
| Isolamento de cliente lento | HTTP fora da transação de `changeStatus`; worker em processo separado da API | [09:04] Bruno; [09:06] Diego; [09:11] Diego |
| Atomicidade com a mudança de status | Inserção na outbox na mesma transação, com rollback se falhar | [09:06] Diego; [09:40] Bruno |
| Deduplicação no cliente | `X-Event-Id` é a chave de deduplicação do cliente; granularidade em Q-F04 | [09:25] Diego |
| Snapshot do payload | Payload gravado na inserção, não recalculado no envio | [09:52] Larissa |
| Queda do worker | Processo separado: a API não derruba o worker e vice-versa ([09:11] Diego). Recuperação de linhas em `processando` após queda: Q-F05 | [09:11] Diego |
| Desligamento | Modelo: `src/server.ts:13-21` trata SIGINT e SIGTERM e desconecta o Prisma. O comportamento do worker no desligamento é Q-F15 | `src/server.ts:13-21`; [ADR-002](adrs/ADR-002-worker-separado-com-polling.md) |
| Limite de payload | 64 KB; acima disso, erro e não envio | [09:24] Larissa |
| Controle de saída | Sem limite de envio por cliente: a reunião deixou para "observar e decidir depois" (Q-F26) | [09:39] Larissa |

Opções do `$transaction` em `changeStatus`: a chamada não recebe nenhuma (`src/modules/orders/order.service.ts:131`), então valem os padrões do Prisma 5.22.0, cujos valores este documento não afirma. Se a escrita extra pede ajuste, em Q-F24.

### 8.2 Modos de falha

| Falha | Detecção | Mitigação | Diagnóstico | Critério |
| --- | --- | --- | --- | --- |
| Worker parado | Sinal a definir (Q-F16); candidatos na seção 9.2: contagem de linhas `pendente` e idade da linha pendente mais antiga | Processo separado da API ([ADR-002](adrs/ADR-002-worker-separado-com-polling.md)); recuperação das linhas em `processando` a definir (Q-F05) | Logs do worker (seção 9.1) | 20 (seção 12.2) |
| Endpoint do cliente fora do ar | Histórico de entregas (seção 6.6; se é por evento ou por entrega, Q-F04); sinal agregado a definir (Q-F16) | Retry com backoff e DLQ ([ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md)); replay manual por ADMIN | Histórico de entregas (seção 6.6) | 9 e 10 (seção 12.2) |
| Endpoint do cliente lento | Eventos `WEBHOOK_DELIVERY_TIMEOUT` (seção 7.2) e tempo de resposta do histórico | Timeout de 10 s e retry | Histórico de entregas (seção 6.6) | 8 (seção 12.2) |
| Outbox crescendo | Sinal a definir (Q-F16); candidatos na seção 9.2: contagem de linhas por status e idade da linha pendente mais antiga | Arquivamento fora do escopo (Q-F30); nenhum limite definido | Consulta à tabela e logs do worker | Nenhum: a reunião não fixou limite nem arquivamento (Q-F30) |
| Falha ao gravar o evento na outbox | 500 `INTERNAL_SERVER_ERROR` no PATCH e log de erro do error middleware (`src/middlewares/error.middleware.ts:56-60`) | Rollback do status, por desenho ([ADR-001](adrs/ADR-001-outbox-no-mysql.md)); código específico em Q-F22 | Logs do error middleware, com `requestId` | 2 (seção 12.2) |

## 9. Observabilidade

### 9.1 Logs

- **Logger**: Pino é o logger existente e a feature não traz biblioteca nova ([09:29] Bruno). Instância única em `src/shared/logger/index.ts:13-32`, com `base: { service: 'order-management-api', env }` (`:20`) e nível vindo de `LOG_LEVEL` (`src/config/env.ts:6`). Convenção: `logger.info({ campos }, 'nome_do_evento')`, como em `src/middlewares/request-logger.middleware.ts:14-23` e `src/server.ts:10`.
- **O que o worker registra** (nomes de evento são Proposta do FDD): `webhook_worker_started`, `webhook_delivery_attempt` e `webhook_delivery_dead_lettered`. Os campos de cada evento não foram definidos e ficam como pendência (Q-F16). O worker não tem requisição HTTP, então o `requestLogger` não o cobre (`src/middlewares/request-logger.middleware.ts:12-24`).
- **Replay**: registra `userId` de quem executou ([09:36] Sofia), no evento `webhook_dead_letter_replayed` (Proposta do FDD).
- **Redação de campos sensíveis**: a configuração de redação do logger (`src/shared/logger/index.ts:4-11`) cobre `req.headers.authorization`, `*.password`, `*.passwordHash`, `*.token` e `*.accessToken`, mas não cobre `secret` nem `signature`. A cobertura desses campos está em aberto (Q-F11).

### 9.2 Métricas

A reunião não definiu métricas, e o código também não tem: `package.json` não traz biblioteca de métricas (conferido), e a reunião não admite biblioteca nova ([09:29] Bruno). Quais sinais o módulo expõe é pendência de definição (Q-F16), não requisito. Para essa definição, o modelo de dados das seções 4 e 6.6 permitiria derivar, sem escolha feita:

- contagem de linhas de `webhook_outbox` por status (`pendente`, `processando`, `falhou`, `entregue`; [09:08] Diego);
- idade da linha `pendente` mais antiga, a partir de `created_at`;
- tamanho da `webhook_dead_letter`;
- histórico de entregas por cadastro: sucesso ou falha e tempo de resposta ([09:34] Marcos); a granularidade do registro segue Q-F04.

Ferramenta, sinais definitivos, alertas e limiares: em aberto (Q-F16).

### 9.3 Tracing

- O que existe: `requestLogger` usa o header `x-request-id` do cliente, ou um UUID v4 gerado, e devolve `X-Request-Id` (`src/middlewares/request-logger.middleware.ts:6-8`).
- Limite para o worker: o worker não passa pelo `requestLogger`, então não tem `X-Request-Id`. As fontes não definem se e como o evento é correlacionado com a mudança de status em `changeStatus`; a correlação entre `changeStatus` e o worker é pendência em aberto (Q-F16).
- Tracing distribuído: não existe no projeto nem foi discutido (Q-F16).

## 10. Integração com o sistema existente

| Arquivo | Como o módulo se integra |
| --- | --- |
| `src/modules/orders/order.service.ts:126-179` | `changeStatus` chama `publishWebhookEvent(tx, order, from, to)` dentro do `$transaction` (`:131`), depois do histórico (`:159-167`) e antes da releitura (`:169`). `tx` (`:24`), `order` (`:132`), `from` e `to` (`:138-139`) já estão em escopo. `OrderService` continua recebendo só o repository de pedidos e o `prisma` (`:27-30`). |
| `src/shared/errors/http-errors.ts:3-63` e `src/shared/errors/app-error.ts:3-16` | Erros do módulo estendem `AppError` (`app-error.ts:3-16`). Aceitam código: `BadRequestError`, `ConflictError` e `UnprocessableEntityError` (`http-errors.ts:3-7`, `:33-43`). Fixam código: `NotFoundError`, `ValidationError`, `UnauthorizedError`, `ForbiddenError` (`:9-31`). |
| `src/middlewares/error.middleware.ts:14-64` | Converte `AppError` em `{ error: { code, message, details } }` (`:15-24`) e `ZodError` em 400 `VALIDATION_ERROR` (`:26-35`). Prisma só em P2002 e P2025 (`:37-53`). O restante vira 500 (`:56-64`). |
| `src/middlewares/auth.middleware.ts:27-61` | `authenticate` protege as rotas novas. `requireRole('ADMIN')` protege o replay (`:49-61`). |
| `src/middlewares/validate.middleware.ts:11-37` | Schemas Zod das rotas novas em `webhook.schemas.ts` (a criar), aplicados pelo mesmo `validate`. |
| `src/app.ts:26-53` e `src/app.ts:67` | `buildControllers` ganha repository, service e controller do módulo (`:26-53`). `buildApiRouter` é montado em `/api/v1` (`:67`). |
| `src/routes/index.ts:13-31` | O tipo `Controllers` (`:13-19`) ganha a chave do módulo, e `buildApiRouter` monta o router (`:24-28`). Não existe registro automático: o módulo novo é editado à mão, como os demais. |
| `src/server.ts:6-27` | Modelo de `src/worker.ts` (a criar): bootstrap, `process.on('SIGINT')` e `process.on('SIGTERM')` (`:20-21`). O worker não cria app HTTP. |
| `src/config/database.ts:4-10` | `createPrismaClient()` (`:4-8`) dá ao worker a própria instância de `PrismaClient` ([09:30] Bruno). O módulo também cria o singleton `prisma` na importação (`:10`). |
| `src/config/env.ts:3-10` | Nenhuma variável de worker existe hoje. Intervalo e batch, se virarem variável, entram aqui (Q-F15). `env` é validado na importação (`:27`) e falha com `process.exit(1)` (`:22`). |
| `src/shared/logger/index.ts:4-11` e `:13-32` | Pino único para o módulo. Redact sem `secret` nem `signature` (`:4-11`), ver seção 9.1. |
| `src/middlewares/request-logger.middleware.ts:6-8` | Origem de `X-Request-Id`, só no ciclo HTTP. O worker não passa por ele (seção 9.3). |
| `src/shared/http/response.ts:13-24` | `paginated` para as listagens de cadastros e de histórico (Q-F18). |
| `prisma/schema.prisma:5-9` e `:133-138` | Novos modelos seguem as convenções da seção 4. Migração nova em `prisma/migrations/` (a criar). |
| `package.json:10-21` | Ganha o script `worker` (a criar). Os scripts `dev` e `start` carregam o `.env` com `--env-file` (`:11`, `:13`). `tsconfig.build.json` já compila todos os `.ts` de `src/`, o que inclui o arquivo do worker. |
| `tests/setup.ts:8-16` | `beforeEach` apaga as tabelas listadas; as novas entram na lista, com filhas antes das pais. |
| `tests/helpers/factories.ts:10-15` | `getTestApp()` é reutilizado pelos testes de webhook. Factories novas (a criar). |

**Layout-alvo de `src/modules/webhooks/` (a criar).** Segue o padrão dos módulos existentes (`*.controller.ts`, `*.service.ts`, `*.repository.ts`, `*.routes.ts`, `*.schemas.ts`), como em [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes.md) e [09:27] Bruno.

```text
src/
├── worker.ts                                   (a criar) entry-point do worker
└── modules/webhooks/                           (a criar)
    ├── webhook.controller.ts                   (a criar)
    ├── webhook.service.ts                      (a criar): CRUD, rotação, replay
    ├── webhook.repository.ts                   (a criar)
    ├── webhook.routes.ts                       (a criar)
    ├── webhook.schemas.ts                      (a criar)
    ├── webhook.worker.ts                       (a criar; "webhook.processor.ts" também citado; nome em aberto, Q-F21)
    └── <arquivo de publishWebhookEvent>        (nome em aberto, Q-F21)
```

## 11. Dependências e compatibilidade

| Item | Situação |
| --- | --- |
| `@prisma/client` 5.22.0 (`package.json:26`) | Presente. O worker cria uma instância própria ([09:30] Bruno). |
| `prisma` 5.22.0 (`package.json:48`) | Presente. Gera a migração das tabelas novas. |
| `express` 4.21.1 | Presente. Rotas novas no mesmo padrão. |
| `zod` 3.23.8 | Presente. Schemas das rotas novas e validação de URL `https`. |
| `pino` 9.5.0 | Presente. Único logger ([09:29] Bruno). |
| `pino-http` 10.3.0 | Declarada em `package.json:31`, sem import em `src/` (busca conferida). Não é usada pela feature. |
| `uuid` 11.0.3 (`package.json:32`) | Presente e usada em `src/middlewares/request-logger.middleware.ts:2`. Geração do `X-Event-Id` com essa biblioteca, a confirmar (Q-F23). |
| `jsonwebtoken` 9.0.2 | Presente. Usada por `authenticate`. |
| Cliente HTTP de saída | Ausente em `package.json:25-34`, sem decisão. Em aberto (Q-F23). |
| Biblioteca de HMAC | Não citada na reunião nem em `package.json`. Em aberto (Q-F23). |
| Node.js | `>=20` (`package.json:7-9`). |
| Vitest 2.1.4 e Supertest 7.0.0 | Presentes (`package.json:49`, `:52`). Usados nos testes de integração. |
| Efeito em contratos existentes | `PATCH /api/v1/orders/:id/status` mantém o formato da resposta. Acrescenta uma escrita na transação e um novo modo de falha (500). |
| Processo novo | Um processo a mais para subir e operar, com entry-point, script e instância de Prisma próprios ([09:11] Larissa; [09:30] Bruno). |
| Migração | Uma migração nova em `prisma/migrations/` (a criar), aplicada com `npx prisma migrate deploy`. |
| Gate antes do deploy | Revisão de segurança da Sofia, com pelo menos dois dias úteis, cobrindo HMAC e geração de secret ([09:46] Sofia; [09:49] Sofia). |

Cronograma não faz parte deste documento; pertence ao PRD.

## 12. Critérios de aceite técnicos

### 12.1 Plano de testes

| Nível | Como | Base no repositório |
| --- | --- | --- |
| Integração (Vitest e Supertest contra MySQL) | Mudança de status com e sem webhook interessado; CRUD; deliveries; replay com ADMIN e com OPERATOR; URL `http` recusada | `vitest.config.ts:7`, `tests/orders.test.ts` (padrão de `changeStatus` e `request(app)`), `tests/helpers/factories.ts:10-15` |
| Integração do worker | Processar a outbox contra um endpoint de teste; retry e DLQ com relógio controlado; timeout de 10 s | `vitest.config.ts:10` (`setupFiles`), `tests/setup.ts:8-16` |
| Ponta a ponta | Fluxo completo: PATCH, outbox, worker e entrega no endpoint de teste. A reunião citou testes ponta a ponta junto da integração no `order.service` ([09:46] Larissa) | `tests/orders.test.ts` |
| Unidade | Não planejada: o repositório só tem testes de integração (`tests/auth.test.ts`, `tests/orders.test.ts`) | — |
| Revisão | HMAC, geração de secret e rotação, que nenhum teste automatizado cobre por inteiro ([09:46] Sofia) | — |

### 12.2 Critérios

| # | Critério | Nível |
| --- | --- | --- |
| 1 | Com webhook ativo para o status, após o commit existe ao menos uma linha `pendente` em `webhook_outbox` para o pedido ([09:06] Diego); a cardinalidade com mais de um webhook elegível depende de Q-F04. | Integração |
| 2 | Com falha forçada na inserção da outbox, o status do pedido não muda e a resposta do PATCH é erro 500 `INTERNAL_SERVER_ERROR` ([09:40] Bruno; `src/middlewares/error.middleware.ts:62-64`). | Integração |
| 3 | Com webhook que não quer o status, nenhuma linha é inserida na outbox ([09:34] Bruno). | Integração |
| 4 | Com dois webhooks ativos do mesmo customer e listas de status distintas, quando o pedido passa para um status que só um deles escolheu, só o endpoint desse webhook recebe o envio, e o outro não recebe nenhum ([09:33] Marcos; [09:34] Bruno); o teste observa os envios recebidos, sem pressupor a cardinalidade da outbox (Q-F04). | Integração do worker |
| 5 | O PATCH responde sem esperar o endpoint do cliente: o teste usa um endpoint que demora 5 s (valor de teste ilustrativo) e a resposta do PATCH não espera essa chamada ([09:04] Bruno; [09:06] Diego). | Integração |
| 6 | Depois de alterar o pedido, o payload já gravado não muda ([09:52] Larissa). | Integração |
| 7 | Um evento pendente é entregue em menos de 10 s no ambiente de teste ([09:02] Marcos). Se os 2 s do polling são mínimo ou máximo, isso depende de Q-F27 (fonte: [09:10] Larissa). | Ponta a ponta |
| 8 | Endpoint que não responde em 10 s gera tentativa com falha `WEBHOOK_DELIVERY_TIMEOUT` e retry agendado ([09:42] Diego). | Integração do worker |
| 9 | Após a falha do envio inicial, a 1ª retentativa acontece após 1 min; após cada falha seguinte, as retentativas acontecem após 5 min, 30 min, 2 h e 12 h; após a 5ª retentativa com falha, o evento vai para a DLQ ([09:17] Larissa). | Integração do worker |
| 10 | Esgotadas as tentativas, existe registro em `webhook_dead_letter` com payload, motivo e timestamp ([09:18] Diego); a granularidade (por evento ou por entrega) segue Q-F04. | Integração do worker |
| 11 | Replay por ADMIN recoloca o evento na outbox como `pendente`; replay por OPERATOR responde 403 `FORBIDDEN` ([09:36] Larissa; `src/shared/errors/http-errors.ts:21-25`). | Integração |
| 12 | O replay registra em log o `userId` de quem executou ([09:36] Sofia). | Integração (captura do logger) |
| 13 | Payload acima de 64 KB não é enviado a nenhum endpoint ([09:23] Sofia; [09:24] Larissa). | Integração |
| 14 | URL `http` no cadastro é recusada com erro de validação, e o status e o código seguem Q-F22 ([09:23] Sofia). | Integração |
| 15 | `X-Event-Id` está presente em todo envio, é UUID e é o mesmo entre as tentativas do mesmo evento ([09:25] Diego); a unicidade com vários webhooks segue Q-F04. | Integração do worker |
| 16 | `X-Signature` é o HMAC-SHA256 do corpo do request enviado, com a secret do endpoint, na codificação decidida em Q-F10 ([09:22] Sofia). | Integração do worker |
| 17 | Durante 24 h após a rotação a secret antiga continua válida, e depois de 24 h só a nova vale ([09:21] Sofia); a forma de observar isso na assinatura depende de Q-F09. | Integração (relógio controlado) |
| 18 | Com um único worker e sem falhas de entrega, os eventos de um mesmo pedido são enviados na ordem de criação ([09:12] Diego; [09:13] Larissa); com retry, o resultado esperado depende de Q-F03. | Integração do worker |
| 19 | Rota de cadastro sem Bearer responde 401 `UNAUTHORIZED` ([09:31] Marcos; `src/middlewares/auth.middleware.ts:27-47`). | Integração |
| 20 | Evento `pendente` gravado com o worker parado é processado quando o worker volta ([09:06] Diego; [09:11] Diego); linhas presas em `processando` dependem de Q-F05. | Integração do worker |
| 21 | Revisão de segurança de HMAC e geração de secret concluída antes do deploy ([09:46] Sofia). | Revisão |
| 22 | Todo envio leva `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` com o id do cadastro de destino e `Content-Type: application/json` ([09:44] Diego; [09:44] Sofia). | Integração do worker |
| 23 | O corpo traz os campos da seção 6.8, não traz `items`, e `event_id` é igual a `X-Event-Id` ([09:25] Diego; [09:43] Diego). | Integração do worker |
| 24 | Cada registro de `GET /api/v1/webhooks/:id/deliveries` informa sucesso ou falha, payload, resposta e tempo de resposta ([09:34] Marcos); caminho final em Q-F21 e janela em Q-F18. | Integração |

## 13. Riscos e mitigação

| Risco | Origem | Mitigação |
| --- | --- | --- |
| Falha na outbox reverte a mudança de status, e o cliente vê 500 | [09:40] Bruno; `src/middlewares/error.middleware.ts:56-64` | Rollback por desenho ([ADR-001](adrs/ADR-001-outbox-no-mysql.md)); código específico em Q-F22; teste 2 (seção 12.2) |
| Cliente lento ou fora do ar atrasa a entrega em até quase 15 h | [09:17] Diego | Retry com backoff e DLQ ([ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md)); replay manual |
| Role ADMIN obtida pelo cadastro público, o que anula o gate do replay | [09:36] Sofia; `src/modules/auth/auth.routes.ts:10`; `src/modules/auth/auth.schemas.ts:7` | a definir (Q-F25) |
| Qualquer usuário autenticado gere webhooks de qualquer customer | [09:37] Sofia; `src/middlewares/auth.middleware.ts:19-25`; `prisma/schema.prisma:25-54` | a definir (Q-F06) |
| Erros de banco na transação viram 500 genérico | código: `src/middlewares/error.middleware.ts:37-64` | a definir (Q-F22) |
| Cliente não deduplica e processa duplicata | [09:25] Sofia | Documentação no portal ([09:26] Marcos); [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| Ordem por pedido quebra ao escalar para vários workers | [09:13] Diego | Um worker ([ADR-002](adrs/ADR-002-worker-separado-com-polling.md)); escala em Q-F31 |
| Outbox cresce sem arquivamento | [09:08] Diego | Arquivamento fora do escopo; Q-F30 |
| Sem métricas nem tracing para a fila | código: `package.json` (sem biblioteca de métricas); [09:29] Bruno | a definir (Q-F16) |
| Clientes sem limite de envio em pico de pedidos | [09:38] Diego | Observar e decidir depois; Q-F26 |
| Escrita extra em uma transação que roda com as opções padrão do Prisma | código: `src/modules/orders/order.service.ts:131`; [09:40] Bruno | a definir (Q-F24) |
| Duplicidade ou linha presa com mais de um worker ou queda | [09:08] Diego (estados); busca em `src/` sem lock (`FOR UPDATE` e `SKIP LOCKED` não usados) | a definir (Q-F05); single worker ([ADR-002](adrs/ADR-002-worker-separado-com-polling.md)) |
| Revisão de segurança precisa de dois dias úteis antes do deploy | [09:46] Sofia | Agendar antes do deploy ([09:49] Sofia; gate da seção 11) |

## 14. Questões em aberto

| ID | Questão | Origem da lacuna | Bloqueia o início? | Fórum |
| --- | --- | --- | --- | --- |
| Q-F01 | Onde guardar o número de tentativas já feitas e o instante do próximo envio (colunas da outbox, seção 4.1), e qual status a linha tem enquanto espera o próximo envio? A contagem já está fechada em envio inicial e 5 retentativas (seção 5.3). | [09:17] Larissa ("Decidido: 5 tentativas"); [09:08] Diego (estados listados) | Sim | Sessão de revisão da Larissa com Bruno e Diego antes de codar ([09:50] Larissa) |
| Q-F02 | O que conta como falha de entrega: respostas HTTP de erro (4xx e 5xx), redirecionamentos, erros antes do envio, e qual resposta conta como sucesso? | [09:42] Diego (só timeout citado); [09:14] Larissa (cliente offline) | Sim | Sessão de revisão da Larissa com Bruno e Diego antes de codar ([09:50] Larissa) |
| Q-F03 | Enquanto um evento está em retry, os eventos seguintes do mesmo pedido esperam ou seguem? Como desempatar linhas com o mesmo `created_at`? | [09:12] Diego (ordem por `order_id`); [09:13] Larissa (limitação sem retry); `prisma/migrations/20260519182739_init/migration.sql:60` | Sim | Sessão de revisão da Larissa com Bruno e Diego antes de codar ([09:50] Larissa) |
| Q-F04 | Para um customer com mais de um webhook ativo e elegível para o mesmo status, a outbox cria uma linha por mudança de pedido ou uma linha por webhook destinatário? Se for uma linha por evento, como se preservam o endpoint-alvo, `X-Webhook-Id`, retry, DLQ e deduplicação por entrega? | [09:25] Diego (`X-Event-Id` único por evento); [09:34] Bruno (elegibilidade pelo webhook do customer); [09:44] Sofia (`X-Webhook-Id` por envio) | Sim | Sessão de revisão da Larissa com Bruno e Diego antes de codar ([09:50] Larissa) |
| Q-F05 | Como o worker reserva uma linha (estado `processando`), e como recupera linhas presas se o processo cair? | [09:08] Diego (estados listados, sem mecanismo); busca em `src/` sem lock | Sim | Sessão de revisão da Larissa com Bruno e Diego antes de codar ([09:50] Larissa) |
| Q-F06 | Qualquer usuário autenticado pode cadastrar, listar, editar e remover webhook de qualquer customer? O mesmo vale para a rotação de secret e o histórico de entregas? | [09:32] Larissa (body ou path); [09:32] Marcos (usuários representam o cliente); [09:37] Sofia ("por enquanto sim"); `src/middlewares/auth.middleware.ts:19-25` | Sim | Revisão de segurança da Sofia antes do deploy ([09:46] Sofia) |
| Q-F07 | Criar um pedido (status PENDING) gera evento? | [09:40] Bruno (integração só em `changeStatus`); [09:00] Marcos ("quando o status ... muda"); `src/modules/orders/order.service.ts:106-113` | Não | Sessão de revisão da Larissa com Bruno e Diego antes de codar ([09:50] Larissa) |
| Q-F08 | Em qual tabela ficam as tentativas de entrega (resposta, tempo de resposta, payload por envio) para o histórico? | [09:34] Marcos (histórico pedido); [09:40] Bruno e [09:18] Diego citam só outbox e DLQ | Sim | Sessão de revisão da Larissa com Bruno e Diego antes de codar ([09:50] Larissa) |
| Q-F09 | Durante as 24 h de rotação, o envio é assinado com qual secret, e cabe mais de uma assinatura em `X-Signature`? Como a secret antiga expira, e o que acontece com uma nova rotação dentro da janela? | [09:21] Sofia ("válida por 24 horas em paralelo"); [09:20] Sofia (header `X-Signature`) | Sim | Revisão de segurança da Sofia antes do deploy ([09:46] Sofia) |
| Q-F10 | O `X-Timestamp` entra no conteúdo assinado? Qual é a codificação da assinatura (hex, base64, prefixo) e o formato do `X-Timestamp`? | [09:22] Sofia ("sobre o corpo do request"); [09:44] Diego (`X-Timestamp`) | Sim | Revisão de segurança da Sofia antes do deploy ([09:46] Sofia) |
| Q-F11 | A secret fica em texto puro ou cifrada no banco? Algum `GET` a devolve depois da criação? Qual o tamanho e a fonte de aleatoriedade da geração? A redação do logger passa a cobrir a secret e a assinatura, que hoje ela não cobre? | [09:21] Bruno (tabela guarda secret); [09:31] Marcos (devolvida na criação); [09:46] Sofia ("olhar com calma"); `src/shared/logger/index.ts:4-11` | Sim | A definir — a reunião só prevê revisão de segurança antes do deploy ([09:46] Sofia) |
| Q-F12 | No replay, o contador de tentativas zera? A linha da DLQ é removida ou marcada? Ao ir para a DLQ, a linha da outbox é removida ou marcada? Qual secret assina o reenvio? O `X-Event-Id` é mantido? O que acontece se falhar a gravação na DLQ, a atualização da linha da outbox ou o registro de quem fez o replay? | [09:18] Diego ("recoloca na outbox como pendente"); [09:52] Larissa (snapshot) | Sim | Sessão de revisão da Larissa com Bruno e Diego antes de codar ([09:50] Larissa) |
| Q-F13 | O que acontece com eventos pendentes ou em retry quando o cadastro é desativado ou removido? A remoção é física ou lógica, e o que acontece com o histórico do cadastro? | [09:21] Bruno (estado ativo); [09:33] Bruno (PATCH e DELETE) | Sim | Sessão de revisão da Larissa com Bruno e Diego antes de codar ([09:50] Larissa) |
| Q-F14 | Um cadastro sem lista de status recebe todos os status ou nenhum? | [09:33] Marcos (lista de status); [09:34] Bruno (nada insere se nenhum webhook quer) | Sim | Sessão de revisão da Larissa com Bruno e Diego antes de codar ([09:50] Larissa) |
| Q-F15 | Tamanho do batch, intervalo do polling e de retry como variável de ambiente, comportamento do worker em erro de leitura e no desligamento | [09:08] Diego ("batch pequeno"); [09:09] Diego (2 s); `src/config/env.ts:3-10` (sem variável de worker); `src/server.ts:13-21` | Sim | Sessão de revisão da Larissa com Bruno e Diego antes de codar ([09:50] Larissa) |
| Q-F16 | Quais sinais (métricas), alertas e tracing o módulo emite, e com qual ferramenta, sem biblioteca nova? Quais campos os eventos de log do worker registram? Se e como se correlaciona `changeStatus` com o worker? | [09:29] Bruno (Pino, nada novo); `package.json` sem biblioteca de métricas ou tracing; `src/middlewares/request-logger.middleware.ts:6-8` (`X-Request-Id` só no ciclo HTTP) | Não | a definir (a reunião não designou fórum) |
| Q-F17 | Nomes das colunas das tabelas novas (snake_case como na fala ou camelCase como no código), tipo da coluna de payload (JSON ou texto), chaves (inclusive unicidade de URL) e índices além de status e data de criação | [09:08] Diego (índices); [09:51] Larissa (UUID); `prisma/schema.prisma:77-81` (camelCase); [09:43] Diego (payload snake_case) | Sim | Sessão de revisão da Larissa com Bruno e Diego antes de codar ([09:50] Larissa) |
| Q-F18 | A listagem de cadastros e de histórico usa o envelope paginado com `pageSize` de até 100, ou devolve "os últimos 100"? | [09:34] Marcos ("últimos 100 webhooks"); `src/shared/http/response.ts:13-24`; `src/modules/orders/order.schemas.ts:24-25` | Sim | Sessão de revisão da Larissa com Bruno e Diego antes de codar ([09:50] Larissa) |
| Q-F19 | O limite de 64 KB é checado na inserção da outbox (e então reverte o status) ou no envio pelo worker? Para onde vai o evento recusado? | [09:24] Larissa ("erro caso ultrapasse"); [09:23] Sofia ("a gente não envia"); [09:52] Larissa (snapshot na inserção) | Sim | Sessão de revisão da Larissa com Bruno e Diego antes de codar ([09:50] Larissa) |
| Q-F20 | O `customer_id` vem no body ou no path nos cadastros e nas listagens? | [09:32] Larissa ("body ou no path"); `src/modules/customers/customer.routes.ts:16-24` (rotas planas) | Sim | Sessão de revisão da Larissa com Bruno e Diego antes de codar ([09:50] Larissa) |
| Q-F21 | Caminhos finais das rotas (com ou sem `/admin` e `/webhooks` sob `/api/v1`, caminho da rotação) e nomes dos arquivos (worker e `publishWebhookEvent`) | [09:18] Diego (`/admin/...`); [09:34] Marcos (`/webhooks/:id/deliveries`); [09:21] Sofia (endpoint sem caminho); [09:28] Bruno (nome do arquivo); `src/app.ts:67` | Sim | Sessão de revisão da Larissa com Bruno e Diego antes de codar ([09:50] Larissa) |
| Q-F22 | Status HTTP de erro de cada código `WEBHOOK_*` (os de sucesso seguem os controllers, seção 6); como `WEBHOOK_INVALID_URL` convive com o `validate`; código para falha de escrita na outbox | [09:28] Bruno (códigos de exemplo); [09:23] Sofia ("erro de validação"); `src/shared/errors/http-errors.ts:9-31`; `src/middlewares/validate.middleware.ts:25-32` | Sim | Sessão de revisão da Larissa com Bruno e Diego antes de codar ([09:50] Larissa) |
| Q-F23 | Qual biblioteca faz a chamada HTTP de saída com timeout de 10 s, e qual implementa o HMAC e a geração do `X-Event-Id`? | [09:42] Diego (timeout de 10 s); `package.json:25-34` (sem cliente HTTP) | Sim | Sessão de revisão da Larissa com Bruno e Diego antes de codar ([09:50] Larissa) |
| Q-F24 | A inserção extra na outbox exige ajustar as opções do `$transaction` de `changeStatus` (timeout ou espera)? | [09:40] Bruno e [09:41] Diego (inserção na mesma transação); `src/modules/orders/order.service.ts:131` (sem opções) | Sim | Sessão de revisão da Larissa com Bruno e Diego antes de codar ([09:50] Larissa) |
| Q-F25 | A feature restringe quem recebe a role ADMIN, já que o replay depende dela? | [09:36] Sofia (replay exige ADMIN); `src/modules/auth/auth.routes.ts:10`; `src/modules/auth/auth.schemas.ts:7` | Não (bloqueia o deploy do replay) | Revisão de segurança da Sofia antes do deploy ([09:46] Sofia) |
| Q-F26 | Haverá limite de envio por cliente quando muitos pedidos mudam de status em pouco tempo, e com qual critério? | [09:38] Diego (50 chamadas em um minuto); [09:39] Larissa ("observar e decidir depois") | Não | a definir (a reunião não designou fórum) |
| Q-F27 | Os 2 s do polling são a latência mínima ou o atraso máximo até o worker pegar o evento? | [09:10] Larissa ("latência mínima ... no pior caso"); [09:09] Diego (polling de 2 s dentro do limite de 10 s) | Não | Sessão de revisão da Larissa com Bruno e Diego antes de codar ([09:50] Larissa) |
| Q-F28 | Em que situação o código `WEBHOOK_SECRET_REQUIRED` é lançado, se a secret é gerada pela plataforma? | [09:28] Bruno (exemplo com "etc."); [09:31] Marcos (secret gerada pela plataforma) | Não | Sessão de revisão da Larissa com Bruno e Diego antes de codar ([09:50] Larissa) |
| Q-F29 | Quais são os campos básicos do pedido no payload, além de `total_cents`? | [09:43] Diego ("os campos básicos da order tipo total_cents"); [09:44] Bruno ("payload enxuto") | Sim | Sessão de revisão da Larissa com Bruno e Diego antes de codar ([09:50] Larissa) |
| Q-F30 | Prazo e mecanismo de arquivamento das linhas entregues da outbox | [09:08] Diego ("depois de 30 dias ou assim", fora do escopo) | Não | a definir (a reunião não designou fórum) |
| Q-F31 | Como escalar para múltiplos workers sem perder a ordem por pedido: particionar por `order_id` ou lock pessimista | [09:13] Diego ("problema do futuro, não agora"); [09:13] Larissa (limitação documentada) | Não | a definir (a reunião não designou fórum) |
| Q-F32 | Se e quando avisar o cliente por email quando o webhook falha repetidamente | [09:37] Marcos (proposta); [09:37] Larissa ("próxima fase, depois que a gente medir o impacto") | Não | a definir (a reunião não designou fórum) |

## 15. Referências

- Transcrição: `TRANSCRICAO.md` (reunião de 09:00 a 09:53).
- RFC: [RFC.md](RFC.md).
- ADRs: [ADR-001](adrs/ADR-001-outbox-no-mysql.md), [ADR-002](adrs/ADR-002-worker-separado-com-polling.md), [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md), [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md), [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes.md).
- Código (arquivos citados e existentes): `src/modules/orders/order.service.ts`, `src/modules/orders/order.status.ts`, `src/modules/orders/order.controller.ts`, `src/modules/orders/order.routes.ts`, `src/modules/orders/order.schemas.ts`, `src/modules/customers/customer.routes.ts`, `src/modules/auth/auth.routes.ts`, `src/modules/auth/auth.schemas.ts`, `src/modules/auth/auth.controller.ts`, `src/modules/users/user.routes.ts`, `src/app.ts`, `src/routes/index.ts`, `src/server.ts`, `src/config/database.ts`, `src/config/env.ts`, `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts`, `src/shared/http/response.ts`, `src/shared/logger/index.ts`, `src/middlewares/auth.middleware.ts`, `src/middlewares/error.middleware.ts`, `src/middlewares/validate.middleware.ts`, `src/middlewares/request-logger.middleware.ts`, `prisma/schema.prisma`, `prisma/migrations/20260519182739_init/migration.sql`, `prisma/seed.ts`, `tests/setup.ts`, `tests/helpers/factories.ts`, `tests/orders.test.ts`, `tests/auth.test.ts`, `vitest.config.ts`, `tsconfig.build.json`, `package.json`.
- Versões conferidas em `package.json`: `@prisma/client` 5.22.0 e `prisma` 5.22.0; `express` 4.21.1; `zod` 3.23.8; `pino` 9.5.0; `pino-http` 10.3.0 (declarada, não importada); `uuid` 11.0.3; `jsonwebtoken` 9.0.2; `vitest` 2.1.4; `supertest` 7.0.0; `typescript` 5.6.3; Node `>=20`.

# RFC — Sistema de Webhooks de Notificação de Pedidos

## Metadados

| Campo | Valor |
|---|---|
| **Autor** | bianavic |
| **Status** | Em revisão |
| **Data** | 2026-12-03 |
| **Revisores** | Larissa (Tech Lead); Marcos (Product Manager); Bruno (Engenheiro Pleno — Pedidos); Diego (Engenheiro Sênior — Plataforma); Sofia (Engenheira de Segurança) |

## 1. Resumo executivo (TL;DR)

- **Problema:** clientes B2B descobrem mudanças de status consultando `GET /orders` periodicamente, o que deixa a integração lenta e cara (`[09:00] Marcos`).
- **Proposta:** a mudança de status grava um evento numa tabela outbox do MySQL existente, na mesma transação; um worker em processo separado lê a outbox por polling e entrega o evento por HTTPS ao endpoint cadastrado pelo cliente, assinado com HMAC-SHA256 e uma secret por endpoint.
- **Racional principal:** atomicidade entre status e evento sem infraestrutura nova, e nenhuma chamada HTTP de cliente dentro da transação de pedidos (`[09:04] Bruno`; `[09:06] Diego`; `[09:07] Diego`).
- **Semântica de entrega:** at-least-once, com `X-Event-Id` para o cliente deduplicar; retry com envio inicial e 5 retentativas, com backoff 1m/5m/30m/2h/12h ([ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md); `[09:17] Diego`; `[09:17] Larissa`), e, depois, dead letter queue (DLQ) com replay manual por ADMIN.

## 2. Contexto e problema

**O que a reunião trouxe.** Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram formalmente para ser notificados quando o status dos seus pedidos muda; a Atlas sinalizou que pode migrar para um concorrente se não houver entrega até o fim do trimestre (`[09:00] Marcos`). Para eles, "qualquer coisa abaixo de 10 segundos já é 'tempo real'" (`[09:02] Marcos`). O fluxo é só de saída: a plataforma envia, o cliente recebe (`[09:02] Marcos`; `[09:03] Sofia`).

**O que o código faz hoje.** O OMS não tem notificação externa, eventos, filas nem webhooks: `src/worker.ts` e `src/modules/webhooks/` não existem. A mudança de status vive em `OrderService.changeStatus` (`src/modules/orders/order.service.ts:126-179`), dentro de um `$transaction` interativo do Prisma que lê o pedido, valida a transição, ajusta estoque quando a transição exige, atualiza `orders` e insere em `order_status_history`. Divergência registrada: a fala diz que a transação "decrementa stock_quantity" (`[09:04] Bruno`), mas o código só debita estoque em PENDING→PAID e só repõe no cancelamento vindo de PAID ou PROCESSING (`src/modules/orders/order.status.ts:24-37`).

**Por que não entregar dentro da transação.** Uma chamada HTTP no meio de `changeStatus` faria qualquer cliente lento travar a mudança de status de outros pedidos, e um cliente fora do ar não pode provocar rollback do status (`[09:04] Bruno`). "Síncrono está fora de questão" (`[09:06] Diego`).

## 3. Proposta técnica

```text
 API (src/server.ts)                          Worker (src/worker.ts, proposto)
 changeStatus ── $transaction ──────────┐      polling a cada 2 s, um único worker
   update orders                        │            │
   insert order_status_history          │            ▼
   publishWebhookEvent(tx, ...) ──► webhook_outbox ──► HTTPS + X-Signature ──► endpoint do cliente
                                                 │  falha: retry com backoff
                                                 └─ esgotou: webhook_dead_letter ──► replay ADMIN
```

1. **Armazenamento do evento: outbox no MySQL.** `changeStatus` chama uma função proposta `publishWebhookEvent(tx, order, fromStatus, toStatus)` que recebe o client da transação (`[09:41] Bruno`; `[09:41] Diego`) e insere o evento em `webhook_outbox` (tabela proposta). Se a inserção falhar, a mudança de status dá rollback (`[09:40] Bruno`). O filtro de status de cada webhook é aplicado na inserção (`[09:34] Bruno`), e o payload é gravado como snapshot do momento da mudança (`[09:52] Larissa`). Ver [ADR-001](adrs/ADR-001-outbox-no-mysql.md).
2. **Quem entrega: worker separado com polling.** Nova entry-point `src/worker.ts` e script `npm run worker` (ambos propostos), "mesmo banco, mesma stack", outro processo (`[09:11] Larissa`; `[09:11] Diego`), com `PrismaClient` próprio (`[09:30] Bruno`). A cada 2 s o worker busca os pendentes mais antigos em batch pequeno (`[09:09] Diego`), intervalo que cabe no limite de 10 s (`[09:09] Diego`; `[09:10] Larissa`). Há um único worker; a ordem de entrega vale só por `order_id` e só enquanto houver um worker, sem ordem global (`[09:13] Larissa`). Ver [ADR-002](adrs/ADR-002-worker-separado-com-polling.md).
3. **Protocolo e autenticação.** Entrega HTTP de saída com corpo JSON (`[09:44] Diego`), apenas para URLs `https` (`[09:23] Sofia`), com timeout de 10 s (`[09:42] Diego`). O corpo é assinado com HMAC-SHA256 e a assinatura vai em `X-Signature`; cada endpoint tem secret própria, gerada pela plataforma e rotacionável, com a antiga válida por 24 horas em paralelo (`[09:22] Sofia`). Payloads acima de 64 KB geram erro e não são enviados (`[09:24] Larissa`); o momento da checagem segue em aberto no ADR-001. Ver [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md).
4. **Semântica de entrega.** At-least-once: o cliente pode receber o mesmo evento mais de uma vez e deduplica pelo `X-Event-Id`, um UUID gerado quando o evento entra na outbox (`[09:24] Diego`; `[09:25] Diego`). Ver [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md).
5. **Retry e DLQ.** Envio inicial e 5 retentativas, com backoff 1m/5m/30m/2h/12h (`[09:17] Diego`; `[09:17] Larissa`); esgotado o teto, o evento vai para `webhook_dead_letter` (tabela proposta) com payload, motivo e timestamp (`[09:18] Diego`). O reprocessamento é manual, por endpoint admin que recoloca o evento na outbox como pendente, exige role ADMIN e registra quem o executou (`[09:18] Diego`; `[09:36] Sofia`; `[09:36] Larissa`). Ver [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md).
6. **Reuso dos padrões do projeto.** Módulo proposto `src/modules/webhooks` com controller, service, repository, routes e schemas (`[09:27] Bruno`); erros sobre `AppError` com prefixo `WEBHOOK_` (`[09:29] Larissa`); Pino, error middleware centralizado, schemas Zod e `requireRole` reaproveitados, sem dependência nova (`[09:29] Bruno`; `[09:30] Larissa`). Ver [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes.md).

A latência esperada no caminho feliz é a do polling dentro do limite de 10 s; com o cliente indisponível, o retry pode atrasar a entrega em horas. A proposta não promete ordem global nem exactly-once.

## 4. Alternativas consideradas

### 4.1 Disparo síncrono no service de orders — `[09:04] Bruno`
- **O que foi considerado:** chamar o endpoint do cliente dentro de `changeStatus`, no momento da mudança de status (`[09:03] Larissa`).
- **Por que foi descartado:** contraria o objetivo de não degradar a operação de pedidos: um cliente lento trava a mudança de status de outros pedidos, e um cliente fora do ar não tem como desfazer o status já mudado (`[09:04] Bruno`). "Síncrono está fora de questão" (`[09:06] Diego`).
- **Trade-off:** daria entrega imediata sem tabela nem processo novos, mas acoplaria a disponibilidade da transação de pedidos à de cada cliente. A outbox aceita a espera do polling e um processo a mais em troca de isolamento e atomicidade.
- **Evidência:** `[09:03] Larissa`, `[09:04] Bruno`, `[09:04] Larissa`, `[09:06] Diego`

### 4.2 Redis Streams ou fila equivalente — `[09:07] Larissa`
- **O que foi considerado:** usar Redis Streams ou outra fila dedicada para levar os eventos ao processo que entrega (`[09:07] Larissa`).
- **Por que foi descartado:** exigiria subir infraestrutura nova, e o time é pequeno: "Subir Redis Cluster pra isso é overengineering. Outbox no MySQL existente resolve" (`[09:07] Diego`).
- **Trade-off:** abre-se mão de um componente dedicado a mensageria em troca de não operar infraestrutura nova; a outbox fica no MySQL que já existe e na mesma transação SQL da mudança de status (`[09:06] Diego`).
- **Evidência:** `[09:07] Larissa`, `[09:07] Diego`, `[09:08] Larissa`

### 4.3 Trigger de banco para acordar o worker — `[09:09] Bruno`
- **O que foi considerado:** usar trigger do MySQL para o worker ser "mais reativo" que o polling (`[09:09] Bruno`).
- **Por que foi descartado:** o MySQL não tem listener nativo como o NOTIFY/LISTEN do Postgres; a trigger só executa SQL e não notifica processo externo, e avisar o worker exigiria improvisar escrita em arquivo ou chamada a endpoint (`[09:09] Diego`). O polling de 2 s já atende o limite de 10 s (`[09:09] Diego`).
- **Trade-off:** troca-se uma reação potencialmente mais rápida por um mecanismo simples e sem improviso, aceitando até 2 s de espera por evento (`[09:10] Larissa`).
- **Evidência:** `[09:09] Bruno`, `[09:09] Diego`, `[09:10] Marcos`, `[09:10] Larissa`

## 5. Questões em aberto

| Questão | O que foi decidido ou adiado | O que continua em aberto | Evidência |
|---|---|---|---|
| Rate limiting de envio por cliente | Fora do escopo agora; "observar e decidir depois" | Se haverá limite de envio quando um cliente tiver muitos pedidos mudando de status em pouco tempo, e com qual critério | `[09:38] Diego`, `[09:39] Diego`, `[09:39] Larissa` |
| Escalar para múltiplos workers | Um único worker nesta fase; ordem por pedido documentada como limitação | Como escalar sem perder a ordem por pedido: particionar por `order_id` ou lock pessimista | `[09:12] Diego`, `[09:13] Diego`, `[09:13] Larissa` |
| Aviso ao cliente quando o webhook falha (email) | Fora do escopo desta fase; registrado como "futuro" | Se e quando avisar, depois de medir o impacto | `[09:37] Marcos`, `[09:37] Larissa`, `[09:38] Marcos` |
| Permissões do CRUD de configuração | Qualquer role autenticada "por enquanto" | Como endurecer o acesso ao CRUD de webhooks | `[09:36] Marcos`, `[09:37] Sofia` |
| Arquivamento das linhas entregues da outbox | Fora do escopo da feature ("depois de 30 dias ou assim") | Prazo e mecanismo de arquivamento | `[09:08] Diego` |

As lacunas que a reunião não levantou (o que conta como falha, assinatura durante a rotação, posse de webhooks por customer, entre outras) ficam registradas nos "Pontos em aberto" de cada ADR e seguem para o FDD.

## 6. Impacto e riscos

- **Impacto arquitetural:** `changeStatus` ganha mais uma escrita, e uma falha nela passa a reverter a mudança de status (`[09:40] Bruno`). O `$transaction` hoje não recebe opções (`src/modules/orders/order.service.ts:131`); se a escrita extra pede ajuste fica em aberto no ADR-001. A outbox cresce até existir arquivamento (`[09:08] Diego`).
- **Impacto operacional:** um processo novo para subir e operar, com Prisma próprio (`[09:11] Diego`; `[09:30] Bruno`). Hoje só a API trata `SIGINT`/`SIGTERM` e desconecta o Prisma (`src/server.ts:13-21`); o desligamento do worker não foi definido. A DLQ depende de um ADMIN agir para reprocessar (`[09:18] Diego`).
- **Impacto para clientes/integradores:** o cliente precisa deduplicar por `X-Event-Id`, o que "joga responsabilidade pro cliente" (`[09:25] Sofia`), e o portal de desenvolvedor vai documentar isso (`[09:26] Marcos`). A ordem só vale por pedido e com um worker (`[09:13] Larissa`). A expectativa de 10 s vale no caminho feliz: com o cliente fora do ar, a janela de retry chega a quase 15 horas (`[09:17] Diego`), aceita pelo produto (`[09:17] Marcos`), e o cliente não é avisado das falhas nesta fase (`[09:37] Larissa`).
- **Riscos e trade-offs:**
  - **Ciclo de vida da secret.** A plataforma guarda uma secret por endpoint e duas válidas durante as 24 horas de cada rotação (`[09:21] Sofia`); já houve cliente que vazou secret em log (`[09:22] Diego`). O `redact` do Pino não cobre `secret` nem `signature` (`src/shared/logger/index.ts:4-11`), então uma secret presente em objeto logado sai em claro. A revisão de segurança da Sofia, com pelo menos dois dias úteis antes do deploy, cobre HMAC e geração de secret (`[09:46] Sofia`).
  - **Emissão da role ADMIN.** O replay depende de ADMIN, mas `POST /api/v1/auth/register` é público (`src/modules/auth/auth.routes.ts:10`) e o schema aceita `role: 'ADMIN'` no corpo (`src/modules/auth/auth.schemas.ts:7`): qualquer pessoa pode obter um token ADMIN e o gate do replay perde efeito.
  - **Posse de webhooks por customer.** O `customer_id` vem no body ou no path (`[09:32] Larissa`), o JWT carrega só `sub`, `email` e `role` (`src/middlewares/auth.middleware.ts:19-25`) e `prisma/schema.prisma` não relaciona `User` a `Customer`. Com o CRUD aberto a qualquer role autenticada (`[09:37] Sofia`), qualquer usuário autenticado poderia gerir webhooks de qualquer customer.
  - **Erros do Prisma na transação de status.** O error middleware trata só os códigos `P2002` e `P2025` do Prisma; os demais viram 500 `INTERNAL_SERVER_ERROR` (`src/middlewares/error.middleware.ts:37-64`). Uma falha de banco na inserção da outbox chega ao chamador de `changeStatus` como 500 genérico, com o status revertido.
  - **Visibilidade da fila.** O projeto não tem biblioteca de métricas nem de tracing (`package.json`), e a reunião só citou o Pino (`[09:29] Bruno`); crescimento da outbox ou da DLQ só aparece nos logs enquanto isso não for definido no FDD.

## 7. Decisões relacionadas

- [ADR-001 — Padrão outbox no MySQL existente, na mesma transação da mudança de status](adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002 — Worker em processo separado da API, com polling de 2 segundos](adrs/ADR-002-worker-separado-com-polling.md)
- [ADR-003 — Retry com backoff exponencial e dead letter queue em tabela separada](adrs/ADR-003-retry-com-backoff-e-dlq.md)
- [ADR-004 — Assinatura HMAC-SHA256 com secret por endpoint e rotação com grace period de 24 horas](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)
- [ADR-005 — Entrega at-least-once com `X-Event-Id` para deduplicação no cliente](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)
- [ADR-006 — Reuso dos padrões existentes do projeto no módulo de webhooks](adrs/ADR-006-reuso-dos-padroes-existentes.md)

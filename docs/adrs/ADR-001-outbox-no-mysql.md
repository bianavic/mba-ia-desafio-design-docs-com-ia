# ADR-001: Padrão outbox no MySQL existente, na mesma transação da mudança de status

## Status

Aceito. Decidido em `[09:08] Larissa` ("Tá decidido então: outbox em MySQL"), confirmado no resumo de `[09:48] Larissa` e nas respostas de `[09:49] Diego` e `[09:49] Bruno`.

## Contexto

Três clientes B2B pediram para ser notificados quando o status dos pedidos muda; hoje eles consultam `GET /orders` periodicamente, o que deixa a integração lenta e cara (`[09:00] Marcos`). Para eles, "qualquer coisa abaixo de 10 segundos já é 'tempo real'" (`[09:02] Marcos`). O fluxo é só de saída: a plataforma envia, o cliente recebe (`[09:02] Marcos`; `[09:03] Sofia`).

A primeira pergunta da reunião foi disparar o webhook de forma síncrona no service de orders ou usar fila ou outbox (`[09:03] Larissa`). A mudança de status acontece em `OrderService.changeStatus` (`src/modules/orders/order.service.ts:126-179`), dentro de `this.prisma.$transaction(async (tx) => ...)` (`src/modules/orders/order.service.ts:131`), sem opções de timeout. A transação lê o pedido, valida a transição, mexe no estoque quando a transição exige, atualiza `orders` e insere em `order_status_history` (`src/modules/orders/order.service.ts:151-167`).

Bruno descreveu essa transação como pesada e argumentou que uma chamada HTTP no meio dela faria "qualquer cliente lento" travar a mudança de status de outros pedidos, e que não há como dar rollback na mudança de status se o cliente estiver fora do ar (`[09:04] Bruno`).

Divergência registrada: na fala, a transação "decrementa stock_quantity dos produtos do pedido" (`[09:04] Bruno`). No código, só a transição PENDING→PAID debita estoque e o cancelamento vindo de PAID ou PROCESSING repõe; as demais transições não mexem em estoque (`src/modules/orders/order.status.ts:24-37`; `src/modules/orders/order.service.ts:151-156`).

## Decisão

Usar o padrão outbox numa tabela do MySQL que o projeto já usa (`prisma/schema.prisma`), sem fila externa:

- Quando o status do pedido muda, a mesma transação SQL que atualiza `orders` e `order_status_history` insere uma linha numa tabela `webhook_outbox` com o evento. Se a transação commita, o evento está registrado; se dá rollback, o evento some junto (`[09:06] Diego`).
- A inserção fica dentro de `changeStatus`. Se a inserção na outbox falhar, a transação inteira dá rollback: "Não pode ter caso de status mudar e evento não sair" (`[09:40] Bruno`). "Se ficar fora da transação, perde a garantia toda" (`[09:41] Diego`).
- O `OrderService` chama uma função `publishWebhookEvent(tx, order, fromStatus, toStatus)` que recebe o client da transação atual (`[09:41] Bruno`), "função pura recebendo o tx", sem injetar o repository de webhook inteiro (`[09:41] Diego`). No código, `tx` (tipo `TxClient`, `src/modules/orders/order.service.ts:24`), `order`, `from` e `to` já estão em escopo depois da gravação do histórico (`src/modules/orders/order.service.ts:132-167`).
- O evento é filtrado na inserção: se nenhum webhook do customer quer aquele status, a linha não é inserida (`[09:34] Bruno`; `[09:34] Diego`).
- A linha guarda o payload já renderizado, um snapshot do momento da mudança de status (`[09:52] Larissa`; `[09:52] Diego`; `[09:52] Bruno`).
- O id da outbox é UUID, seguindo o padrão do projeto (`[09:51] Larissa`).
- A tabela tem índice no status (pendente, processando, falhou, entregue) e em `created_at` (`[09:08] Diego`).

A leitura da outbox pelo worker está em [ADR-002](ADR-002-worker-separado-com-polling.md).

Pontos em aberto, que a reunião não fechou:

- **Cardinalidade da outbox.** Quando um customer tem mais de um webhook ativo e elegível para o mesmo status, a outbox grava uma linha por mudança de status do pedido ou uma linha por webhook destinatário? Se for uma por evento, fica em aberto como se preservam o endpoint-alvo, o `X-Webhook-Id`, o retry, a DLQ e a deduplicação de cada entrega. As falas apontam nos dois sentidos, e nenhuma decide: o `X-Event-Id` é um UUID gerado quando o evento entra na outbox e "é único por evento" (`[09:25] Diego`); a elegibilidade é checada pelos webhooks do customer, "se nenhum webhook do customer quer aquele status, nem insere" (`[09:34] Bruno`); e cada envio leva um `X-Webhook-Id` com "o id do endpoint webhook" (`[09:44] Sofia`). A escolha define a identidade da entrega e o escopo do retry, da DLQ e da deduplicação.
- Se a criação do pedido também gera evento: a integração descrita é só no `changeStatus` (`[09:40] Bruno`), enquanto o pedido dos clientes fala em ser notificado quando o status muda (`[09:00] Marcos`). `OrderService.create` grava o histórico inicial sem passar por `changeStatus` (`src/modules/orders/order.service.ts:106-113`).
- O esquema da tabela (nomes de colunas, tipo da coluna de payload): a fala usa `created_at` (`[09:08] Diego`), e as colunas do código são camelCase, como `createdAt` (`prisma/schema.prisma`).
- Se a inserção extra exige ajustar as opções do `$transaction`, que hoje não recebe nenhuma (`src/modules/orders/order.service.ts:131`).
- Em que momento se mede o limite de 64 KB do payload (`[09:24] Larissa`): na inserção, o erro reverteria a mudança de status; no envio, "a gente não envia" (`[09:23] Sofia`).

## Alternativas Consideradas

### Disparo síncrono dentro do service de orders

Chamar o endpoint do cliente durante `changeStatus`. Descartado: um cliente lento trava a mudança de status de outros pedidos, e um cliente fora do ar não pode desfazer a mudança de status (`[09:04] Bruno`). "Síncrono está fora de questão" (`[09:06] Diego`).

### Redis Streams ou fila parecida

Proposta como alternativa por `[09:07] Larissa`, que observou que ela exigiria subir mais infraestrutura. Descartada: "a gente é um time pequeno. Subir Redis Cluster pra isso é overengineering. Outbox no MySQL existente resolve" (`[09:07] Diego`).

### Guardar só o `order_id` e renderizar o payload no envio

Descartada: com o snapshot, "se o pedido mudar depois, o evento ainda reflete o estado de quando o status mudou. Senão tem caso esquisito" (`[09:52] Larissa`).

### Injetar o repository de webhook no `OrderService`

Bruno apontou que a integração o obrigaria a passar um repository ou uma função de enfileiramento (`[09:41] Bruno`). Ficou a função que recebe o `tx`: "Não precisa injetar repository inteiro" (`[09:41] Diego`).

## Consequências

**Positivas**
- Não há estado inconsistente entre o status do pedido e o evento: os dois entram ou saem juntos no mesmo commit (`[09:06] Diego`).
- A chamada HTTP ao cliente sai da transação, então um cliente lento ou fora do ar não afeta a mudança de status (`[09:04] Bruno`).
- Nenhuma infraestrutura nova: mesmo MySQL, mesmo Prisma (`[09:07] Diego`).
- O snapshot preserva o estado do pedido no momento da mudança (`[09:52] Larissa`).

**Negativas**
- `changeStatus` ganha mais uma escrita, e uma falha nela passa a reverter a mudança de status (`[09:40] Bruno`).
- A entrega deixa de ser imediata: depende de um worker que lê a tabela (ver [ADR-002](ADR-002-worker-separado-com-polling.md)).
- A tabela cresce com as linhas entregues; o arquivamento ("depois de 30 dias ou assim") ficou fora do escopo da feature (`[09:08] Diego`).

**Neutras**
- `src/modules/orders/order.service.ts` é alterado; a função `publishWebhookEvent` e as tabelas novas são a criar, em `src/modules/webhooks/` e numa nova migração em `prisma/migrations/`.

**Trade-off:** ganha-se atomicidade entre status e evento sem infraestrutura nova, ao custo de uma escrita a mais na transação crítica de pedidos e de uma tabela que cresce até haver arquivamento.

## Referências

- `[09:00] Marcos`, `[09:02] Marcos`, `[09:03] Larissa`, `[09:04] Bruno`, `[09:06] Diego`, `[09:07] Larissa`, `[09:07] Diego`, `[09:08] Diego`, `[09:08] Larissa`, `[09:34] Bruno`, `[09:40] Bruno`, `[09:41] Bruno`, `[09:41] Diego`, `[09:48] Larissa`, `[09:51] Larissa`, `[09:52] Larissa`
- `src/modules/orders/order.service.ts:126-179`
- `src/modules/orders/order.status.ts:24-37`
- `prisma/schema.prisma`

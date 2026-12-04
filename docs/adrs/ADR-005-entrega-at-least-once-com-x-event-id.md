# ADR-005: Entrega at-least-once com `X-Event-Id` para deduplicação no cliente

## Status

Aceito. Proposto em `[09:24] Diego`, decidido em `[09:26] Larissa` ("At-least-once com X-Event-Id pra dedup do lado do cliente. Decisão"), confirmado no resumo de `[09:48] Larissa` ("Idempotência por X-Event-Id, garantia at-least-once") e nas respostas de `[09:49] Diego` e `[09:49] Bruno`.

## Contexto

A outbox ([ADR-001](ADR-001-outbox-no-mysql.md)), o worker ([ADR-002](ADR-002-worker-separado-com-polling.md)) e o retry ([ADR-003](ADR-003-retry-com-backoff-e-dlq.md)) aceitam reenviar um evento: um timeout de 10 segundos é tratado como falha e marcado para retry (`[09:42] Diego`), e o replay manual recoloca um evento da DLQ na outbox (`[09:18] Diego`). A reunião precisava dizer o que o cliente pode esperar quanto a duplicatas e como as reconhece.

## Decisão

A plataforma garante entrega at-least-once: o cliente pode receber o mesmo evento mais de uma vez e "tem que estar preparado" (`[09:24] Diego`).

Para deduplicar, cada envio leva o header `X-Event-Id` com um UUID gerado quando o evento entra na outbox, único por evento; se o cliente recebeu duas vezes, ele dedupica pelo `event_id` do lado dele (`[09:25] Diego`). O mesmo identificador vai no corpo, no campo `event_id` (`[09:43] Diego`).

A necessidade de deduplicar fica documentada em destaque no portal de desenvolvedor para os clientes (`[09:26] Marcos`).

Pontos em aberto, que a reunião não fechou:

- **Unicidade com vários endpoints.** Quando o customer tem mais de um webhook ativo e elegível para o mesmo status (`[09:34] Bruno`), cada envio leva o seu `X-Webhook-Id` (`[09:44] Sofia`), e o `X-Event-Id` é "único por evento" (`[09:25] Diego`). Não foi decidido se a outbox grava uma linha por mudança de status do pedido ou uma linha por webhook destinatário; nenhuma dessas falas decide. Se os envios do mesmo evento compartilham o `X-Event-Id` e como se faz a deduplicação por entrega dependem dessa escolha (ver [ADR-001](ADR-001-outbox-no-mysql.md)).
- **Replay.** Se o evento recolocado na outbox pelo replay (`[09:18] Diego`) mantém o `event_id` original: não discutido.

## Alternativas Consideradas

### Exactly-once

Descartada: "Garantir exactly-once exigiria coordenação dos dois lados e fica muito mais complexo. At-least-once com event_id resolve 99% dos casos" (`[09:25] Diego`). Diego citou Stripe e GitHub como precedentes do modelo escolhido (`[09:25] Diego`).

### At-most-once, sem reenvio

Plausível, não discutida. Seria incompatível com o retry já decidido para clientes fora do ar ([ADR-003](ADR-003-retry-com-backoff-e-dlq.md); `[09:17] Larissa`).

## Consequências

**Positivas**
- O sistema pode reenviar sem coordenar com o cliente, o que mantém o worker e o retry simples (`[09:25] Diego`).
- O modelo segue o padrão de mercado que os clientes já conhecem (`[09:25] Diego`).

**Negativas**
- A responsabilidade de deduplicar fica com o cliente: "Isso joga responsabilidade pro cliente" (`[09:25] Sofia`).
- Um cliente que ignore o `X-Event-Id` processa duplicatas (`[09:24] Diego`).

**Neutras**
- O UUID segue o padrão de ids do projeto (`[09:51] Larissa`): os modelos usam `String @id @default(uuid()) @db.Char(36)`, exceto `OrderNumberSequence`, que usa `Int` (`prisma/schema.prisma`).
- A garantia de ordem é separada desta decisão e vale só por pedido, com um worker ([ADR-002](ADR-002-worker-separado-com-polling.md)).

**Trade-off:** ganha-se um reenvio simples e sem coordenação entre as partes, ao custo de transferir ao cliente a deduplicação por `X-Event-Id`.

## Referências

- `[09:18] Diego`, `[09:24] Diego`, `[09:25] Diego`, `[09:25] Sofia`, `[09:26] Marcos`, `[09:26] Larissa`, `[09:42] Diego`, `[09:43] Diego`, `[09:44] Sofia`, `[09:48] Larissa`, `[09:51] Larissa`
- `prisma/schema.prisma`

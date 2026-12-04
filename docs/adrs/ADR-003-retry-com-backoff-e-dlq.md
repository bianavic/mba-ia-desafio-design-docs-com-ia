# ADR-003: Retry com backoff exponencial e dead letter queue em tabela separada

## Status

Aceito. O retry foi decidido em `[09:17] Larissa` ("Decidido: 5 tentativas, backoff 1m/5m/30m/2h/12h"); a DLQ em tabela separada e o replay manual foram propostos em `[09:18] Diego` e anotados em `[09:19] Larissa`. Tudo confirmado no resumo de `[09:48] Larissa` e nas respostas de `[09:49] Diego` e `[09:49] Bruno`.

## Contexto

O worker ([ADR-002](ADR-002-worker-separado-com-polling.md)) vai encontrar clientes fora do ar: "Se o cliente tá offline, o que a gente faz?" (`[09:14] Larissa`). A reunião citou o caso de um cliente com "indisponibilidade de duas horas em manutenção planejada" (`[09:16] Diego`). Ao mesmo tempo, um evento não pode ficar "pendurado pra sempre se o cliente sumiu" (`[09:15] Diego`).

A única condição de falha nomeada na reunião é o timeout: a chamada HTTP do worker tem 10 segundos, e o cliente que não responde nesse prazo "a gente trata como falha e marca pra retry" (`[09:42] Diego`; `[09:42] Sofia`).

## Decisão

**Retry.** Backoff exponencial com teto de tentativas; esgotado o teto, a falha é considerada permanente e o evento vai para a DLQ (`[09:15] Diego`). O teto é o envio inicial e 5 retentativas (`[09:15] Diego`; `[09:16] Larissa`), com a progressão 1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas (`[09:17] Diego`; `[09:17] Larissa`):

| Retentativa | Intervalo após a falha anterior |
|---|---|
| 1 | 1 min |
| 2 | 5 min |
| 3 | 30 min |
| 4 | 2 h |
| 5 | 12 h |

Se a 5ª retentativa também falhar, o evento vai para a DLQ. A contagem segue a estimativa de Diego, "quase 15 horas entre primeira falha e última tentativa" (`[09:17] Diego`): os cinco intervalos somam 14h36, então a última tentativa só ocorre depois do quinto intervalo; com 5 envios no total seriam usados só quatro intervalos e a última sairia 2h36 após a primeira falha. A fala de `[09:16] Diego` vai no mesmo sentido, ao contar as tentativas depois da falha: com 3, o sistema "retentaria três vezes em 30 minutos". O resumo final diz "total 5 tentativas" (`[09:48] Larissa`), o que é compatível se "tentativa" for lida como retentativa. Marcos achou o total aceitável: um cliente fora do ar por 15 horas "já tá com problema sério dele" (`[09:17] Marcos`).

**DLQ.** Tabela separada `webhook_dead_letter`, com o payload, o motivo da falha e o timestamp; deixa "mais limpa a leitura da outbox principal" e "fica como evidence pra debug e reprocessamento" (`[09:18] Diego`; `[09:18] Bruno`).

**Reprocessamento.** Manual, por endpoint admin `POST /admin/webhooks/dead-letter/:id/replay`, que "recoloca na outbox como pendente" (`[09:18] Diego`; `[09:19] Larissa`). O endpoint exige role ADMIN, reaproveitando o `requireRole` existente (`[09:36] Larissa`; `src/middlewares/auth.middleware.ts:49-61`), porque "mexer em fila de entrega de notificação não é coisa de operador", e registra em log quem fez o replay, para auditoria (`[09:36] Sofia`).

Pontos em aberto, que a reunião não fechou:

- **O que conta como falha.** Só o timeout foi citado (`[09:42] Diego`). Resposta HTTP de erro (4xx, 5xx) ou redirecionamento: não discutido.
- **Retry e ordem por pedido.** Se um evento em espera segura os seguintes do mesmo pedido: ver [ADR-002](ADR-002-worker-separado-com-polling.md).
- **Semântica do replay.** Além de "recoloca na outbox como pendente" (`[09:18] Diego`): se a linha da outbox é removida ou marcada quando o evento vai para a DLQ, se o contador de tentativas zera, se a linha da DLQ é removida ou marcada e com qual secret o evento é reassinado não foram discutidos.
- **Caminho do endpoint.** A rota foi citada sem prefixo; no código todos os routers ficam sob `/api/v1` e não existe prefixo `/admin` (`src/app.ts:67`; `src/routes/index.ts:21-31`).
- **Quem tem ADMIN.** `POST /api/v1/auth/register` é público e aceita `role: 'ADMIN'` no corpo (`src/modules/auth/auth.routes.ts:10`; `src/modules/auth/auth.schemas.ts:7`). O gate do replay existe, mas a emissão da role não é restrita; a reunião não tratou disso.

## Alternativas Consideradas

### Retry indefinido com backoff

Citada por `[09:15] Diego` como posição que "algumas pessoas defendem". Descartada: deixa o evento "pendurado pra sempre se o cliente sumiu".

### Três tentativas

Proposta por `[09:16] Bruno` como "mais agressivo". Descartada: "3 é pouco"; uma indisponibilidade de manhã esgotaria as tentativas em 30 minutos, e já houve cliente fora do ar por duas horas (`[09:16] Diego`).

### Marcar "failed" na própria outbox

Posta como opção por `[09:17] Larissa`. Preterida pela tabela separada, que deixa a outbox principal mais limpa e serve de evidência para debug e reprocessamento (`[09:18] Diego`).

### Avisar o cliente por email quando o webhook falha

Proposta por `[09:37] Marcos`. Adiada: "Email tá fora de escopo dessa fase. Talvez próxima fase, depois que a gente medir o impacto" (`[09:37] Larissa`).

## Consequências

**Positivas**
- Indisponibilidades de horas, como a manutenção de duas horas citada, são cobertas sem intervenção (`[09:16] Diego`).
- Nenhum evento fica em retry para sempre: depois do teto ele é considerado falha permanente e movido para a DLQ (`[09:15] Diego`).
- A DLQ guarda payload e motivo, o que dá material para debug e reprocessamento (`[09:18] Diego`).
- O replay é restrito a ADMIN e auditado em log (`[09:36] Sofia`).

**Negativas**
- O cliente pode receber um evento horas depois da mudança de status (`[09:17] Diego`).
- O reprocessamento depende de um ADMIN agir; nada é reenviado da DLQ sozinho (`[09:18] Diego`).
- O cliente não é avisado de que suas entregas estão falhando; o email ficou para outra fase (`[09:37] Larissa`).

**Neutras**
- A tabela `webhook_dead_letter` e o endpoint de replay são a criar, no módulo de webhooks.

**Trade-off:** ganha-se tolerância a indisponibilidades de até horas e um destino final claro para eventos que falham, ao custo de entregas muito atrasadas no pior caso e de reprocessamento manual.

## Referências

- `[09:14] Larissa`, `[09:15] Diego`, `[09:16] Bruno`, `[09:16] Diego`, `[09:16] Larissa`, `[09:17] Diego`, `[09:17] Marcos`, `[09:17] Larissa`, `[09:18] Diego`, `[09:18] Bruno`, `[09:19] Larissa`, `[09:36] Sofia`, `[09:36] Larissa`, `[09:37] Larissa`, `[09:42] Diego`, `[09:48] Larissa`
- `src/middlewares/auth.middleware.ts:49-61`
- `src/app.ts:67`
- `src/modules/auth/auth.routes.ts:10`

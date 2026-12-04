# ADR-006: Reuso dos padrões existentes do projeto no módulo de webhooks

## Status

Aceito. Decidido em `[09:30] Larissa` ("Decisão: reuso máximo do que já existe"), confirmado no resumo de `[09:48] Larissa` e nas respostas de `[09:49] Diego` e `[09:49] Bruno`.

## Contexto

O OMS já tem padrões estabelecidos, e a reunião discutiu se o módulo de webhooks os segue (`[09:27] Larissa` abre o bloco "estrutura do código e padrões"). O time é pequeno e quer evitar infraestrutura nova ([ADR-001](ADR-001-outbox-no-mysql.md); `[09:07] Diego`). No código:

- **Módulos.** Cada domínio é uma pasta em `src/modules/` com `*.controller.ts`, `*.service.ts`, `*.repository.ts`, `*.routes.ts` e `*.schemas.ts`; `src/modules/orders/` é o exemplo completo. As peças são montadas à mão em `buildControllers` (`src/app.ts:26-53`), e os routers são registrados em `buildApiRouter` (`src/routes/index.ts:13-31`).
- **Erros.** `AppError(message, statusCode, errorCode, details?)` (`src/shared/errors/app-error.ts:3-16`) e subclasses em `src/shared/errors/http-errors.ts`, como `InvalidStatusTransitionError` (`INVALID_STATUS_TRANSITION`) e `InsufficientStockError` (`INSUFFICIENT_STOCK`) (`src/shared/errors/http-errors.ts:45-63`). Códigos em UPPER_SNAKE_CASE.
- **Error middleware.** `src/middlewares/error.middleware.ts:14-64` converte `AppError` em `{ error: { code, message, details? } }`, `ZodError` em 400 `VALIDATION_ERROR` e dois códigos do Prisma; o resto vira 500.
- **Logger.** Pino único em `src/shared/logger/index.ts:13-32`.
- **Validação.** Schemas Zod por módulo aplicados pelo middleware `validate` (`src/middlewares/validate.middleware.ts:11-37`).
- **Autorização.** `requireRole(...roles)` (`src/middlewares/auth.middleware.ts:49-61`), hoje usado em `GET /users/:id` (`src/modules/users/user.routes.ts:12-18`).

## Decisão

O módulo de webhooks reaproveita o que já existe e fica "como módulo igual aos outros" (`[09:30] Larissa`):

- **Estrutura.** Pasta `src/modules/webhooks` (a criar) com controller, service, repository, routes e schemas (`[09:27] Bruno`). A lógica de processamento do worker também fica no módulo; `src/worker.ts` (a criar) é só a entry-point (`[09:28] Bruno`; [ADR-002](ADR-002-worker-separado-com-polling.md)).
- **Erros.** Classes baseadas em `AppError`, no mesmo formato das existentes, com códigos prefixados por `WEBHOOK_`, por exemplo `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL` e `WEBHOOK_SECRET_REQUIRED` (`[09:28] Bruno`). "Prefixo WEBHOOK_ pra tudo do módulo" (`[09:29] Larissa`).
- **Logger e error middleware.** O Pino "já tá no projeto inteiro. Não vamos botar nada novo"; o middleware de erro centralizado trata os erros do módulo (`[09:29] Bruno`).
- **Schemas Zod e padrão de códigos de erro** entram na lista de reuso (`[09:30] Larissa`).
- **Autorização.** O replay da DLQ exige ADMIN pelo `requireRole` existente (`[09:36] Larissa`; [ADR-003](ADR-003-retry-com-backoff-e-dlq.md)). O CRUD de configuração aceita qualquer role autenticada "por enquanto" (`[09:37] Sofia`).
- **Ids.** UUID, "segue o padrão do resto do projeto" (`[09:51] Larissa`).

Onde o reuso não encaixa sem mudança, conforme o código:

- **Códigos `WEBHOOK_*` nas subclasses.** `NotFoundError`, `ValidationError`, `UnauthorizedError` e `ForbiddenError` fixam o código no construtor (`src/shared/errors/http-errors.ts:9-31`); só `BadRequestError`, `ConflictError` e `UnprocessableEntityError` aceitam código por parâmetro (`src/shared/errors/http-errors.ts:3-7`, `src/shared/errors/http-errors.ts:33-43`), e `AppError` aceita qualquer código. Um `WEBHOOK_NOT_FOUND` não sai de `NotFoundError` como ela está. O status HTTP de cada código `WEBHOOK_*` não foi discutido.
- **Validação de URL.** O `validate` converte todo `ZodError` em `VALIDATION_ERROR` (`src/middlewares/validate.middleware.ts:25-32`); um `WEBHOOK_INVALID_URL` vindo do schema Zod não sai com esse código sem tratamento próprio.
- **Erros do Prisma.** A fala diz que o middleware "vai pegar nossos erros sem precisar mudar nada" (`[09:29] Bruno`). Isso vale para `AppError`; do Prisma, o middleware só trata `P2002` (409) e `P2025` (404), e os demais caem no 500 `INTERNAL_SERVER_ERROR` (`src/middlewares/error.middleware.ts:37-64`).
- **Registro do módulo.** Um módulo novo exige editar `src/app.ts` e `src/routes/index.ts`, porque o tipo `Controllers` e as rotas são listados à mão (`src/routes/index.ts:13-28`).
- **Prefixo das rotas.** As rotas citadas na reunião vêm sem prefixo, como `POST /admin/webhooks/dead-letter/:id/replay` (`[09:18] Diego`) e `GET /webhooks/:id/deliveries` (`[09:34] Marcos`); o código monta tudo sob `/api/v1` (`src/app.ts:67`) e não tem prefixo `/admin`.
- **Vínculo usuário e customer.** O `customer_id` vem no body ou no path, não do JWT (`[09:32] Larissa`). O JWT carrega só `sub`, `email` e `role` (`src/middlewares/auth.middleware.ts:19-25`), e não há relação entre `User` e `Customer` (`prisma/schema.prisma`), então o código não sabe a qual customer um usuário pertence.
- **Redact do logger.** A lista de campos mascarados não tem `secret` nem `signature` (`src/shared/logger/index.ts:4-11`; ver [ADR-004](ADR-004-hmac-sha256-com-secret-por-endpoint.md)).
- **Nomes de campos.** O payload do webhook foi descrito em snake_case (`order_id`, `from_status`, `total_cents`, `[09:43] Diego`), enquanto a API e as colunas do projeto usam camelCase (`src/modules/orders/order.schemas.ts`; `prisma/schema.prisma`). O payload é um contrato novo; o nome das colunas das tabelas novas não foi decidido.

## Alternativas Consideradas

### Introduzir bibliotecas ou padrões novos para o módulo

Plausível, não discutida como opção. A reunião só registrou a posição contrária: "Não vamos botar nada novo" (`[09:29] Bruno`), dentro do reuso máximo (`[09:30] Larissa`).

### Códigos de erro sem prefixo de módulo

Plausível, não discutida. Seguiria ao pé da letra os códigos existentes, que não têm prefixo de módulo (`INSUFFICIENT_STOCK`, `INVALID_STATUS_TRANSITION` em `src/shared/errors/http-errors.ts:45-63`). A reunião fixou o prefixo direto: "Prefixo WEBHOOK_ pra tudo do módulo" (`[09:29] Larissa`), mantendo o formato UPPER_SNAKE_CASE (`[09:28] Bruno`).

## Consequências

**Positivas**
- Quem conhece o OMS reconhece a estrutura, os erros e os logs do módulo (`[09:27] Bruno`).
- Erros `AppError` do módulo saem no formato de resposta já usado pela API, sem mudar o middleware (`src/middlewares/error.middleware.ts:15-24`).
- Nenhuma dependência nova (`[09:29] Bruno`).

**Negativas**
- Os pontos listados acima exigem ajuste: classes ou uso direto de `AppError` para os códigos `WEBHOOK_*`, tratamento de URL inválida, registro manual do módulo e cuidado com a secret nos logs.
- A posse de webhooks por customer não tem apoio no código atual e o CRUD fica aberto a qualquer role autenticada (`[09:37] Sofia`).
- O reuso herda a falta de métricas e tracing: o projeto não tem biblioteca para isso (`package.json`), e só o Pino foi citado (`[09:29] Bruno`).

**Neutras**
- Endurecer as permissões do CRUD ficou para depois: "Mais pra frente a gente pode endurecer" (`[09:37] Sofia`).

**Trade-off:** ganha-se consistência com o resto do OMS e nenhuma dependência nova, ao custo de herdar as limitações dos padrões atuais, que pedem ajustes pontuais em erros, validação, rotas e logs.

## Referências

- `[09:07] Diego`, `[09:18] Diego`, `[09:27] Larissa`, `[09:27] Bruno`, `[09:28] Bruno`, `[09:29] Larissa`, `[09:29] Bruno`, `[09:30] Larissa`, `[09:32] Larissa`, `[09:34] Marcos`, `[09:36] Larissa`, `[09:37] Sofia`, `[09:41] Bruno`, `[09:41] Diego`, `[09:43] Diego`, `[09:48] Larissa`, `[09:51] Larissa`
- `src/modules/orders/`
- `src/app.ts:26-53`
- `src/routes/index.ts:13-31`
- `src/shared/errors/app-error.ts:3-16`
- `src/shared/errors/http-errors.ts`
- `src/middlewares/error.middleware.ts:14-64`
- `src/middlewares/validate.middleware.ts:11-37`
- `src/middlewares/auth.middleware.ts:49-61`
- `src/shared/logger/index.ts`

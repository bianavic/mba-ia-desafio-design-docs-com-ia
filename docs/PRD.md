# PRD — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| **Autor** | bianavic |
| **Status** | Em revisão |
| **Data** | 2026-12-04 |
| **Documentos relacionados** | [RFC](RFC.md) · [FDD](FDD.md) · [ADRs](adrs/) |

Este documento responde "por que e o quê". Como a solução funciona por dentro está no [RFC](RFC.md) e nos ADRs; como construí-la, no [FDD](FDD.md). Toda afirmação cita a fala da reunião (`TRANSCRICAO.md`, no formato `[hh:mm] Nome`) ou um caminho do código.

## 1. Resumo e contexto da feature

O OMS vai avisar os sistemas das empresas clientes sempre que o status de um pedido delas mudar. O aviso é um **webhook**: uma chamada HTTP que a plataforma faz para um endereço (URL) cadastrado pelo cliente, levando os dados da mudança. O fluxo é só de saída, da plataforma para o cliente ([09:02] Marcos; [09:03] Sofia).

O pedido veio formalmente de três clientes B2B, Atlas Comercial, MaxDistribuição e Nova Cargo, que hoje descobrem mudanças consultando a lista de pedidos de tempos em tempos ([09:00] Marcos). Para eles, "qualquer coisa abaixo de 10 segundos já é 'tempo real'" ([09:02] Marcos).

Há pressão de prazo: a Atlas sinalizou que pode migrar para um concorrente se a entrega não sair até o fim do trimestre ([09:00] Marcos), e depois pediu a feature para o fim de novembro ([09:45] Marcos). A estimativa do time é de três sprints, com a revisão de segurança incluída no fim ([09:47] Larissa). As duas datas não foram conciliadas (PRD-Q-01).

## 2. Problema e motivação

### O problema

**Integração lenta e cara.**
- Os clientes fazem polling, ou seja, consultam `GET /orders` periodicamente para ver se algo mudou, o que deixa a integração "lenta e cara pra eles" ([09:00] Marcos). A rota existe hoje em `src/modules/orders/order.routes.ts:16`.
- O OMS não tem hoje nenhum mecanismo de notificação externa: não há webhook, evento, fila nem worker no código, e os módulos de `src/modules/` são só `auth`, `customers`, `orders`, `products` e `users`.

**Informação atrasada e trabalho manual.**
- O que importa ao cliente é que a informação "não fique pendurado e eles tenham que ficar atualizando manualmente" ([09:02] Marcos).

**Risco comercial.**
- A Atlas pode migrar para o concorrente se não receber a feature até o fim do trimestre ([09:00] Marcos).

**Confiança no que chega de fora.**
- As notificações levam dados de pedidos para fora da infraestrutura da plataforma; o cliente precisa conseguir validar que a chamada veio mesmo do OMS e que ninguém alterou o conteúdo no caminho ([09:19] Sofia).

**Clientes também ficam fora do ar.**
- Já houve cliente com duas horas de indisponibilidade em manutenção planejada ([09:16] Diego); uma notificação feita nesse intervalo não pode se perder.

### A oportunidade

| Dor | Funcionalidade que responde |
|---|---|
| Integração lenta e cara por polling | Notificação de mudança de status, configurada pelo cadastro de webhook e pelo filtro de eventos por status |
| Informação atrasada e trabalho manual | Notificação de mudança de status em menos de 10 s, com conteúdo suficiente para o cliente agir sem consultar a API |
| Risco comercial | O conjunto da feature, entregue dentro do prazo pedido pela Atlas (seção 9) |
| Confiança no que chega de fora | Assinatura das notificações e rotação da secret |
| Clientes também ficam fora do ar | Retentativas automáticas, fila de falhas definitivas com reprocessamento manual e histórico de entregas |

## 3. Público-alvo e cenários de uso

### Usuários

**Empresas clientes B2B** (Atlas Comercial, MaxDistribuição, Nova Cargo; [09:00] Marcos)
- Receber em menos de 10 s a mudança de status dos próprios pedidos ([09:02] Marcos).
- Validar a origem e a integridade de cada notificação ([09:19] Sofia).
- Reconhecer notificações repetidas, porque a mesma notificação pode chegar mais de uma vez ([09:24] Diego).

**Usuário que opera pela API em nome do cliente**
- Cadastra e mantém os webhooks pela API do OMS, autenticado com o token (JWT) do sistema; "a gente tem usuários que representam o cliente" ([09:32] Marcos).
- Informa o cliente (customer) dono do webhook no corpo ou no caminho da chamada, não pelo token ([09:32] Larissa). No código, o token carrega só identificador, email e perfil do usuário (`src/middlewares/auth.middleware.ts:19-25`), e `prisma/schema.prisma` não liga usuário a cliente; a regra de quem pode gerir os webhooks de qual cliente está em aberto (Q-F06).
- Qualquer perfil autenticado pode gerir os webhooks, "por enquanto" ([09:37] Sofia). Os perfis do sistema são ADMIN e OPERATOR (`prisma/schema.prisma`, enum `UserRole`).

**Administrador da plataforma (perfil ADMIN)**
- Reprocessa manualmente as notificações que falharam de vez; "mexer em fila de entrega de notificação não é coisa de operador" ([09:36] Sofia).
- Deixa registrado quem fez cada reprocessamento, para auditoria ([09:36] Sofia).

### Histórias de usuário

#### PRD-FR-01. Cadastro de webhook
- Como usuário que opera em nome do cliente, quero cadastrar a URL que receberá as notificações e os status que interessam, para que o sistema do cliente passe a ser avisado ([09:31] Marcos).
- Como usuário que opera em nome do cliente, quero receber a secret gerada pela plataforma na resposta do cadastro, para configurar a verificação no sistema do cliente ([09:31] Marcos).

#### PRD-FR-02. Gestão dos webhooks cadastrados
- Como usuário que opera em nome do cliente, quero listar os webhooks de um cliente, para saber o que está configurado ([09:33] Bruno).
- Como usuário que opera em nome do cliente, quero editar ou remover um webhook, para acompanhar mudanças de endereço ou desligar um destino ([09:33] Bruno).

#### PRD-FR-03. Filtro de eventos por status
- Como usuário que opera em nome do cliente, quero escolher por webhook quais status quero receber, por exemplo "só quando vira SHIPPED e DELIVERED", para não receber o que não uso ([09:33] Marcos).

#### PRD-FR-04. Notificação de mudança de status
- Como empresa cliente, quero ser notificada quando o status de um pedido meu muda, para deixar de consultar a lista de pedidos periodicamente ([09:00] Marcos).
- Como o sistema, quero registrar a notificação junto com a mudança de status, para que não exista mudança de status sem notificação ([09:40] Bruno).

#### PRD-FR-05. Conteúdo da notificação
- Como empresa cliente, quero que a notificação traga o pedido, o status anterior e o novo, para agir sem precisar consultar a API ([09:43] Diego).
- Como empresa cliente com vários webhooks, quero saber qual cadastro recebeu cada envio, para encaminhar a notificação ao sistema certo ([09:44] Sofia).

#### PRD-FR-06. Assinatura das notificações
- Como empresa cliente, quero verificar a assinatura de cada notificação com a minha secret, para ter certeza de que veio do OMS e não foi alterada ([09:19] Sofia; [09:20] Sofia).

#### PRD-FR-07. Rotação da secret
- Como usuário que opera em nome do cliente, quero pedir uma nova secret pela API, para responder a um vazamento ([09:21] Sofia; [09:22] Diego).
- Como empresa cliente, quero que a secret antiga continue válida por 24 horas, para ter tempo de migrar meus sistemas ([09:21] Sofia).

#### PRD-FR-08. Retentativas automáticas
- Como empresa cliente, quero que uma notificação que falhou seja reenviada mais tarde, para não perdê-la durante uma indisponibilidade minha ([09:14] Larissa; [09:16] Diego).

#### PRD-FR-09. Falhas definitivas e reprocessamento manual
- Como administrador, quero que as notificações que esgotaram as retentativas fiquem guardadas com o motivo da falha, para investigar e reprocessar ([09:18] Diego).
- Como administrador, quero reprocessar manualmente uma notificação guardada, para entregá-la depois que o cliente se recuperar ([09:18] Diego; [09:36] Larissa).

#### PRD-FR-10. Histórico de entregas
- Como usuário que opera em nome do cliente, quero ver os últimos envios de um webhook com sucesso ou falha, conteúdo, resposta e tempo de resposta, para diagnosticar a integração ([09:34] Marcos).

## 4. Objetivos e métricas de sucesso

| Objetivo | Resultado pretendido | Métrica e meta numérica | Fronteira de medição | Origem |
|---|---|---|---|---|
| **Notificar** a mudança de status em "tempo real" | O cliente deixa de depender do polling para saber que o pedido mudou | Tempo entre a mudança de status e o recebimento da notificação pelo endpoint do cliente: **menos de 10 s** | Só o caminho feliz: endpoint do cliente disponível e respondendo à primeira tentativa. Não é SLA: com o endpoint fora do ar, a entrega depende das retentativas e pode levar horas (próxima linha) | [09:02] Marcos; polling de 2 s em [09:09] Diego e [09:10] Larissa |
| **Garantir** que nenhuma mudança de status fique sem notificação | O status e a notificação existem juntos ou não existem | Mudanças de status confirmadas sem notificação registrada, entre as que têm webhook interessado: **0** | Mudanças de status de pedidos cujo cliente tem webhook cuja lista inclui o novo status | [09:06] Diego; [09:40] Bruno |
| **Cobrir** indisponibilidades do endpoint do cliente sem intervenção | Uma indisponibilidade temporária não faz o cliente perder a notificação | Janela de retentativas: envio inicial e **5 retentativas**, após 1 min, 5 min, 30 min, 2 h e 12 h; "quase 15 horas" entre a primeira falha e a última tentativa | Endpoint que volta a responder dentro da janela recebe a notificação sem ação de ninguém; depois da janela, a notificação vai para a fila de falhas definitivas | [09:17] Larissa; [09:17] Diego |

Como medir: a reunião não definiu métricas de produção, e o projeto não tem biblioteca de métricas. Os sinais candidatos e a pendência estão no [FDD, seção 9.2](FDD.md#92-métricas) (Q-F16). Até lá, as metas são verificadas pelos critérios do [FDD, seção 12.2](FDD.md#122-critérios) (critérios 1, 2, 7 e 9). Se os 2 s do polling são o mínimo ou o máximo de espera é Q-F27.

**Guardrail.** A mudança de status do pedido não espera o endpoint do cliente: um cliente lento não pode travar a mudança de status de outros pedidos ([09:04] Bruno; [09:06] Diego).

## 5. Escopo

### Incluso

- PRD-FR-01 a PRD-FR-10 (seção 6).
- Requisitos não funcionais PRD-NFR-01 a PRD-NFR-14 (seção 7).
- Documentação de integração no portal de desenvolvedor, a cargo do PM ([09:26] Marcos; [09:40] Marcos).

### Fora de escopo

| Item | Situação | Motivo | Origem |
|---|---|---|---|
| Email ao cliente quando o webhook falha repetidamente | Adiado | "Fora de escopo dessa fase"; talvez na próxima, depois de medir o impacto; registrado como "futuro" | [09:37] Larissa; [09:38] Marcos |
| Dashboard visual para o cliente ver seus webhooks | Descartado | "Não, agora não. Só endpoints"; painel é projeto separado do time de frontend | [09:39] Marcos; [09:40] Larissa |
| Limite de envio por cliente (rate limiting) | Adiado (em aberto) | Fora do escopo agora; "observar e decidir depois" (ver Questões em aberto, Q-F26) | [09:39] Diego; [09:39] Larissa |
| Webhooks de entrada (cliente enviando para a plataforma) | Descartado | "Só saindo da gente pra eles" | [09:02] Marcos; [09:03] Sofia |
| Garantia de entrega exatamente uma vez (exactly-once) | Descartado | Exigiria coordenação dos dois lados; at-least-once com identificador do evento resolve | [09:25] Diego |
| Garantia de ordem global entre pedidos | Descartado | Os clientes nunca pediram; a ordem vale só por pedido e com um worker | [09:13] Larissa; [09:14] Marcos |
| Retentar para sempre ou só 3 vezes | Descartado | Retentar para sempre deixa evento pendurado; 3 vezes é pouco para uma indisponibilidade de horas | [09:15] Diego; [09:16] Diego |
| Secret única para toda a plataforma | Descartado | "Se vaza uma, vaza tudo" | [09:21] Sofia |
| Truncar notificação acima do limite de tamanho | Descartado | Acima do limite, erro: "se chegou nesse tamanho, tem algo errado" | [09:23] Sofia; [09:24] Larissa |
| Itens do pedido na notificação | Descartado | Mantém o conteúdo enxuto; o cliente consulta `GET /orders/:id` se quiser detalhes | [09:43] Diego; [09:44] Bruno |
| Arquivamento das notificações já entregues | Adiado | "Depois de 30 dias ou assim, fora do escopo dessa feature" | [09:08] Diego |
| Mais de um worker em paralelo | Adiado | "Problema do futuro, não agora" | [09:13] Diego |
| Endurecer as permissões de gestão dos webhooks | Adiado | Qualquer perfil autenticado "por enquanto"; "mais pra frente a gente pode endurecer" | [09:37] Sofia |

As alternativas de arquitetura descartadas (disparo síncrono, Redis Streams, trigger de banco) estão no [RFC, seção 4](RFC.md#4-alternativas-consideradas).

## 6. Requisitos funcionais

| ID | Requisito | Origem |
|---|---|---|
| PRD-FR-01 | Cadastrar um webhook pela API, com URL `https`, cliente dono e lista de status; a secret é gerada pela plataforma e devolvida no cadastro | [09:31] Marcos; [09:32] Larissa; [09:23] Sofia |
| PRD-FR-02 | Listar, editar e remover os webhooks de um cliente | [09:33] Bruno |
| PRD-FR-03 | Filtrar por webhook quais mudanças de status geram notificação | [09:33] Marcos; [09:34] Bruno |
| PRD-FR-04 | Notificar o endpoint do cliente quando o status de um pedido muda, com a notificação registrada junto com a mudança | [09:00] Marcos; [09:40] Bruno |
| PRD-FR-05 | Enviar na notificação os dados da mudança e os identificadores do evento e do webhook | [09:43] Diego; [09:44] Diego; [09:44] Sofia |
| PRD-FR-06 | Assinar cada notificação com HMAC-SHA256 e uma secret própria do webhook | [09:20] Sofia; [09:22] Sofia |
| PRD-FR-07 | Permitir pedir nova secret pela API, com a antiga válida por 24 horas | [09:21] Sofia |
| PRD-FR-08 | Reenviar automaticamente a notificação que falhou, em intervalos crescentes | [09:15] Diego; [09:17] Larissa |
| PRD-FR-09 | Guardar as notificações que esgotaram as retentativas e permitir ao ADMIN reprocessá-las, com registro de quem o fez | [09:18] Diego; [09:36] Sofia; [09:36] Larissa |
| PRD-FR-10 | Mostrar o histórico de entregas de cada webhook | [09:34] Marcos |

### PRD-FR-01. Cadastro de webhook

**Capacidades**
- Campos informados: URL de destino e lista de status que o webhook quer receber ([09:31] Marcos). O cliente dono vem no corpo ou no caminho da chamada, não do token ([09:32] Larissa); qual dos dois está em Q-F20.
- A URL precisa ser `https` ([09:23] Sofia).
- A secret não é informada pelo cliente: a plataforma a gera e a devolve no cadastro ([09:31] Marcos). Uma secret por webhook ([09:21] Sofia).
- O cadastro guarda URL, secret, cliente e estado ativo ([09:21] Bruno; [09:21] Sofia).

**Comportamento**
1. O usuário autenticado envia URL, cliente e lista de status.
2. A plataforma cria o cadastro e devolve a secret gerada.
3. Daí em diante, as mudanças de status dos pedidos desse cliente que estejam na lista geram notificação (PRD-FR-04).

Contrato em [FDD, seção 6.1](FDD.md#61-cadastrar-webhook-post-apiv1webhooks).

**Falhas**
- URL que não é `https`: o cadastro é recusado com erro de validação ([09:23] Sofia). Código e status em [FDD, seção 7.3](FDD.md#73-códigos-citados-na-reunião-sem-contrato-definido) (Q-F22).
- Chamada sem autenticação: recusada ([09:32] Larissa, "endpoint autenticado normal").
- Qualquer usuário autenticado pode cadastrar webhook para qualquer cliente: o código não liga usuário a cliente (PRD-RISK-06; Q-F06).

### PRD-FR-02. Gestão dos webhooks cadastrados

**Capacidades**
- Listar os webhooks de um cliente, editar e remover um webhook ([09:33] Bruno).
- O cadastro tem estado ativo ([09:21] Bruno).

**Comportamento**
1. O usuário lista os webhooks de um cliente e vê URL, lista de status e estado.
2. Ao editar, os novos valores passam a valer nas mudanças de status seguintes, porque o filtro é aplicado quando a mudança acontece ([09:34] Bruno).
3. Ao remover, o webhook deixa de aparecer na listagem e não recebe as mudanças de status posteriores.

Contratos em [FDD, seções 6.2 a 6.4](FDD.md#6-contratos-públicos). Se a listagem é paginada ou traz "os últimos 100" está em Q-F18. O que acontece com notificações pendentes quando o webhook é desativado ou removido está em Q-F13.

### PRD-FR-03. Filtro de eventos por status

**Capacidades**
- Cada webhook tem a sua lista de status, por exemplo "só quero saber quando vira SHIPPED e DELIVERED" ([09:33] Marcos).
- Os status possíveis são os do pedido: PENDING, PAID, PROCESSING, SHIPPED, DELIVERED e CANCELLED (`prisma/schema.prisma`, enum `OrderStatus`), com as transições de `src/modules/orders/order.status.ts:3-10`.

**Comportamento**
1. Quando o status de um pedido muda, a plataforma verifica os webhooks do cliente do pedido.
2. Só os webhooks cuja lista inclui o novo status recebem notificação; se nenhum quer aquele status, nada é registrado ([09:34] Bruno).

Um webhook sem lista de status recebe tudo ou nada: Q-F14. Se a criação do pedido (status inicial PENDING, `src/modules/orders/order.service.ts:106-113`) também notifica: Q-F07.

### PRD-FR-04. Notificação de mudança de status

**Capacidades**
- Entrega em menos de 10 s no caminho feliz ([09:02] Marcos), com o worker consultando as notificações pendentes a cada 2 s ([09:09] Diego).
- A mudança de status e o registro da notificação acontecem juntos: se um falhar, o outro também não vale ([09:06] Diego; [09:40] Bruno).
- A mudança de status não espera o endpoint do cliente ([09:04] Bruno).
- A entrega roda num processo separado da API: se a API reinicia, as entregas continuam ([09:11] Diego).

**Comportamento**
1. O operador muda o status do pedido, como faz hoje.
2. A plataforma registra a notificação para cada webhook interessado (PRD-FR-03), no mesmo momento da mudança.
3. A resposta ao operador não depende do cliente; a notificação é enviada logo depois, fora da mudança de status.
4. Com um único worker, as notificações de um mesmo pedido chegam na ordem em que foram geradas; não há ordem garantida entre pedidos ([09:12] Diego; [09:13] Larissa).

Fluxos em [FDD, seções 5.1 e 5.2](FDD.md#5-fluxos-detalhados); decisão em [ADR-001](adrs/ADR-001-outbox-no-mysql.md) e [ADR-002](adrs/ADR-002-worker-separado-com-polling.md).

**Falhas**
- Se a notificação não puder ser registrada, a mudança de status é desfeita ([09:40] Bruno, "Se a outbox falhar de inserir, rollback"): o operador recebe erro e o pedido mantém o status anterior. Hoje esse erro chega como erro genérico do servidor (`src/middlewares/error.middleware.ts:56-64`); código específico em Q-F22 ([FDD, seção 7.3](FDD.md#73-códigos-citados-na-reunião-sem-contrato-definido)).
- Com o worker parado, as notificações ficam pendentes e são enviadas quando ele volta ([FDD, critério 20](FDD.md#122-critérios)); notificações presas no meio do envio após uma queda: Q-F05.

### PRD-FR-05. Conteúdo da notificação

**Capacidades**
- Conteúdo em JSON com: identificador do evento, tipo do evento (por exemplo `order.status_changed`), momento da mudança, identificador e número do pedido, status anterior e novo, cliente e campos básicos do pedido como o valor total ([09:43] Diego). Quais outros campos básicos entram: Q-F29.
- Sem os itens do pedido; o cliente consulta `GET /orders/:id` se precisar ([09:43] Diego; rota em `src/modules/orders/order.routes.ts:17`).
- Cada envio informa o identificador do evento, o momento do envio, para o cliente detectar reenvio malicioso se quiser, e o identificador do webhook, para o cliente com vários cadastros saber qual recebeu ([09:44] Diego; [09:44] Sofia).
- O identificador do evento é único por evento e é o que o cliente usa para reconhecer repetições ([09:25] Diego).
- O conteúdo reflete o pedido no momento da mudança, mesmo que o pedido mude depois ([09:52] Larissa).
- Limite de 64 KB por notificação (PRD-NFR-10).

**Comportamento**
1. O cliente recebe a notificação, identifica o webhook e o evento, e processa a mudança.
2. Se o mesmo identificador de evento chegar de novo, o cliente descarta a repetição (PRD-NFR-06).

Contrato em [FDD, seção 6.8](FDD.md#68-contrato-de-saída-oms-para-o-cliente).

### PRD-FR-06. Assinatura das notificações

**Capacidades**
- Assinatura HMAC-SHA256, ou seja, um código calculado sobre o corpo da notificação com uma chave compartilhada (a secret), enviada num cabeçalho da chamada ([09:20] Sofia; [09:22] Sofia).
- Secret única por webhook, não global ([09:21] Sofia).

**Comportamento**
1. A plataforma assina o corpo de cada notificação com a secret do webhook de destino.
2. O cliente recalcula a assinatura com a sua secret e a compara com a recebida ([09:20] Sofia, "Cliente verifica do lado dele").

O que entra no cálculo e a codificação da assinatura: Q-F10. Decisão em [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md).

**Falhas**
- A verificação acontece no cliente; o OMS não sabe se o cliente verificou ([09:20] Sofia).
- Como a secret é guardada e gerada é pendência da revisão de segurança (Q-F11).

### PRD-FR-07. Rotação da secret

**Capacidades**
- O cliente pede uma nova secret pela API ([09:21] Sofia).
- A secret antiga continua válida por 24 horas em paralelo; depois disso, deixa de valer ([09:21] Sofia).

**Comportamento**
1. O usuário pede nova secret e a recebe na resposta.
2. Durante 24 horas o cliente migra os sistemas dele para a nova secret.
3. Após 24 horas, só a nova vale.

Contrato em [FDD, seção 6.5](FDD.md#65-rotacionar-secret-caminho-em-q-f21).

**Falhas**
- Qual secret assina os envios durante as 24 horas, e o que acontece numa segunda rotação dentro dessa janela: Q-F09. Sem essa resposta, o cliente não sabe com qual secret verificar durante a migração.

### PRD-FR-08. Retentativas automáticas

**Capacidades**
- Envio inicial e 5 retentativas, após 1 min, 5 min, 30 min, 2 h e 12 h de cada falha ([09:17] Larissa; [09:17] Diego).
- Chamada sem resposta em 10 s conta como falha ([09:42] Diego).

**Comportamento**
1. A notificação falha (cliente fora do ar ou sem resposta em 10 s).
2. A plataforma reenvia nos intervalos acima, com o mesmo identificador de evento.
3. Se o endpoint volta a responder dentro da janela, recebe a notificação sem ação de ninguém.
4. Se todas as retentativas falharem, a notificação segue para PRD-FR-09.

Quais respostas do cliente contam como falha, além do timeout: Q-F02. Se as notificações seguintes do mesmo pedido esperam a que está em retentativa: Q-F03. Fluxo em [FDD, seção 5.3](FDD.md#53-retry-com-backoff); decisão em [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md).

### PRD-FR-09. Falhas definitivas e reprocessamento manual

**Capacidades**
- Esgotadas as retentativas, a notificação vai para uma fila de falhas definitivas (DLQ, dead letter queue) com o conteúdo, o motivo da falha e o momento ([09:15] Diego; [09:18] Diego).
- O reprocessamento é manual, por um endpoint administrativo que recoloca a notificação para envio ([09:18] Diego).
- Só o perfil ADMIN pode reprocessar ([09:36] Sofia; [09:36] Larissa).
- Cada reprocessamento registra em log quem o fez ([09:36] Sofia).

**Comportamento**
1. O administrador identifica a notificação na DLQ.
2. Pede o reprocessamento; a notificação volta para envio como pendente ([09:18] Diego).
3. O log registra o usuário que fez o reprocessamento.

Contrato em [FDD, seção 6.7](FDD.md#67-replay-de-dlq-post-apiv1adminwebhooksdead-letteridreplay). Se o contador de retentativas recomeça e qual secret assina o reenvio: Q-F12.

**Falhas**
- Usuário que não é ADMIN: o reprocessamento é recusado por falta de permissão ([FDD, critério 11](FDD.md#122-critérios)).
- Notificação que não está na DLQ: recusada; código e status em Q-F22.
- O perfil ADMIN pode ser obtido pelo cadastro público de usuários (`src/modules/auth/auth.routes.ts:10`; `src/modules/auth/auth.schemas.ts:7`), o que anula a restrição (PRD-RISK-05; Q-F25).
- O cliente não é avisado de que a notificação foi para a DLQ: o email ficou fora do escopo ([09:37] Larissa).

### PRD-FR-10. Histórico de entregas

**Capacidades**
- Por webhook, os últimos envios ("últimos 100") com sucesso ou falha, conteúdo enviado, resposta recebida e tempo de resposta ([09:34] Marcos).

**Comportamento**
1. O usuário consulta o histórico de um webhook.
2. Vê cada envio e o resultado, e usa isso para diagnosticar a integração do cliente.

Contrato em [FDD, seção 6.6](FDD.md#66-histórico-de-entregas-get-apiv1webhooksiddeliveries). Janela ("últimos 100" ou paginação): Q-F18. Onde o histórico é guardado: Q-F08.

### Dependências entre funcionalidades

| ID | Funcionalidade | Depende de | Base |
|---|---|---|---|
| PRD-FR-01 | Cadastro de webhook | — | — |
| PRD-FR-02 | Gestão dos webhooks cadastrados | PRD-FR-01 | Só se lista, edita ou remove o que foi cadastrado ([09:33] Bruno) |
| PRD-FR-03 | Filtro de eventos por status | PRD-FR-01 | A lista de status é informada no cadastro ([09:31] Marcos) |
| PRD-FR-04 | Notificação de mudança de status | PRD-FR-03 | Sem webhook que queira o status, nada é registrado ([09:34] Bruno) |
| PRD-FR-05 | Conteúdo da notificação | PRD-FR-04 | O conteúdo é o da notificação gerada pela mudança ([09:43] Diego) |
| PRD-FR-06 | Assinatura das notificações | PRD-FR-01, PRD-FR-04 | Assina o corpo da notificação com a secret gerada no cadastro ([09:22] Sofia; [09:31] Marcos) |
| PRD-FR-07 | Rotação da secret | PRD-FR-06 | A rotação troca a secret usada na assinatura ([09:21] Sofia) |
| PRD-FR-08 | Retentativas automáticas | PRD-FR-04 | Reenvia a notificação que falhou ([09:15] Diego) |
| PRD-FR-09 | Falhas definitivas e reprocessamento manual | PRD-FR-08 | A DLQ recebe o que esgotou as retentativas ([09:15] Diego) |
| PRD-FR-10 | Histórico de entregas | PRD-FR-04 | Mostra os envios feitos ([09:34] Marcos) |

```mermaid
graph TD
    FR01["PRD-FR-01 Cadastro"]
    FR02["PRD-FR-02 Gestão"]
    FR03["PRD-FR-03 Filtro por status"]
    FR04["PRD-FR-04 Notificação"]
    FR05["PRD-FR-05 Conteúdo"]
    FR06["PRD-FR-06 Assinatura"]
    FR07["PRD-FR-07 Rotação da secret"]
    FR08["PRD-FR-08 Retentativas"]
    FR09["PRD-FR-09 DLQ e reprocessamento"]
    FR10["PRD-FR-10 Histórico"]
    FR01 --> FR02
    FR01 --> FR03
    FR03 --> FR04
    FR04 --> FR05
    FR01 --> FR06
    FR04 --> FR06
    FR06 --> FR07
    FR04 --> FR08
    FR08 --> FR09
    FR04 --> FR10
```

## 7. Requisitos não funcionais

| ID | Requisito | Origem |
|---|---|---|
| PRD-NFR-01 | Latência: notificação "em tempo real" significa abaixo de 10 s; o worker consulta as pendentes a cada 2 s. Se os 2 s são o mínimo ou o máximo de espera: Q-F27 | [09:02] Marcos; [09:09] Diego; [09:10] Larissa |
| PRD-NFR-02 | A mudança de status não faz chamada ao cliente nem espera por ela; um cliente lento não trava outros pedidos | [09:04] Bruno; [09:06] Diego |
| PRD-NFR-03 | Atomicidade: não existe mudança de status sem notificação registrada, nem notificação de mudança desfeita | [09:06] Diego; [09:40] Bruno |
| PRD-NFR-04 | Timeout de 10 s por chamada ao endpoint do cliente; sem resposta, conta como falha | [09:42] Diego |
| PRD-NFR-05 | Janela de retentativas: envio inicial e 5 retentativas, "quase 15 horas" entre a primeira falha e a última tentativa; nenhuma notificação fica em retentativa para sempre | [09:15] Diego; [09:17] Diego; [09:17] Larissa |
| PRD-NFR-06 | Entrega at-least-once (pelo menos uma vez): a mesma notificação pode chegar mais de uma vez, e o cliente deduplica pelo identificador do evento | [09:24] Diego; [09:25] Diego; [09:26] Larissa |
| PRD-NFR-07 | Ordem garantida só por pedido e só com um worker; sem ordem global, limitação documentada | [09:12] Diego; [09:13] Larissa |
| PRD-NFR-08 | TLS obrigatório: só URLs `https` | [09:23] Sofia |
| PRD-NFR-09 | Secret única por webhook, rotacionável, com 24 h de convivência entre a antiga e a nova | [09:21] Sofia; [09:22] Sofia |
| PRD-NFR-10 | Limite de 64 KB por notificação; acima disso, erro e não envio, sem truncar. Onde o limite é checado e se isso afeta a mudança de status: Q-F19 | [09:23] Sofia; [09:24] Diego; [09:24] Larissa |
| PRD-NFR-11 | Controle de acesso: gestão dos webhooks por qualquer perfil autenticado, "por enquanto"; reprocessamento da DLQ só por ADMIN, com registro de quem fez | [09:37] Sofia; [09:36] Sofia; [09:36] Larissa |
| PRD-NFR-12 | Sem infraestrutura nova: mesmo MySQL, mesma stack, mesmo logger | [09:07] Diego; [09:29] Bruno; [09:30] Larissa |
| PRD-NFR-13 | O envio roda em processo separado da API: reiniciar a API não interrompe as entregas | [09:11] Diego |
| PRD-NFR-14 | Revisão de segurança de pelo menos dois dias úteis antes do deploy, cobrindo HMAC e geração de secret | [09:46] Sofia; [09:49] Sofia |

## 8. Decisões e trade-offs principais

| Decisão | O que o cliente ganha | O que o cliente paga | ADR |
|---|---|---|---|
| Registrar a notificação no próprio MySQL, junto com a mudança de status | Nenhuma mudança de status fica sem notificação, e a mudança não depende do cliente | Se o registro falhar, a mudança de status do operador falha junto | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| Entregar por um worker em processo separado, que consulta as pendentes a cada 2 s | Entregas continuam se a API reinicia; ordem preservada por pedido | Até 2 s de espera somados à entrega; sem ordem entre pedidos | [ADR-002](adrs/ADR-002-worker-separado-com-polling.md) |
| Retentar com intervalos crescentes e guardar as falhas definitivas para reprocessamento manual | Indisponibilidades de horas não fazem perder a notificação | A notificação pode chegar horas depois; o reprocessamento depende de um ADMIN; o cliente não é avisado | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) |
| Assinar com HMAC-SHA256 e uma secret por webhook, com rotação de 24 h | Verifica origem e integridade com biblioteca padrão; um vazamento afeta só um webhook | O cliente implementa a verificação e migra a secret em até 24 h | [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) |
| Entregar pelo menos uma vez, com identificador do evento para deduplicação | Modelo de mercado conhecido, com reenvio seguro | O cliente precisa deduplicar | [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| Construir o módulo com os padrões já existentes no OMS | Erros no mesmo formato que a API já usa; nenhuma dependência nova | Herda a falta de métricas e a ausência de vínculo entre usuário e cliente | [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes.md) |

## 9. Dependências

**Revisões e gates**
- Revisão de segurança da Sofia, com pelo menos dois dias úteis, antes do deploy; ela pediu para ser agendada ([09:46] Sofia; [09:49] Sofia).
- Sessão de revisão do documento de design com Bruno e Diego antes de começar a codar ([09:50] Larissa).

**Prazo e estimativa (restrições)**
- A Atlas quer a feature para o fim de novembro ([09:45] Marcos) e sinalizou migração se não houver entrega até o fim do trimestre ([09:00] Marcos). Data exata e ano: PRD-Q-01.
- Estimativa de três sprints, com a revisão de segurança incluída no fim ([09:46] Larissa; [09:47] Larissa). A duração da sprint não foi dita.
- O PM confirma o prazo com a Atlas e atualiza os clientes ([09:47] Marcos; [09:49] Marcos).

**Documentação**
- O PM documenta no portal de desenvolvedor, com destaque, que o cliente precisa deduplicar, e como integrar via API ([09:26] Marcos; [09:40] Marcos).

**O que o cliente precisa implementar**
- Um endpoint `https` que responda em até 10 s ([09:23] Sofia; [09:42] Diego).
- A verificação da assinatura HMAC-SHA256 com a sua secret ([09:20] Sofia).
- A deduplicação pelo identificador do evento ([09:25] Diego).
- A migração para a nova secret em até 24 horas após cada rotação ([09:21] Sofia).
- Opcionalmente, a detecção de reenvio malicioso pelo momento do envio ([09:44] Diego).

**Dependências internas**
- O processo de envio roda separado da API e precisa ser operado como um processo a mais ([09:11] Diego; [09:11] Larissa). Detalhes em [FDD, seção 11](FDD.md#11-dependências-e-compatibilidade).

## 10. Riscos e mitigação

Probabilidade e impacto são avaliação deste documento, com a base indicada na coluna Origem.

| ID | Risco | Probabilidade | Impacto | Mitigação | Origem |
|---|---|---|---|---|---|
| PRD-RISK-01 | A Atlas migrar para o concorrente se o prazo não for cumprido | Média | Alta | PM confirma o prazo com a Atlas e atualiza os clientes ([09:47] Marcos; [09:49] Marcos); estimativa de três sprints já inclui a revisão de segurança ([09:47] Larissa) | [09:00] Marcos; [09:45] Marcos; [09:47] Larissa. Avaliação: há ameaça explícita e as duas datas e a duração da sprint não foram conciliadas |
| PRD-RISK-02 | Cliente não deduplicar e processar a mesma mudança duas vezes | Média | Média | Documentação destacada no portal ([09:26] Marcos); identificador do evento igual em todos os reenvios ([09:25] Diego) | [09:25] Sofia. Avaliação: a responsabilidade fica com o cliente, e reenvios fazem parte do desenho |
| PRD-RISK-03 | Cliente ficar indisponível além da janela de retentativas e não saber que perdeu notificações | Baixa | Média | DLQ com reprocessamento manual ([09:18] Diego); histórico de entregas ([09:34] Marcos) | [09:16] Diego; [09:17] Marcos; [09:37] Larissa. Avaliação: a janela de quase 15 h cobre o caso conhecido de 2 h, e o aviso por email foi adiado |
| PRD-RISK-04 | Vazamento da secret pelo cliente | Média | Média | Secret por webhook e rotação com 24 h de convivência ([09:21] Sofia) | [09:22] Diego. Avaliação: já aconteceu com um cliente; o dano fica restrito a um webhook |
| PRD-RISK-05 | Qualquer pessoa obter o perfil ADMIN pelo cadastro público de usuários e, com ele, reprocessar a DLQ | Média | Alta | A definir (Q-F25); revisão de segurança antes do deploy ([09:46] Sofia) | CODIGO: `src/modules/auth/auth.routes.ts:10`; `src/modules/auth/auth.schemas.ts:7`. Avaliação: a rota é pública e aceita o perfil no corpo |
| PRD-RISK-06 | Um usuário autenticado gerir webhooks de um cliente que não é o dele | Média | Alta | A definir (Q-F06); endurecer as permissões "mais pra frente" ([09:37] Sofia) | CODIGO: `src/middlewares/auth.middleware.ts:19-25`; `prisma/schema.prisma`. Avaliação: o token não traz o cliente e o esquema não liga usuário a cliente |
| PRD-RISK-07 | Muitos pedidos de um cliente mudando ao mesmo tempo gerarem rajada de chamadas para ele | Baixa | Média | Observar e decidir depois (Q-F26) | [09:38] Diego; [09:39] Larissa. Avaliação: cenário levantado como hipótese, sem caso relatado |
| PRD-RISK-08 | Falha ao registrar a notificação impedir a mudança de status do pedido, com erro genérico ao operador | Baixa | Média | Mudança desfeita por inteiro, sem estado inconsistente ([09:40] Bruno); código de erro específico em Q-F22 | CODIGO: `src/middlewares/error.middleware.ts:56-64`; [09:40] Bruno. Avaliação: o registro é uma escrita a mais no mesmo banco |

## 11. Critérios de aceitação

Critérios observáveis pelo cliente ou pelo operador. Os critérios técnicos estão no [FDD, seção 12.2](FDD.md#122-critérios) e são citados por número.

### PRD-FR-01. Cadastro de webhook
- **PRD-AC-01** Dado um usuário autenticado, quando ele cadastra um webhook com URL `https`, cliente e lista de status, então o cadastro é criado e a resposta traz a secret gerada pela plataforma ([09:31] Marcos).
- **PRD-AC-02** Dado um cadastro com URL `http`, então ele é recusado com erro de validação e nenhum webhook é criado ([09:23] Sofia; FDD, critério 14).
- **PRD-AC-03** Dada uma chamada de cadastro sem autenticação, então ela é recusada (FDD, critério 19).

### PRD-FR-02. Gestão dos webhooks cadastrados
- **PRD-AC-04** Dado um cliente com webhooks cadastrados, quando o usuário lista os webhooks desse cliente, então vê cada um com URL, lista de status e estado ([09:33] Bruno).
- **PRD-AC-05** Quando o usuário edita a lista de status de um webhook, então a mudança de status seguinte segue a lista nova ([09:34] Bruno).
- **PRD-AC-06** Quando o usuário remove um webhook, então ele some da listagem e as mudanças de status seguintes não geram envio para ele ([09:33] Bruno).

### PRD-FR-03. Filtro de eventos por status
- **PRD-AC-07** Dado um webhook que escolheu só SHIPPED e DELIVERED, quando o pedido passa para PAID, então esse webhook não recebe notificação ([09:33] Marcos; FDD, critério 3).
- **PRD-AC-08** Dados dois webhooks do mesmo cliente com listas diferentes, quando o pedido passa para um status que só um deles escolheu, então só esse recebe a notificação (FDD, critério 4).

### PRD-FR-04. Notificação de mudança de status
- **PRD-AC-09** Dado um webhook interessado e o endpoint do cliente disponível, quando o status do pedido muda, então o endpoint recebe a notificação em menos de 10 s (FDD, critério 7).
- **PRD-AC-10** Dado um endpoint do cliente lento, quando o operador muda o status, então a resposta ao operador não espera o endpoint (FDD, critério 5).
- **PRD-AC-11** Dada uma falha ao registrar a notificação, quando o operador muda o status, então ele recebe erro e o pedido mantém o status anterior ([09:40] Bruno; FDD, critério 2).
- **PRD-AC-12** Dada uma mudança de status feita com o worker parado, quando o worker volta, então a notificação é enviada (FDD, critério 20).

### PRD-FR-05. Conteúdo da notificação
- **PRD-AC-13** A notificação recebida traz identificador do evento, tipo, momento, identificador e número do pedido, status anterior e novo, cliente e valor total, e não traz os itens do pedido ([09:43] Diego; FDD, critério 23).
- **PRD-AC-14** Todo envio traz o identificador do evento, o momento do envio e o identificador do webhook de destino, e o identificador do evento é o mesmo em todos os reenvios da mesma notificação ([09:44] Diego; [09:44] Sofia; FDD, critérios 15 e 22).
- **PRD-AC-15** Dado um pedido alterado depois da mudança de status, então a notificação ainda mostra os dados do momento da mudança ([09:52] Larissa; FDD, critério 6).

### PRD-FR-06. Assinatura das notificações
- **PRD-AC-16** Quando o cliente recalcula o HMAC-SHA256 do corpo recebido com a secret do seu webhook, então o resultado confere com a assinatura enviada ([09:22] Sofia; FDD, critério 16).
- **PRD-AC-17** Dados dois webhooks, então cada um tem secret própria, e a assinatura de um não confere com a secret do outro ([09:21] Sofia).

### PRD-FR-07. Rotação da secret
- **PRD-AC-18** Quando o usuário pede nova secret, então recebe a nova; durante 24 horas a antiga continua válida e, depois disso, só a nova vale ([09:21] Sofia; FDD, critério 17).

### PRD-FR-08. Retentativas automáticas
- **PRD-AC-19** Dado o endpoint do cliente fora do ar, então, após a falha do envio inicial, a notificação é reenviada após 1 min, 5 min, 30 min, 2 h e 12 h ([09:17] Larissa; FDD, critério 9).
- **PRD-AC-20** Dado um endpoint que volta a responder dentro da janela de retentativas, então ele recebe a notificação sem ação de ninguém ([09:16] Diego).
- **PRD-AC-21** Dado um endpoint que não responde em 10 s, então a tentativa conta como falha e a notificação entra nas retentativas ([09:42] Diego; FDD, critério 8).

### PRD-FR-09. Falhas definitivas e reprocessamento manual
- **PRD-AC-22** Dada uma notificação cuja 5ª retentativa falhou, então ela fica na DLQ com conteúdo, motivo da falha e momento ([09:18] Diego; FDD, critério 10).
- **PRD-AC-23** Quando um ADMIN reprocessa uma notificação da DLQ, então ela volta para envio, e o log registra quem fez ([09:36] Sofia; FDD, critérios 11 e 12).
- **PRD-AC-24** Quando um usuário sem perfil ADMIN tenta reprocessar, então o pedido é recusado por falta de permissão ([09:36] Sofia; FDD, critério 11).

### PRD-FR-10. Histórico de entregas
- **PRD-AC-25** Quando o usuário consulta o histórico de um webhook, então vê, para cada envio, sucesso ou falha, conteúdo, resposta e tempo de resposta ([09:34] Marcos; FDD, critério 24).

### Integração entre funcionalidades
- **PRD-AC-26** (FR-02 → FR-01) A listagem de um cliente mostra exatamente os webhooks cadastrados para ele, e editar ou remover um webhook inexistente é recusado.
- **PRD-AC-27** (FR-03 → FR-01) A lista de status informada no cadastro é a que decide quais mudanças geram envio para o webhook.
- **PRD-AC-28** (FR-04 → FR-03) Uma mudança de status que nenhum webhook do cliente escolheu não gera envio ([09:34] Bruno; FDD, critério 3).
- **PRD-AC-29** (FR-05 → FR-04) O status anterior e o novo na notificação são os da mudança que a gerou.
- **PRD-AC-30** (FR-06 → FR-01) A assinatura de cada envio confere com a secret devolvida no cadastro do webhook de destino.
- **PRD-AC-31** (FR-06 → FR-04) Toda notificação enviada, inclusive os reenvios, traz assinatura.
- **PRD-AC-32** (FR-07 → FR-06) Passadas 24 horas da rotação, a assinatura confere com a secret nova e não com a antiga (FDD, critério 17; assinatura durante as 24 horas em Q-F09).
- **PRD-AC-33** (FR-08 → FR-04) A notificação reenviada é a mesma que falhou, com o mesmo identificador de evento (FDD, critério 15).
- **PRD-AC-34** (FR-09 → FR-08) Só vai para a DLQ a notificação que esgotou as retentativas; a que foi entregue numa retentativa não aparece na DLQ.
- **PRD-AC-35** (FR-10 → FR-04) Cada envio feito para o webhook, inclusive os reenvios, aparece no histórico dele.

## 12. Estratégia de testes e validação

| O que se valida | Como e em que nível | Referência |
|---|---|---|
| Cadastro, gestão, filtro, histórico e reprocessamento com e sem ADMIN | Testes de integração da API contra o banco | [FDD, seção 12.1](FDD.md#121-plano-de-testes) |
| Envio, retentativas, DLQ, assinatura e conteúdo | Testes de integração do worker contra um endpoint de teste, com relógio controlado para os intervalos | [FDD, seção 12.1](FDD.md#121-plano-de-testes) |
| Fluxo completo, da mudança de status ao recebimento | Testes ponta a ponta, citados pela Tech Lead junto da integração com pedidos ([09:46] Larissa) | [FDD, seção 12.1](FDD.md#121-plano-de-testes) |
| HMAC, geração de secret e rotação | Revisão de segurança da Sofia antes do deploy, com pelo menos dois dias úteis ([09:46] Sofia) | [FDD, critério 21](FDD.md#122-critérios) |
| Desenho antes de codar | Sessão de revisão com Bruno e Diego ([09:50] Larissa) | — |
| Entendimento do cliente sobre deduplicação e integração | Documentação no portal de desenvolvedor ([09:26] Marcos; [09:40] Marcos) | — |

Cada critério PRD-AC da seção 11 tem o seu correspondente técnico no FDD quando citado. A reunião não previu piloto nem validação com clientes antes do lançamento; o PM confirma o prazo com a Atlas ([09:47] Marcos).

## Questões em aberto

Questões de produto. As questões técnicas já registradas no [FDD, seção 14](FDD.md#14-questões-em-aberto) e no [RFC, seção 5](RFC.md#5-questões-em-aberto) são citadas pelo ID e não se repetem aqui.

| ID | Questão | Origem |
|---|---|---|
| PRD-Q-01 | Qual é a data-limite: fim do trimestre ou fim de novembro, e de que ano? Quanto dura a sprint, para comparar com a estimativa de três sprints? | [09:00] Marcos; [09:45] Marcos; [09:47] Larissa |
| PRD-Q-02 | Qual medição de impacto decide se o aviso por email entra na próxima fase? A reunião condicionou o email a "medir o impacto", sem dizer o quê nem como | [09:37] Larissa |

Questões do FDD com efeito direto para o cliente: quem pode gerir webhooks de qual cliente (Q-F06); se a criação do pedido notifica (Q-F07); qual secret assina durante a rotação (Q-F09); o destino das notificações pendentes de um webhook desativado ou removido (Q-F13); webhook sem lista de status (Q-F14); janela do histórico (Q-F18); onde se checa o limite de 64 KB (Q-F19); quem recebe o perfil ADMIN (Q-F25); limite de envio por cliente (Q-F26); os 2 s do polling como mínimo ou máximo (Q-F27); email de aviso (Q-F32).

## Referências

- Transcrição: `TRANSCRICAO.md` (reunião de 09:00 a 09:53).
- [RFC](RFC.md), [FDD](FDD.md).
- ADRs: [ADR-001](adrs/ADR-001-outbox-no-mysql.md), [ADR-002](adrs/ADR-002-worker-separado-com-polling.md), [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md), [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md), [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes.md).
- Código: `prisma/schema.prisma`, `src/modules/orders/order.status.ts`, `src/modules/orders/order.routes.ts`, `src/modules/orders/order.service.ts`, `src/middlewares/auth.middleware.ts`, `src/middlewares/error.middleware.ts`, `src/modules/auth/auth.routes.ts`, `src/modules/auth/auth.schemas.ts`.

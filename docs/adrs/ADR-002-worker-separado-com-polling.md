# ADR-002: Worker em processo separado da API, com polling de 2 segundos

## Status

Aceito. O polling foi decidido em `[09:10] Larissa` ("Vamos registrar isso como uma decisão. Worker em polling, 2s"), o processo separado em `[09:11] Diego` e `[09:11] Larissa` ("Anotado" em `[09:12] Larissa`); os dois foram confirmados no resumo de `[09:48] Larissa` e nas respostas de `[09:49] Diego` e `[09:49] Bruno`.

## Contexto

Com a outbox ([ADR-001](ADR-001-outbox-no-mysql.md)), algo precisa ler a tabela e fazer as chamadas HTTP. O limite de produto é "abaixo de 10 segundos" (`[09:02] Marcos`). O banco é MySQL (`prisma/schema.prisma`), e o MySQL não tem um listener nativo como o NOTIFY/LISTEN do Postgres (`[09:09] Diego`).

Hoje o projeto tem um único processo: `src/server.ts` cria o app, chama `app.listen` e trata `SIGINT`/`SIGTERM` desconectando o Prisma (`src/server.ts:6-27`). Os scripts de `package.json` não têm entrada para worker (`package.json`, seção `scripts`). `src/config/database.ts:4-10` exporta `createPrismaClient()` e o singleton `prisma`.

## Decisão

**Polling.** O worker roda em loop: "A cada 2 segundos, busca os eventos pendentes mais antigos, processa, marca" (`[09:09] Diego`). Lê só os pendentes, "em batch pequeno", e marca como entregue (`[09:08] Diego`). Larissa registrou a latência nos termos dela: "A latência mínima vai ser 2 segundos no pior caso. Aceitamos" (`[09:10] Larissa`); para Diego, o polling de 2 s "atende o requisito de 'abaixo de 10 segundos' tranquilo" (`[09:09] Diego`).

**Processo separado.** O worker não roda na mesma instância da API, "senão se a API reinicia, perde o worker" (`[09:11] Diego`). Ele ganha uma entry-point nova, `src/worker.ts`, nos moldes de `src/server.ts`, e um script `npm run worker` (`[09:11] Larissa`), ambos a criar. Usa "mesmo banco, mesma stack. Só não pode ser o mesmo processo" (`[09:11] Diego`).

**Prisma.** O worker abre o seu próprio `PrismaClient`: "PrismaClient é por processo. Mesmo banco, mesma DATABASE_URL, mas instância nova porque é outro processo Node" (`[09:30] Bruno`). Isso corrige a fala anterior de Bruno sobre "usar o mesmo Prisma client" (`[09:11] Bruno`).

**Onde fica a lógica.** `src/worker.ts` é só a entry-point; a lógica de processamento fica num arquivo do módulo de webhooks, "tipo src/modules/webhooks/webhook.worker.ts ou webhook.processor.ts" (`[09:28] Bruno`). O nome do arquivo não foi fechado.

**Um único worker.** Com um só worker, o processamento segue a ordem de `created_at` da outbox, e o cliente recebe em ordem; a ordenação vale só por `order_id` e só enquanto houver um worker (`[09:12] Diego`). Isso fica documentado como limitação conhecida, sem garantia de ordenação global (`[09:13] Larissa`). Os clientes "nunca pediram garantia de ordering global" (`[09:14] Marcos`).

Pontos em aberto, que a reunião não fechou:

- Como o worker reserva uma linha (estado "processando", `[09:08] Diego`) e como recupera linhas presas nesse estado se o processo cair: não discutido.
- Tamanho do batch ("batch pequeno", `[09:08] Diego`), se o intervalo vira variável de ambiente (`src/config/env.ts` não tem nenhuma variável de worker) e o comportamento no desligamento do worker.
- Se um evento em espera de retry segura os eventos seguintes do mesmo pedido: a ordenação foi descrita por `order_id` (`[09:12] Diego`), mas a limitação registrada não cita retry (`[09:13] Larissa`). Ver [ADR-003](ADR-003-retry-com-backoff-e-dlq.md).
- Desempate na ordem por `created_at`: as colunas de data do projeto têm precisão de milissegundos e os ids são UUID aleatórios (`prisma/schema.prisma`), então o padrão atual não ordena linhas criadas no mesmo milissegundo.

## Alternativas Consideradas

### Trigger de banco para avisar o worker

Proposta por `[09:09] Bruno` para ser "mais reativo". Descartada: a trigger do MySQL "só executa SQL" e não notifica processo externo; para avisar o worker seria preciso "improvisar algo tipo escrever em arquivo ou bater num endpoint, fica esquisito" (`[09:09] Diego`).

### Worker dentro do processo da API

Descartada: se a API reinicia, o worker é perdido (`[09:11] Diego`).

### Vários workers em paralelo

Adiada, não descartada. Com vários workers a garantia de ordem se perde; escalar exigiria particionar por `order_id` ou usar lock pessimista, "problema do futuro, não agora" (`[09:12] Diego`; `[09:13] Diego`).

## Consequências

**Positivas**
- O worker sobrevive a reinícios da API e vice-versa (`[09:11] Diego`).
- Mesma stack, mesmo banco, sem componente novo de infraestrutura (`[09:11] Diego`).
- Com um worker só, cada pedido tem seus eventos entregues em ordem (`[09:12] Diego`).

**Negativas**
- Mais um processo para subir e operar, com entry-point, script e instância de Prisma próprios (`[09:11] Larissa`; `[09:30] Bruno`).
- O intervalo de polling soma até 2 s ao tempo de entrega (`[09:10] Larissa`).
- A vazão fica limitada a um worker; escalar quebra a ordenação por pedido até haver particionamento ou lock (`[09:13] Diego`).

**Neutras**
- `src/worker.ts`, o script `worker` em `package.json` e o arquivo de processamento em `src/modules/webhooks/` são a criar; `src/server.ts` serve de modelo e não muda.

**Trade-off:** ganha-se simplicidade e isolamento do processo da API sem infraestrutura nova, ao custo de até 2 s de atraso por polling e de uma vazão presa a um único worker para manter a ordem por pedido.

## Referências

- `[09:02] Marcos`, `[09:08] Diego`, `[09:09] Diego`, `[09:09] Bruno`, `[09:10] Larissa`, `[09:11] Diego`, `[09:11] Larissa`, `[09:11] Bruno`, `[09:12] Diego`, `[09:13] Diego`, `[09:13] Larissa`, `[09:14] Marcos`, `[09:28] Bruno`, `[09:30] Bruno`, `[09:48] Larissa`
- `src/server.ts:6-27`
- `src/config/database.ts:4-10`
- `src/config/env.ts`
- `package.json`

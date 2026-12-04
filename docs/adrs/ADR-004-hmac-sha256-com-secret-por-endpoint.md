# ADR-004: Assinatura HMAC-SHA256 com secret por endpoint e rotação com grace period de 24 horas

## Status

Aceito. Decidido em `[09:22] Sofia` ("Decidido: HMAC-SHA256 sobre o corpo do request, secret por endpoint, suporte a rotação com grace period de 24h"), confirmado no resumo de `[09:48] Larissa` e nas respostas de `[09:49] Diego`, `[09:49] Bruno`, `[09:49] Sofia` e `[09:49] Marcos`.

## Contexto

Os webhooks só saem do OMS para o cliente (`[09:02] Marcos`; `[09:03] Sofia`) e levam dados de pedidos para fora da infraestrutura. O cliente precisa conseguir validar que a requisição veio mesmo do OMS e que o payload não foi adulterado no caminho (`[09:19] Sofia`).

Secrets vazam na prática: um cliente já vazou a sua em log da própria aplicação (`[09:22] Diego`). O projeto não tem hoje nenhum mecanismo de assinatura de saída.

## Decisão

Assinar o corpo do request com HMAC-SHA256, usando uma secret única por endpoint de webhook, rotacionável pela API, com a secret anterior válida por 24 horas (`[09:22] Sofia`; `[09:48] Larissa`).

- **Algoritmo:** HMAC-SHA256, tratado como padrão de mercado, com biblioteca disponível para os clientes (`[09:20] Sofia`).
- **Transporte da assinatura:** header `X-Signature`, verificado pelo cliente (`[09:20] Sofia`; `[09:44] Diego`).
- **Escopo da secret:** cada endpoint tem a sua, e não existe secret global da plataforma (`[09:21] Sofia`).
- **Origem e guarda:** a secret é gerada pelo OMS e devolvida na criação (`[09:31] Marcos`). Fica na configuração do webhook, junto de url, `customer_id` e estado ativo (`[09:21] Bruno`; `[09:21] Sofia`).
- **Rotação:** o cliente pede uma nova secret pela API. A antiga segue válida em paralelo por 24 horas, para ele migrar os sistemas, e depois deixa de valer (`[09:21] Sofia`).
- **Revisão:** HMAC e geração de secret passam por revisão de segurança da Sofia, com pelo menos dois dias úteis reservados antes do deploy (`[09:46] Sofia`).

Complementos que a reunião não tratou como decisão arquitetural: a URL do webhook tem de ser `https`, e `http` é recusado com erro de validação no schema Zod; Sofia disse que isso "nem é decisão arquitetural" (`[09:23] Sofia`). O header `X-Timestamp`, com o momento do envio, existe para o cliente conseguir detectar replay attack se quiser (`[09:44] Diego`).

## Alternativas Consideradas

### Secret global da plataforma (discutida, descartada)

Descartada porque o vazamento de uma secret comprometeria tudo (`[09:21] Sofia`).

### Rotação com troca imediata, sem período de convivência (plausível, não discutida)

A secret antiga deixaria de valer no momento da rotação, o que simplificaria o ciclo de vida. Essa opção não foi levantada na reunião. Ela contraria a razão dada para o grace period, que é dar tempo para o cliente migrar (`[09:21] Sofia`).

## Consequências

**Positivas**
- O cliente consegue verificar origem e integridade de cada envio com biblioteca padrão (`[09:20] Sofia`).
- Uma secret vazada compromete só o endpoint dela, não todos os clientes (`[09:21] Sofia`).
- A rotação responde a vazamentos sem interromper a integração do cliente, graças às 24 horas de convivência que o cliente tem para migrar os sistemas dele antes de a secret antiga expirar (`[09:21] Sofia`).

**Negativas**
- Por 24 horas após cada rotação, duas secrets valem ao mesmo tempo: "a antiga fica válida por 24 horas em paralelo" e só "depois disso, a antiga morre" (`[09:21] Sofia`).
- A verificação fica com o cliente: o OMS assina, e o "cliente verifica do lado dele" (`[09:20] Sofia`).

**Neutras**
- A tabela de configuração, a geração de secret e o endpoint de rotação são a criar, no módulo de webhooks.

**Trade-off explícito:** aceitamos a complexidade de gerenciar uma secret por endpoint, com rotação e convivência de 24 horas, em troca de isolar vazamentos e permitir migração sem interrupção.

## Pontos em aberto

A reunião não fechou estes pontos. Eles ficam em aberto, sem valor assumido aqui:

- **Assinatura durante a rotação.** Nas 24 horas em que as duas secrets valem, o envio é assinado com a nova, com a antiga ou com as duas; e se cabe mais de uma assinatura num único `X-Signature` (`[09:20] Sofia`; `[09:21] Sofia`).
- **Conteúdo assinado e formato.** A decisão diz "sobre o corpo do request" (`[09:22] Sofia`); se o `X-Timestamp` entra no conteúdo assinado e a codificação da assinatura (hex, base64, prefixo) não foram discutidos.
- **Armazenamento e exposição da secret.** Texto puro ou cifrada no banco, se algum `GET` a devolve depois da criação, tamanho e fonte de aleatoriedade: Sofia quer "olhar com calma" a geração de secret (`[09:46] Sofia`). Também fica em aberto se a redação do logger passa a cobrir a secret e a assinatura, que hoje não estão na lista `redactPaths` (`src/shared/logger/index.ts:4-11`).
- **Caminho do endpoint de rotação.** Citado só como "Endpoint pro cliente conseguir pedir nova secret pela API" (`[09:21] Sofia`).

## Referências

- Transcrição: `[09:02] Marcos`, `[09:03] Sofia`, `[09:19] Sofia`, `[09:20] Sofia`, `[09:21] Sofia`, `[09:21] Bruno`, `[09:22] Sofia`, `[09:22] Diego`, `[09:23] Sofia`, `[09:31] Marcos`, `[09:44] Diego`, `[09:46] Sofia`, `[09:48] Larissa`, `[09:49] Diego`, `[09:49] Bruno`, `[09:49] Sofia`, `[09:49] Marcos`.
- `src/shared/logger/index.ts:4-11`: lista `redactPaths` do logger Pino.

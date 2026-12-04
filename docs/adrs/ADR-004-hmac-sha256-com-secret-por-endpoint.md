# ADR-004: Assinatura HMAC-SHA256 com secret por endpoint e rotação com grace period de 24 horas

## Status

Aceito. Decidido em `[09:22] Sofia` ("Decidido: HMAC-SHA256 sobre o corpo do request, secret por endpoint, suporte a rotação com grace period de 24h"), confirmado no resumo de `[09:48] Larissa` e na resposta de `[09:49] Sofia`.

## Contexto

Os webhooks levam dados de pedidos para um endpoint fora da infraestrutura da plataforma. O cliente precisa conseguir validar que a requisição veio da plataforma e que ninguém adulterou o payload no caminho (`[09:19] Sofia`). A reunião lembrou que um cliente já vazou uma secret em log da própria aplicação (`[09:22] Diego`).

O projeto não tem hoje nenhum mecanismo de assinatura de saída. O logger mascara `authorization`, `cookie`, `password`, `passwordHash`, `token` e `accessToken`, e não tem `secret` nem `signature` na lista (`src/shared/logger/index.ts:4-11`).

## Decisão

- **Algoritmo.** HMAC com SHA-256, "o padrão de mercado, todo cliente sério tem biblioteca pra isso" (`[09:20] Sofia`). A plataforma assina o corpo do request com uma secret compartilhada com o cliente e envia a assinatura num header `X-Signature`; o cliente verifica do lado dele (`[09:20] Sofia`; `[09:44] Diego`).
- **Secret por endpoint.** Cada endpoint de webhook do cliente tem uma secret única, não uma secret global da plataforma (`[09:21] Sofia`). A configuração de webhook guarda url, secret, customer_id e estado ativo: Bruno perguntou se seria esse o conteúdo (`[09:21] Bruno`) e Sofia confirmou (`[09:21] Sofia`).
- **Geração.** A secret é gerada pela plataforma e devolvida na criação do webhook (`[09:31] Marcos`).
- **Rotação.** O cliente pede uma nova secret pela API. A antiga continua válida por 24 horas em paralelo, para ele ter tempo de migrar os sistemas, e depois expira (`[09:21] Sofia`).
- **Revisão.** HMAC e geração de secret passam por revisão de segurança da Sofia, com pelo menos dois dias úteis reservados antes do deploy (`[09:46] Sofia`).

Complementos que a reunião não tratou como decisão arquitetural: a URL do webhook tem de ser `https`, e `http` é recusado com erro de validação no schema Zod; Sofia disse que isso "nem é decisão arquitetural" (`[09:23] Sofia`). O header `X-Timestamp`, com o momento do envio, existe para o cliente conseguir detectar replay attack se quiser (`[09:44] Diego`).

Pontos em aberto, que a reunião não fechou:

- **Assinatura durante a rotação.** Nas 24 horas em que as duas secrets valem, o envio é assinado com a nova, com a antiga ou com as duas; e se cabe mais de uma assinatura num único `X-Signature` (`[09:20] Sofia`; `[09:21] Sofia`).
- **Conteúdo assinado e formato.** A decisão diz "sobre o corpo do request" (`[09:22] Sofia`); se o `X-Timestamp` entra no conteúdo assinado e a codificação da assinatura (hex, base64, prefixo) não foram discutidos.
- **Armazenamento e exposição da secret.** Texto puro ou cifrada no banco, se algum `GET` a devolve depois da criação, tamanho e fonte de aleatoriedade: Sofia quer "olhar com calma" a geração de secret (`[09:46] Sofia`).
- **Caminho do endpoint de rotação.** Citado só como "Endpoint pro cliente conseguir pedir nova secret pela API" (`[09:21] Sofia`).

## Alternativas Consideradas

### Secret global da plataforma

Uma única secret para todos os endpoints. Descartada: "Senão se vaza uma, vaza tudo" (`[09:21] Sofia`).

### Rotação com troca imediata, sem período de convivência

Plausível, não discutida. A reunião só tratou da rotação com grace period; a justificativa das 24 horas é dar ao cliente "tempo de migrar os sistemas dele" (`[09:21] Sofia`), o que uma troca imediata não daria.

## Consequências

**Positivas**
- O cliente consegue verificar origem e integridade de cada envio com biblioteca padrão (`[09:20] Sofia`).
- Uma secret vazada compromete só o endpoint dela, não todos os clientes (`[09:21] Sofia`).
- Ao rotacionar, o cliente tem 24 horas para migrar os sistemas dele antes de a secret antiga expirar (`[09:21] Sofia`).

**Negativas**
- A plataforma passa a guardar uma secret por endpoint e a gerir duas secrets válidas durante 24 horas a cada rotação (`[09:21] Sofia`).
- A secret não está entre os caminhos mascarados do logger atual (`src/shared/logger/index.ts:4-11`); se ela aparecer num objeto logado, sai em claro.
- Detalhes que afetam a integração do cliente (formato da assinatura, comportamento na rotação) ainda dependem da revisão de segurança (`[09:46] Sofia`).

**Neutras**
- A tabela de configuração, a geração de secret e o endpoint de rotação são a criar, no módulo de webhooks.

**Trade-off:** ganha-se autenticidade, integridade e isolamento de vazamento por endpoint com um padrão que todo cliente conhece, ao custo de guardar e rotacionar uma secret por endpoint, com duas válidas durante a rotação.

## Referências

- `[09:19] Sofia`, `[09:20] Sofia`, `[09:21] Sofia`, `[09:21] Bruno`, `[09:22] Diego`, `[09:22] Sofia`, `[09:23] Sofia`, `[09:31] Marcos`, `[09:44] Diego`, `[09:46] Sofia`, `[09:48] Larissa`
- `src/shared/logger/index.ts:4-11`

# FDD — Sistema de Webhooks de Notificação de Pedidos

## Contexto e motivação técnica

**FDD-CTX-01** — A alteração de status em [`OrderService.changeStatus`](../src/modules/orders/order.service.ts) já é transacional. A nova fronteira é entregar notificações fora da transação, mantendo a publicação do evento junto da alteração de pedido, histórico e estoque. Consultas existentes continuam disponíveis aos integradores.

## Objetivos técnicos

- **FDD-OBJ-01** — Preservar atomicidade entre transição e outbox, gerar uma identidade estável por evento e permitir investigação e recuperação de falhas por destino.
- **FDD-OBJ-02** — Usar o MySQL e os padrões do OMS. A primeira versão roda um worker separado, com polling de 2 segundos. A meta de latência do produto está no [PRD](PRD.md#objetivos-e-métricas-de-sucesso).

## Escopo e exclusões

**FDD-SCOPE-01** — O gatilho é uma transição válida via `changeStatus`. Criação de pedido em `PENDING`, detalhes dos itens no payload e recebimento de webhooks de terceiros ficam fora desse fluxo. A API recebe chamadas de gestão da configuração e do replay. As iniciativas adiadas estão no [PRD](PRD.md#escopo).

Os trechos marcados como **proposta** derivam das decisões ou convenções citadas no [Tracker](TRACKER.md). Eles descrevem uma forma de implementar a fase inicial e ficam sujeitos à revisão. Os exemplos HTTP usam esse desenho para dar um contrato concreto à discussão.

## Fluxos detalhados

### Persistência e criação do evento

**FDD-DATA-01 — Configuração.** Persistir o identificador UUID, `customerId`, URL HTTPS, estado ativo, status de interesse e material necessário para validar a rotação. **Proposta:** guardar a secret corrente, a anterior e a expiração da anterior, com acesso restrito. A proteção de armazenamento e o comportamento de uma nova rotação durante a janela precisam passar pela revisão de Sofia.

**FDD-DATA-02 — Outbox.** Persistir em `webhook_outbox` o UUID do evento, o pedido, o cliente, o snapshot, `created_at` e o estado operacional, com índices de estado e `created_at`. **Proposta:** manter uma linha de evento e uma unidade durável de entrega por endpoint selecionado. A unidade guarda `event_id`, `webhook_id`, estado da entrega (`PENDING`, `PROCESSING`, `DELIVERED` ou `FAILED`), número de tentativas e `nextAttemptAt`. Manter um histórico por tentativa com resultado, payload, resposta e duração. Indexar entregas elegíveis pelo estado e próximo horário. Isso permite retry e histórico independentes quando vários endpoints recebem o mesmo evento.

**FDD-DATA-03 — DLQ.** Persistir `webhook_dead_letter` separadamente, com payload, motivo e timestamp. **Proposta:** guardar também IDs de evento e endpoint, referência à entrega finalizada e, no replay, ator e horário. Assim, a execução seguinte pode reutilizar o snapshot e os registros anteriores permanecem consultáveis.

**FDD-FLOW-01 — Enfileirar dentro da transação.** Em `changeStatus`, após as regras de negócio, ajuste de estoque, atualização do pedido e gravação do histórico, chamar `publishWebhookEvent(tx, order, fromStatus, toStatus)` antes do retorno da transação. Usar o mesmo `tx` para buscar configurações ativas do cliente que aceitem `toStatus`. Se a consulta retornar zero destinos, concluir a transição sem criar outbox. Caso contrário, gerar o UUID e renderizar o snapshot uma vez ao inserir o evento. No modelo proposto, inserir também as unidades de entrega na mesma transação. Propagar falha de persistência para reverter todas as escritas. O serviço de pedidos encerra no commit e o worker assume a partir daí.

### Processamento pelo worker

**FDD-FLOW-02 — Capturar o trabalho.** A cada 2 segundos, o processo separado consulta um lote pequeno ordenado por `created_at`, começando pelos elegíveis mais antigos. **Proposta:** selecionar unidades pendentes da outbox cujo `nextAttemptAt` venceu, inclusive as recém-enfileiradas, com desempate estável. Reservar cada unidade em transação curta com atualização condicional para `PROCESSING`. Persistir o início da tentativa e um prazo de recuperação antes do HTTP. Processar serialmente na fase de single-worker. A ordem implícita por pedido vale para o processamento de eventos elegíveis. Um evento adiado por retry pode chegar depois de outro evento do mesmo pedido.

**FDD-FLOW-03 — Entregar e registrar.** Carregar o snapshot e a configuração do endpoint, preparar a assinatura e enviar o JSON por HTTPS. O timeout de rede é de 10 segundos. **Proposta:** considerar `2xx` sucesso e registrar o resultado da tentativa junto com a mudança de estado em transação curta. Em caso de sucesso, marcar a unidade como entregue e jamais reagendá-la pelo resultado de outro endpoint. A outbox reflete o conjunto de entregas. Enquanto houver unidades ativas, segue processável. Ao concluir todas, termina como entregue se todas tiveram sucesso ou como falha se houver falha permanente. A política para destinos editados ou removidos depois do enfileiramento precisa de confirmação. Para revisão, a proposta mantém a identidade do destino selecionado e consulta sua configuração atual a cada envio. Remoção ou desativação interromperia envios pendentes daquele destino, com motivo registrado e histórico preservado.

### Retry, recuperação e DLQ

**FDD-FLOW-04 — Reagendar.** A reunião fixa backoff de `1 min`, `5 min`, `30 min`, `2 h` e `12 h`, além do total registrado de cinco tentativas. Para implementação, persistir o próximo horário e liberar o worker para outros eventos. **Proposta para revisão:** começar de imediato e contar a primeira chamada como tentativa 1. Nesse caso, as tentativas 2 a 5 seguem respectivamente após `1 min`, `5 min`, `30 min` e `2 h` da falha anterior. Se o time confirmar cinco retries além do envio inicial, o intervalo de `12 h` antecede a sexta chamada. Fechar a contagem antes de ativar a política ou congelar os testes. Timeout é falha retentável por decisão da reunião. **Proposta:** tratar falhas de rede e HTTP fora de `2xx` pelo mesmo fluxo e registrar o motivo. O resultado fica pendente até `nextAttemptAt` ou terminal ao esgotar a política.

**FDD-FLOW-05 — Recuperar após reinício.** **Proposta:** usar a reserva persistida para recuperar uma unidade `PROCESSING` abandonada. Escolher prazo acima do timeout HTTP e confirmar o dono da reserva na atualização final. Ao expirar sem resultado gravado, registrar tentativa de resultado desconhecido e seguir a política do mesmo evento. Isso conserva o orçamento de tentativas e permite repetição se o destinatário recebeu a chamada antes da queda. O snapshot e `X-Event-Id` continuam iguais.

**FDD-FLOW-06 — Registrar a falha definitiva.** Ao esgotar tentativas, gravar a entrada da DLQ e finalizar a unidade na mesma transação. **Proposta:** um snapshot acima de 64 KB causa erro antes de qualquer HTTP, fica registrado como falha permanente e segue para a DLQ. O tamanho é medido sobre os bytes do JSON serializado, com `64 × 1024` bytes como interpretação proposta. O snapshot íntegro fica disponível para diagnóstico. Nenhum dado é truncado para tentar a entrega.

**FDD-FLOW-07 — Replay manual.** Depois de autenticar e exigir `ADMIN`, localizar a entrada da DLQ e voltar a registrá-la como pendente. Auditar quem acionou o replay pelo ID do usuário. **Proposta:** criar novo ciclo de entrega para o destino original, preservar snapshot e `event_id`, reiniciar as tentativas e registrar a autoria na mesma transação que volta a unidade à outbox. Se duas chamadas usarem a mesma entrada, atualização condicional permite um replay e devolve conflito à outra. Se o ciclo novo também esgotar a política, terá sua própria entrada de DLQ. O worker continua responsável pelo HTTP.

## Contratos públicos

### Gestão pela API do OMS

**FDD-HTTP-01 — Convenções de API.** As rotas abaixo usam `/api/v1`, prefixo já montado no OMS. Enviar `Authorization: Bearer <jwt>` e `Content-Type: application/json` quando houver corpo. `X-Request-Id` segue o middleware atual. CRUD aceita `ADMIN` e `OPERATOR` autenticados. O cadastro recebe o identificador do cliente da requisição, pois o JWT guarda o usuário. A mesma autenticação é a proposta para histórico e rotação. O replay exige `ADMIN`.

**FDD-HTTP-02 — Convenções propostas.** Usar `customerId` no corpo do cadastro e na query da listagem, mantendo o estilo camelCase da API de gestão. As rotas por ID identificam o endpoint de webhook diretamente. `eventStatuses` usa valores de `OrderStatus` e filtra pelo status de destino. O cadastro valida a existência do cliente, o formato UUID e a URL HTTPS e gera a secret no servidor. A secret aparece em respostas de emissão, na criação e na rotação. Os demais retornos trazem somente a configuração pública. Os valores de exemplo abaixo representam dados fictícios.

**FDD-HTTP-03 — Cadastrar.** `201 Created`. O cadastro começa ativo no exemplo proposto.

```http
POST /api/v1/webhooks HTTP/1.1
Authorization: Bearer <jwt>
Content-Type: application/json

{"customerId":"47b698ce-f4bc-490b-8f3d-b4f2fa7fddad","url":"https://cliente.example/webhooks/oms","eventStatuses":["SHIPPED","DELIVERED"]}

HTTP/1.1 201 Created
Content-Type: application/json

{"id":"e543d83b-65e9-4111-b8b0-160cd3688c73","customerId":"47b698ce-f4bc-490b-8f3d-b4f2fa7fddad","url":"https://cliente.example/webhooks/oms","active":true,"eventStatuses":["SHIPPED","DELIVERED"],"secret":"<secret-emitida>"}
```

**FDD-HTTP-04 — Listar configurações do cliente.** `200 OK` com os cadastros do `customerId`, ou `items: []` para cliente sem cadastros.

```http
GET /api/v1/webhooks?customerId=47b698ce-f4bc-490b-8f3d-b4f2fa7fddad HTTP/1.1
Authorization: Bearer <jwt>

HTTP/1.1 200 OK
Content-Type: application/json

{"items":[{"id":"e543d83b-65e9-4111-b8b0-160cd3688c73","customerId":"47b698ce-f4bc-490b-8f3d-b4f2fa7fddad","url":"https://cliente.example/webhooks/oms","active":true,"eventStatuses":["SHIPPED","DELIVERED"]}]}
```

**FDD-HTTP-05 — Editar configuração.** `200 OK`. A proposta permite atualizar parcialmente URL, status de interesse e estado ativo. A secret é gerenciada pela operação de rotação.

```http
PATCH /api/v1/webhooks/e543d83b-65e9-4111-b8b0-160cd3688c73 HTTP/1.1
Authorization: Bearer <jwt>
Content-Type: application/json

{"eventStatuses":["DELIVERED"]}

HTTP/1.1 200 OK
Content-Type: application/json

{"id":"e543d83b-65e9-4111-b8b0-160cd3688c73","customerId":"47b698ce-f4bc-490b-8f3d-b4f2fa7fddad","url":"https://cliente.example/webhooks/oms","active":true,"eventStatuses":["DELIVERED"]}
```

**FDD-HTTP-06 — Remover configuração.** `204 No Content`. Requisição e resposta sem corpo.

```http
DELETE /api/v1/webhooks/e543d83b-65e9-4111-b8b0-160cd3688c73 HTTP/1.1
Authorization: Bearer <jwt>

HTTP/1.1 204 No Content
```

**FDD-HTTP-07 — Consultar entregas.** `200 OK`. A proposta retorna até as 100 tentativas mais recentes do endpoint, da mais recente à mais antiga, com resultado, payload, resposta e tempo. Timeout pode ter `response: null`. O resultado vazio é `items: []`.

```http
GET /api/v1/webhooks/e543d83b-65e9-4111-b8b0-160cd3688c73/deliveries HTTP/1.1
Authorization: Bearer <jwt>

HTTP/1.1 200 OK
Content-Type: application/json

{"items":[{"eventId":"c3813c19-1e90-41b9-aaa8-1607f6701dae","attempt":1,"result":"SUCCESS","sentAt":"2026-11-19T12:00:02Z","durationMs":142,"payload":{"event_id":"c3813c19-1e90-41b9-aaa8-1607f6701dae","event_type":"order.status_changed","timestamp":"2026-11-19T12:00:00Z","order_id":"8de72d87-2e90-4cfd-8f58-da29ff7d623c","order_number":"ORD-000123","from_status":"PROCESSING","to_status":"SHIPPED","customer_id":"47b698ce-f4bc-490b-8f3d-b4f2fa7fddad","total_cents":15990},"response":{"statusCode":200,"body":"ok"}}]}
```

**FDD-HTTP-08 — Rotacionar secret.** `200 OK`. Rota e formato propostos. O servidor emite uma nova secret e mantém a anterior válida até o horário informado, 24 horas após a rotação. A requisição fica sem corpo.

```http
POST /api/v1/webhooks/e543d83b-65e9-4111-b8b0-160cd3688c73/rotate-secret HTTP/1.1
Authorization: Bearer <jwt>

HTTP/1.1 200 OK
Content-Type: application/json

{"secret":"<nova-secret>","previousSecretExpiresAt":"2026-11-20T12:00:00Z"}
```

**FDD-HTTP-09 — Solicitar replay da DLQ.** `202 Accepted` na proposta, pois o replay recoloca trabalho na fila. A requisição fica sem corpo.

```http
POST /api/v1/admin/webhooks/dead-letter/234f6cba-95e2-4c35-9fc4-9d0b9737f2b8/replay HTTP/1.1
Authorization: Bearer <jwt-admin>

HTTP/1.1 202 Accepted
Content-Type: application/json

{"eventId":"c3813c19-1e90-41b9-aaa8-1607f6701dae","status":"PENDING"}
```

### Envio ao destinatário

**FDD-EVT-01 — Corpo do evento.** Enviar `POST` HTTPS com o snapshot JSON de `order.status_changed`. `timestamp` é o instante ISO 8601 registrado para o evento. `order_number` e `total_cents` correspondem a `orderNumber` e `totalCents` do pedido. O cliente usa `GET /api/v1/orders/:id` se precisar consultar os itens ou o estado atual do pedido. O snapshot é preservado em retry e, na proposta, também em replay.

**FDD-EVT-02 — Headers e assinatura.** `X-Event-Id` é o UUID do corpo. `X-Webhook-Id` identifica o cadastro escolhido. `X-Timestamp` registra o horário do envio, distinto do instante do evento. Pode servir como sinal temporal para o cliente. A assinatura acordada cobre os bytes exatos do corpo JSON. A deduplicação é pelo `X-Event-Id`. **Proposta:** representar a assinatura por `sha256=<hex>` em `X-Signature`. Na janela de rotação, enviar duas assinaturas separadas por vírgula, cada uma calculada sobre o mesmo corpo com uma das secrets. No fim de 24 horas, assinar só com a nova secret. Confirmar o formato e a estratégia de rotação na revisão de segurança.

```http
POST /webhooks/oms HTTP/1.1
Host: cliente.example
Content-Type: application/json
X-Event-Id: c3813c19-1e90-41b9-aaa8-1607f6701dae
X-Webhook-Id: e543d83b-65e9-4111-b8b0-160cd3688c73
X-Timestamp: 2026-11-19T12:00:02Z
X-Signature: sha256=<hmac-hex-do-corpo>

{"event_id":"c3813c19-1e90-41b9-aaa8-1607f6701dae","event_type":"order.status_changed","timestamp":"2026-11-19T12:00:00Z","order_id":"8de72d87-2e90-4cfd-8f58-da29ff7d623c","order_number":"ORD-000123","from_status":"PROCESSING","to_status":"SHIPPED","customer_id":"47b698ce-f4bc-490b-8f3d-b4f2fa7fddad","total_cents":15990}

HTTP/1.1 200 OK
Content-Type: text/plain

ok
```

## Matriz de erros previstos

**FDD-ERR-01 — Envelope e fronteiras.** Erros próprios do módulo usam `AppError` e `WEBHOOK_*`. O middleware central retorna `{"error":{"code":"…","message":"…"}}`, com `details` quando disponível. Erros compartilhados de autenticação (`401 UNAUTHORIZED`), role (`403 FORBIDDEN`) e validação genérica (`400 VALIDATION_ERROR`) conservam o contrato do OMS. Para uma URL inválida ter o código do módulo, a regra de URL HTTPS validada no schema precisa ser mapeada no fluxo de validação de webhooks para `AppError`, mantendo o middleware central.

| ID | Código do módulo | Condição | Comportamento proposto |
| --- | --- | --- | --- |
| **FDD-ERR-02** | `WEBHOOK_INVALID_URL` | URL inválida ou com protocolo diferente de HTTPS | `400` no cadastro ou na edição. |
| **FDD-ERR-03** | `WEBHOOK_CUSTOMER_NOT_FOUND` | `customerId` válido sem cliente correspondente | `404` no cadastro ou na listagem. |
| **FDD-ERR-04** | `WEBHOOK_NOT_FOUND` | ID de webhook inexistente | `404` nas operações por ID. |
| **FDD-ERR-05** | `WEBHOOK_DEAD_LETTER_NOT_FOUND` | Entrada da DLQ inexistente | `404` no replay. |
| **FDD-ERR-06** | `WEBHOOK_ALREADY_REPLAYED` | Replay da mesma entrada já aceito | `409` no replay. |
| **FDD-ERR-07** | `WEBHOOK_PAYLOAD_TOO_LARGE` | Snapshot excede 64 KB | Falha do worker, sem envio. Registrar o motivo na DLQ. |
| **FDD-ERR-08** | `WEBHOOK_DELIVERY_TIMEOUT` | Chamada excede 10 segundos | Falha retentável do worker. |
| **FDD-ERR-09** | `WEBHOOK_DELIVERY_FAILED` | Erro de rede ou resposta fora de `2xx` | Registrar o erro de rede ou status recebido e aplicar retry. |

Exemplo para `POST /api/v1/webhooks` com `url` igual a `http://cliente.example/webhooks/oms`.

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{"error":{"code":"WEBHOOK_INVALID_URL","message":"A URL do webhook deve usar HTTPS"}}
```

## Estratégias de resiliência

- **FDD-RES-01 — API e banco.** Manter HTTP de entrega fora do caminho da transação. Erro no enqueue reverte tudo. Indisponibilidade da API ou do worker após o commit deixa o evento registrado para processamento pelo worker quando disponível.
- **FDD-RES-02 — Destino externo.** Limitar cada chamada a 10 segundos. Respeitar o backoff persistido após falha e recuperar reservas vencidas conforme o fluxo. A DLQ e o replay manual formam o fallback. Email permanece adiado.

## Observabilidade

- **FDD-OBS-01 — Métricas propostas.** Medir tempo entre commit e confirmação HTTP nas entregas bem-sucedidas na primeira tentativa, duração de cada tentativa, contagem de sucessos, falhas, retries, entradas em DLQ e replays. Acompanhar tamanho do backlog e idade do elegível mais antigo. Esses sinais apoiam a meta de latência, o diagnóstico de entregas e a decisão futura sobre taxa de envio. Plataforma define a coleta no ambiente do OMS.
- **FDD-OBS-02 — Logs e auditoria.** Reusar o Pino em API e worker. No replay, registrar quem acionou. **Proposta:** incluir `eventId`, `webhookId`, número da tentativa, duração e resultado nos logs de processamento. Para replay, incluir também `deadLetterId`, `userId` e `requestId`. Excluir secrets, tokens, assinaturas e corpos dos logs operacionais. O histórico de entregas fornece o payload e a resposta pela API de gestão.
- **FDD-OBS-03 — Tracing por correlação.** **Proposta:** correlacionar enqueue, tentativa, reagendamento, DLQ e replay pelo UUID do evento, usando `webhookId` para separar os destinos e o `requestId` existente para a chamada da API. O destinatário recebe o mesmo `X-Event-Id`. A reunião decidiu reutilizar o logger e deixou a instrumentação distribuída sem ferramenta definida.

## Dependências e compatibilidade

**FDD-DEP-01** — A solução usa o mesmo MySQL e `DATABASE_URL` do OMS. O worker abre a instância de Prisma do próprio processo. O módulo reutiliza Express, Zod e Pino já presentes no [`package.json`](../package.json). O destinatário precisa de um endpoint HTTPS, verificar HMAC-SHA256 durante a rotação e usar `X-Event-Id` para deduplicar.

**FDD-DEP-02** — O endpoint existente de pedido mantém seu contrato de leitura e transição. A extensão de `changeStatus` acrescenta a gravação atômica da outbox para transições elegíveis. A equipe preserva as regressões já cobertas em [`tests/orders.test.ts`](../tests/orders.test.ts) e revisa o código de segurança com Sofia antes do deploy.

## Integração com o sistema existente

| ID | Arquivo existente | Integração proposta |
| --- | --- | --- |
| **FDD-CODE-01** | [`src/modules/orders/order.service.ts`](../src/modules/orders/order.service.ts) | Inserir a chamada de publicação dentro do callback de `$transaction` de `changeStatus`, depois de gravar o histórico e antes de concluir. Reusar `tx` e deixar o caminho de criação do pedido separado. |
| **FDD-CODE-02** | [`src/modules/orders/order.status.ts`](../src/modules/orders/order.status.ts) | Preservar a máquina de estados e as regras de estoque. Só executar a publicação quando o fluxo existente validar a transição. |
| **FDD-CODE-03** | [`src/modules/orders/order.schemas.ts`](../src/modules/orders/order.schemas.ts) | Usar a mesma enum `OrderStatus` na validação dos filtros de assinatura. |
| **FDD-CODE-04** | [`src/app.ts`](../src/app.ts) | Construir o controller de webhooks com os serviços e repositórios do novo domínio em `buildControllers`. O prefixo da API vem de `buildApp`. |
| **FDD-CODE-05** | [`src/routes/index.ts`](../src/routes/index.ts) | Montar o roteador de configurações e a rota administrativa de replay no roteador versionado. |
| **FDD-CODE-06** | [`src/middlewares/auth.middleware.ts`](../src/middlewares/auth.middleware.ts) | Aplicar `authenticate` e `requireRole('ADMIN')` no replay. Usar `req.user.id` como ator e ler o cliente nos dados da requisição. |
| **FDD-CODE-07** | [`src/middlewares/validate.middleware.ts`](../src/middlewares/validate.middleware.ts) | Seguir o padrão de schemas de params, query e body. Adaptar o tratamento de erros específicos no módulo, usando o envelope comum. |
| **FDD-CODE-08** | [`src/shared/errors/app-error.ts`](../src/shared/errors/app-error.ts) | Construir erros de domínio com mensagem, status HTTP, código `WEBHOOK_*` e detalhes quando aplicável. |
| **FDD-CODE-09** | [`src/middlewares/error.middleware.ts`](../src/middlewares/error.middleware.ts) | Entregar erros via `next(err)` e reutilizar a serialização central de `AppError`. |
| **FDD-CODE-10** | [`src/shared/logger/index.ts`](../src/shared/logger/index.ts) | Reusar Pino para resultados e auditoria, emitindo apenas os campos necessários. |
| **FDD-CODE-11** | [`src/middlewares/request-logger.middleware.ts`](../src/middlewares/request-logger.middleware.ts) | Correlacionar a requisição de gestão e replay pelo `req.id` já preenchido. |
| **FDD-CODE-12** | [`src/config/database.ts`](../src/config/database.ts) | Usar a configuração Prisma existente em cada processo com a mesma conexão lógica ao MySQL. |
| **FDD-CODE-13** | [`src/server.ts`](../src/server.ts) | Usar o bootstrap e o encerramento do processo de API como referência para uma entrada independente do worker. O comando `npm run worker` é planejado para a implementação. |
| **FDD-CODE-14** | [`prisma/schema.prisma`](../prisma/schema.prisma) | Seguir o padrão de UUID e mapeamento de nomes ao modelar configuração, outbox, entregas e DLQ. Usar as relações já existentes de pedido e cliente como referência. |
| **FDD-CODE-15** | [`src/modules/customers/customer.controller.ts`](../src/modules/customers/customer.controller.ts) | Usar os status `201`, `200` e `204` como referência para os contratos de CRUD e seguir o fluxo do controller com `next(err)`. |

## Critérios de aceite técnicos

| ID | Verificação | Resultado esperado |
| --- | --- | --- |
| **FDD-AC-01** | Forçar falha de escrita da outbox em uma transição `PENDING` → `PAID` e exercitar transição inválida e falta de estoque. | A falha de enqueue desfaz status, histórico e baixa de estoque. As validações atuais seguem impedindo transições inválidas e seus eventos. |
| **FDD-AC-02** | Mudar status com zero, um e múltiplos cadastros compatíveis e alterar o pedido antes da entrega. | Zero destinos gera zero eventos. Os destinos elegíveis recebem o snapshot original. Falha em um destino deixa os resultados dos demais independentes. |
| **FDD-AC-03** | Simular timeout, reinício do worker, esgotamento do retry e replay administrativo, com relógio controlado. | A tentativa falha aos 10 segundos, o próximo processamento respeita o agendamento confirmado e a DLQ registra o motivo. O replay reabre trabalho e registra o ator. Tentativas do mesmo evento mantêm o UUID. |
| **FDD-AC-04** | Testar os contratos HTTP, recusa de URL HTTP, tamanho limite, verificação de assinatura e expiração da secret anterior. | `ADMIN` e `OPERATOR` autenticados acessam o CRUD. Só `ADMIN` faz replay. Apenas HTTPS é aceito, payload acima de 64 KB gera falha de envio e a janela da secret anterior encerra em 24 horas. |
| **FDD-AC-05** | Medir o caminho de uma transição elegível até confirmação HTTP pelo destinatário responsivo, com worker e fila saudáveis. | Validar a meta de menos de 10 segundos nesse cenário. Registrar separadamente a duração da chamada e o tempo em fila. |

## Riscos e mitigação

- **FDD-RISK-01 — Acesso ao cliente incorreto.** O código atual não relaciona `User` a `Customer`. A área de Segurança precisa confirmar como autorizar acesso ao cadastro e ao histórico por cliente antes da exposição B2B. Esse ponto está no [RFC](RFC.md#questões-em-aberto).
- **FDD-RISK-02 — Duplicação e atraso.** Uma tentativa com resultado desconhecido ou um cliente indisponível pode gerar repetição e chegada fora da ordem inicial. Conservar `X-Event-Id` e documentar a semântica no portal. Usar o histórico para diagnóstico e a DLQ para intervenção autorizada.
- **FDD-RISK-03 — Pressão operacional na fila.** Volume acumulado e lentidão do destino aumentam a defasagem. Consultar lotes pequenos por índices, limitar a duração do HTTP, medir backlog e retomar a discussão de taxa e arquivamento quando houver dados.
- **FDD-RISK-04 — Vazamento ou troca prematura de secret.** Separar secrets por endpoint, aplicar a janela de 24 horas e revisar geração e HMAC com Sofia. Expor credenciais apenas na emissão e omiti-las dos logs é a proposta que reduz a exposição durante operação e diagnóstico.

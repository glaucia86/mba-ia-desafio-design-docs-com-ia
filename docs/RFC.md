# RFC — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| Autora | Glaucia Lemos |
| Status | Em revisão |
| Data | 10 de dezembro de 2026 |
| Revisores | Larissa (Tech Lead), Marcos (Produto), Bruno (Pedidos), Diego (Plataforma) e Sofia (Segurança) |

## Resumo executivo (TL;DR)

**RFC-PROP-01** — Proponho registrar mudanças de status de pedido em uma outbox transacional no MySQL e entregá-las por HTTP a partir de um worker separado. Essa divisão protege a operação de pedidos da indisponibilidade dos destinos. O cliente recebe eventos assinados e usa um identificador estável para deduplicar entregas.

## Contexto e problema

**RFC-CTX-01** — Atlas Comercial, MaxDistribuição e Nova Cargo consultam `GET /orders` periodicamente para descobrir mudanças. Eles pediram notificações de saída e consideram aceitável um intervalo inferior a 10 segundos. A Atlas sinalizou risco de migração se a demanda demorar.

**RFC-CTX-02** — A mudança de status já combina validação, atualização do pedido, histórico e estoque em uma transação. A proposta preserva essa unidade e acrescenta o registro durável do evento ao mesmo commit. Veja [`OrderService.changeStatus`](../src/modules/orders/order.service.ts).

## Proposta técnica

- **RFC-PROP-02 — Produção do evento.** O serviço de pedidos registra um snapshot no momento da transição, quando há configuração interessada naquele status. O mesmo commit confirma a transição e a publicação na outbox para processamento assíncrono.
- **RFC-PROP-03 — Operação independente.** Um único worker inicia com polling de 2 segundos, em processo próprio. Falhas transitórias acionam retry com backoff. A DLQ separada acomoda falhas definitivas e permite recuperação manual auditável por `ADMIN`.
- **RFC-PROP-04 — Contrato para o destinatário.** Os destinos HTTPS recebem eventos com HMAC-SHA256 e secret rotacionável isolada por endpoint. A entrega segue o modelo at-least-once, com deduplicação pelo consumidor via `X-Event-Id`. A ordenação implícita é por pedido nas condições discutidas para single-worker. A chegada após retry pode divergir da ordem inicial de processamento.
- **RFC-PROP-05 — Superfície de gestão.** A API autenticada permite configurar assinaturas por cliente e acompanhar entregas. Rotação e histórico ficam na própria API, com os padrões de módulos, validação, erros e logs já usados no OMS.

## Alternativas consideradas

| ID | Alternativa descartada | Trade-off que motivou o descarte |
| --- | --- | --- |
| **RFC-ALT-01** | Envio HTTP síncrono durante a mudança de status | Daria retorno imediato sobre a chamada externa, mas lentidão e indisponibilidade do destino passariam a afetar a transação do pedido. |
| **RFC-ALT-02** | Redis Streams | Introduziria infraestrutura dedicada de filas e seu custo operacional para um time pequeno. A outbox no MySQL existente atende ao desenho. |
| **RFC-ALT-03** | Trigger no banco para acionar o worker | Traria a reação para perto da escrita no banco, mas ainda exigiria um mecanismo adicional para alertar o processo externo. Polling atende à janela discutida. |
| **RFC-ALT-04** | Exactly-once | Reduziria a responsabilidade de deduplicação do destinatário, ao custo de coordenar entrega e processamento entre OMS e cliente. |

## Questões em aberto

| ID | Ponto para revisão | Encaminhamento |
| --- | --- | --- |
| **RFC-OPEN-01** | Limitar a taxa de envios de saída por cliente | A decisão foi observar o uso e retomar se o volume de chamadas se tornar um problema. |
| **RFC-OPEN-02** | Estratégia de escala com múltiplos workers | Particionamento por `order_id` e lock pessimista foram citados para o futuro. A fase inicial segue com uma instância. |
| **RFC-OPEN-03** | Arquivamento de registros entregues | A reunião citou algo em torno de 30 dias como hipótese para outra fase. A política de retenção permanece em aberto. |
| **RFC-OPEN-04** | Aplicação dos cinco intervalos de backoff | O resumo registra cinco tentativas no total e cinco intervalos. Confirmar com Bruno e Diego se a chamada inicial está incluída no total e em que momento entra o intervalo de 12 horas. |
| **RFC-OPEN-05** | Vínculo entre operador autenticado e cliente | O JWT carrega o usuário e sua role. A reunião decidiu informar o cliente na requisição e permitir qualquer role autenticada no CRUD. Sofia precisa revisar como controlar acesso entre clientes antes de expor os dados B2B. A origem deste ponto é a diferença entre o contrato decidido e o modelo disponível no código. |

## Impacto e riscos

- **RFC-RISK-01 — Pressão no MySQL.** A API ganha uma escrita transacional para mudanças elegíveis e o worker acrescenta consultas recorrentes. Lotes pequenos e índices na outbox reduzem o custo inicial. O time pode partir das métricas descritas no FDD para verificar a capacidade.
- **RFC-RISK-02 — Dependência do destinatário.** Um cliente lento ou indisponível pode atrasar notificações e acumular falhas. O worker limita o tempo de espera por chamada e segue a política de retry e DLQ. Duplicatas são parte do contrato e devem ser comunicadas no portal.
- **RFC-RISK-03 — Segurança e planejamento.** A estimativa discutida foi de três sprints, com pelo menos dois dias úteis para revisão de segurança de Sofia antes do deploy. A revisão cobre HMAC e geração de secrets. Marcos ficou de confirmar o prazo com os clientes.

## Decisões relacionadas

- [ADR-001 — Outbox transacional no MySQL](adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002 — Retry com backoff e DLQ](adrs/ADR-002-retry-com-backoff-e-dlq.md)
- [ADR-003 — HMAC-SHA256 com secret por endpoint](adrs/ADR-003-hmac-com-secret-por-endpoint.md)
- [ADR-004 — Entrega at-least-once com X-Event-Id](adrs/ADR-004-at-least-once-com-event-id.md)
- [ADR-005 — Worker separado em polling](adrs/ADR-005-worker-separado-em-polling.md)
- [ADR-006 — Reuso dos padrões do OMS](adrs/ADR-006-reuso-dos-padroes-do-oms.md)

Para a revisão inicial, Bruno e Diego, validem os pontos de integração e retry. Sofia, revise os limites de acesso e o desenho de assinatura. Marcos, confirme a expectativa de latência e a comunicação aos destinatários. Os [contratos e fluxos do FDD](FDD.md) detalham a proposta e o [Tracker](TRACKER.md) liga os itens às fontes.

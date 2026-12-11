# PRD — Sistema de Webhooks de Notificação de Pedidos

## Resumo e contexto da feature

**PRD-CTX-01** — O OMS vai notificar clientes B2B quando o status dos seus pedidos mudar. Cada cliente poderá configurar os destinos e escolher os status de interesse pela API. A notificação sai do OMS para o sistema do cliente.

## Problema e motivação

**PRD-PROB-01** — Atlas Comercial, MaxDistribuição e Nova Cargo consultam `GET /orders` periodicamente para descobrir mudanças. Esse fluxo deixa a integração lenta e cara, além de exigir verificações repetidas. A Atlas sinalizou que pode trocar de fornecedor se a demanda não for atendida a tempo.

## Público-alvo e cenários de uso

| ID | Público | Cenário |
| --- | --- | --- |
| **PRD-PUB-01** | Equipes de integração dos clientes B2B | Receber mudanças de status no sistema próprio. Uma integração logística, por exemplo, pode assinar apenas `SHIPPED` e `DELIVERED`. |
| **PRD-PUB-02** | Operação do OMS com role `ADMIN` | Investigar uma falha definitiva, solicitar o reprocessamento manual e identificar quem o solicitou. |

## Objetivos e métricas de sucesso

| ID | Objetivo | Métrica e meta |
| --- | --- | --- |
| **PRD-MET-01** | Permitir que integrações B2B reajam rapidamente a uma mudança de pedido. | Tempo entre a confirmação da mudança de status e a confirmação HTTP pelo destino **inferior a 10 segundos** no cenário de entrega inicial, com destinatário responsivo e processamento normal. A definição da medição traduz a expectativa de tempo real da reunião em um cenário verificável. |

## Escopo

**PRD-SCOPE-01** — A fase contempla notificações outbound de mudanças de status, gestão dos destinos pela API, consulta do histórico de entregas, rotação de secret e replay administrativo. Consulte os requisitos abaixo e os [contratos do FDD](FDD.md#contratos-públicos).

### Fora de escopo

| ID | Item | Encaminhamento da reunião |
| --- | --- | --- |
| **PRD-OUT-01** | Notificações recebidas de clientes | O fluxo da feature é somente de saída. |
| **PRD-OUT-02** | Email de alerta ou fallback | Adiado para uma próxima fase, após medir o impacto. |
| **PRD-OUT-03** | Dashboard visual de webhooks | Fora da fase. O painel é um projeto separado de frontend. |
| **PRD-OUT-04** | Limitação de taxa de envio por cliente | Observar o volume antes de decidir. |
| **PRD-OUT-05** | Arquivamento de registros entregues | Fica para outra fase. A sugestão de cerca de 30 dias ainda precisa de decisão. |
| **PRD-OUT-06** | Múltiplos workers e ordenação global | A fase começa com um worker. A equipe revisita estratégia de escala se precisar de mais instâncias. |

## Requisitos funcionais

| ID | Requisito |
| --- | --- |
| **PRD-FR-01** | Cadastrar um destino por API autenticada, com URL, cliente indicado na requisição e lista de status desejados. |
| **PRD-FR-02** | Gerar uma secret exclusiva por endpoint e devolvê-la no cadastro. |
| **PRD-FR-03** | Listar pela API os cadastros de webhook de um cliente. |
| **PRD-FR-04** | Editar pela API a configuração de um webhook. |
| **PRD-FR-05** | Remover pela API a configuração de um webhook. |
| **PRD-FR-06** | Filtrar a mudança pelo status de destino escolhido. Registrar evento quando existir pelo menos uma configuração ativa e interessada para aquele cliente. |
| **PRD-FR-07** | Enviar a mudança de status ao destino com os dados básicos do pedido e a assinatura verificável pelo cliente. |
| **PRD-FR-08** | Permitir a rotação da secret pela API, com a anterior válida em paralelo por 24 horas. |
| **PRD-FR-09** | Exibir o histórico das últimas 100 entregas do endpoint, com resultado de sucesso ou falha, payload, resposta e tempo de resposta. |
| **PRD-FR-10** | Repetir entregas que falham conforme a política de backoff acordada e preservar falhas definitivas para investigação. |
| **PRD-FR-11** | Permitir que um usuário de role `ADMIN` solicite replay manual de uma falha definitiva e registrar quem o acionou. |
| **PRD-FR-12** | Identificar o evento de forma estável nas entregas para o cliente reconhecer duplicatas. |

## Requisitos não funcionais

| ID | Requisito |
| --- | --- |
| **PRD-NFR-01** | Aceitar somente URLs de destino HTTPS e autenticar o corpo da notificação com HMAC-SHA256. |
| **PRD-NFR-02** | Limitar o payload a 64 KB e registrar erro quando o evento exceder o limite. |
| **PRD-NFR-03** | Limitar cada chamada de entrega a 10 segundos, tratando o timeout como falha passível de retry. |
| **PRD-NFR-04** | Operar com semântica at-least-once, de modo que o cliente possa receber a mesma notificação mais de uma vez. A política de retry é finita e encaminha falhas definitivas para recuperação manual. |
| **PRD-NFR-05** | Confirmar de forma atômica a transição de status e o registro do evento elegível. A entrega ao destino é assíncrona. |
| **PRD-NFR-06** | Usar autenticação JWT existente. Qualquer role autenticada tem acesso às operações de CRUD previstas para a fase. A regra de autorização entre clientes precisa de revisão no [RFC](RFC.md#questões-em-aberto). |

## Decisões e trade-offs principais

- **PRD-TRADE-01** — A mudança de status segue disponível quando o destino estiver lento ou fora do ar. Em troca, a entrega é assíncrona e a operação precisa acompanhar a fila e as falhas definitivas.
- **PRD-TRADE-02** — A integração delega a deduplicação ao cliente em troca de um modelo operacional mais simples. O portal de desenvolvedores vai explicar como usar `X-Event-Id`.

## Dependências

- **PRD-DEP-01** — O cliente precisa disponibilizar URL HTTPS e implementar a verificação da assinatura e a deduplicação. Marcos ficou de documentar a integração no portal de desenvolvedores.
- **PRD-DEP-02** — A entrega depende do OMS, do MySQL existente e da execução separada do worker. O cadastro se integra à autenticação atual da API.
- **PRD-DEP-03** — A estimativa discutida foi de três sprints, incluindo ao menos dois dias úteis para a revisão de segurança de Sofia antes do deploy. Marcos ficou de confirmar o prazo com os clientes.

## Riscos e mitigação

As classificações de probabilidade e impacto são uma avaliação qualitativa deste PRD com base nos casos discutidos na reunião.

| ID | Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- | --- |
| **PRD-RISK-01** | Destino do cliente fica indisponível durante a entrega. | Média, já houve manutenção planejada de horas. | Alto, o cliente pode ficar sem uma atualização operacional. | Aplicar timeout, backoff, DLQ e replay manual auditável. |
| **PRD-RISK-02** | Secret aparece em logs ou vaza durante a integração. | Média, houve caso anterior em log de cliente. | Alto para o endpoint afetado, pois terceiros podem produzir assinaturas válidas com a credencial. | Isolar a secret por endpoint, oferecer rotação e revisar geração e assinatura antes do deploy. |
| **PRD-RISK-03** | Um destinatário aplica duas vezes a mesma mudança. | Média, a semântica de entrega admite repetição. | Alto para integrações que disparam ações operacionais a cada chamada. | Fornecer `X-Event-Id` estável e destacar no portal que o processamento do cliente deve deduplicar por esse ID. |

## Critérios de aceitação

| ID | Cenário | Resultado esperado |
| --- | --- | --- |
| **PRD-AC-01** | Usuário autenticado cadastra um destino para `SHIPPED` e `DELIVERED` e depois edita, lista ou remove o cadastro. | A configuração reflete as operações e a criação devolve uma secret exclusiva. Um status sem destinatário interessado não é publicado. |
| **PRD-AC-02** | Pedido muda para um status de interesse e o destino responde em condições normais. | O cliente confirma a entrega inicial em menos de 10 segundos e consegue verificar a assinatura e identificar o evento. |
| **PRD-AC-03** | Destino falha até o limite confirmado de tentativas. Um administrador solicita replay. | O histórico mostra a falha e a duração. O evento fica disponível para replay manual, com auditoria do autor. Um `OPERATOR` não faz o replay. |
| **PRD-AC-04** | Cliente rotaciona a secret ou tenta cadastrar um destino HTTP. | A secret anterior funciona durante a janela de 24 horas e expira depois. O cadastro HTTP é rejeitado. |

## Estratégia de testes e validação

- **PRD-TEST-01 — Integração ponta a ponta.** Exercitar cadastro, filtro, mudança de status, entrega ao destino controlado e consulta de histórico. Medir a entrega inicial no cenário definido para `PRD-MET-01` e validar as falhas e o replay descritos em `PRD-AC-03`.
- **PRD-TEST-02 — Regressão do OMS.** Usar os casos existentes de transição, histórico e estoque em [`tests/orders.test.ts`](../tests/orders.test.ts) como base para verificar que a mudança preserva o comportamento de pedidos.
- **PRD-TEST-03 — Revisão de segurança.** Validar requisitos de HTTPS, autenticação, role do replay, geração de secrets, assinatura, rotação e limite de payload antes do deploy. Sofia revisa HMAC e geração de secrets conforme combinado.

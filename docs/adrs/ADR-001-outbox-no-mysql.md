# ADR-001 — Outbox transacional no MySQL

## Status

Aceito na reunião técnica.

## Contexto

[`OrderService.changeStatus`](../../src/modules/orders/order.service.ts) executa a transição, o ajuste de estoque quando aplicável e a gravação de histórico na mesma transação. A notificação precisa refletir uma mudança efetivamente confirmada. [09:04 Bruno, 09:06 Diego e 09:40 Bruno](../../TRANSCRICAO.md)

## Decisão

Persistir o evento em `webhook_outbox` no MySQL, usando a mesma transação da mudança de status. Um worker independente faz a entrega após o commit. O evento tem UUID e guarda o payload renderizado no momento da transição. [09:08 Larissa, 09:40 Bruno e 09:51–09:52 Larissa](../../TRANSCRICAO.md)

## Alternativas Consideradas

- Enviar HTTP dentro da transação. A latência e as falhas do destino passariam a afetar a alteração de pedidos. [09:04 Bruno](../../TRANSCRICAO.md)
- Usar Redis Streams. Para o volume e a equipe considerados, adicionar infraestrutura Redis sem necessidade imediata teria um custo operacional maior. [09:07 Larissa e Diego](../../TRANSCRICAO.md)

## Consequências

- O commit confirma pedido e evento juntos. Uma falha de gravação da outbox desfaz também status, histórico e estoque da transição.
- O MySQL assume a escrita e a leitura da fila. O worker consulta lotes pequenos, com índices de estado e data de criação. O arquivamento de entregues fica para outra fase. [09:08 Diego e 09:40 Bruno](../../TRANSCRICAO.md)

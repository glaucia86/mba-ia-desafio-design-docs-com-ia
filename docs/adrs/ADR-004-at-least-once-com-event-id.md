# ADR-004 — Entrega at-least-once com X-Event-Id

## Status

Aceito na reunião técnica.

## Contexto

O worker pode fazer mais de um envio do mesmo evento. O cliente precisa reconhecer a repetição sem depender da quantidade de chamadas recebidas. [09:24–09:25 Diego](../../TRANSCRICAO.md)

## Decisão

Adotar entrega at-least-once, com a política finita de retry e a DLQ do [ADR-002](ADR-002-retry-com-backoff-e-dlq.md). Gerar um UUID ao inserir o evento na outbox e reutilizá-lo no header `X-Event-Id` para deduplicação pelo consumidor. [09:25 Diego e 09:26 Larissa](../../TRANSCRICAO.md)

## Alternativas Consideradas

- Exactly-once exigiria coordenação de ambos os lados e aumentaria a complexidade da integração. [09:25 Diego](../../TRANSCRICAO.md)

## Consequências

- O cliente tem uma chave estável para tornar o processamento idempotente. Marcos vai destacar essa responsabilidade no portal. [09:25 Diego e 09:26 Marcos](../../TRANSCRICAO.md)
- Uma entrega pode aparecer mais de uma vez, inclusive se o envio tiver sido aplicado pelo destinatário antes de o worker registrar o sucesso. A DLQ dá visibilidade ao esgotamento de tentativas. [09:18 Diego e 09:24–09:25 Diego](../../TRANSCRICAO.md)

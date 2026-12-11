# ADR-003 — HMAC-SHA256 com secret por endpoint

## Status

Aceito na reunião técnica.

## Contexto

Os clientes precisam verificar origem e integridade do corpo de eventos que saem da infraestrutura do OMS. Um vazamento de secret em log de cliente já havia ocorrido. [09:19 Sofia e 09:22 Diego](../../TRANSCRICAO.md)

## Decisão

Assinar o corpo do HTTP com HMAC-SHA256 e enviar a assinatura em `X-Signature`. Cada endpoint tem secret própria e pode rotacioná-la pela API. A anterior permanece válida em paralelo por 24 horas. Os destinos precisam usar HTTPS. [09:20–09:23 Sofia e 09:44 Diego](../../TRANSCRICAO.md)

## Alternativas Consideradas

- Uma secret global simplificaria a configuração inicial, mas o vazamento da credencial comprometeria todos os destinos. [09:21 Sofia](../../TRANSCRICAO.md)

## Consequências

- A verificação fica disponível ao cliente e o impacto de um vazamento se limita ao endpoint correspondente.
- Durante a transição, OMS e destinatário precisam conviver com duas secrets válidas. O formato das assinaturas em trânsito nesse intervalo e os controles de armazenamento ficam para revisão técnica. [09:21–09:22 Sofia e 09:46 Sofia](../../TRANSCRICAO.md)

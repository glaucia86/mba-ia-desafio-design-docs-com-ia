# ADR-002 — Retry com backoff e DLQ

## Status

Aceito na reunião técnica. A contagem operacional dos intervalos aguarda confirmação no [RFC](../RFC.md#questões-em-aberto).

## Contexto

Um endpoint do cliente pode ficar indisponível durante uma manutenção de horas. A operação precisa recuperar falhas transitórias e encontrar as que esgotaram o retry. [09:15–09:18 Diego](../../TRANSCRICAO.md)

## Decisão

Aplicar retry com backoff. A ata registra cinco tentativas no total e a sequência de `1 min`, `5 min`, `30 min`, `2 h`, `12 h`. Ao esgotar o limite, persistir payload, motivo e timestamp em `webhook_dead_letter`. Permitir replay manual por `ADMIN` com identificação do operador na auditoria. [09:17 Larissa, 09:18 Diego, 09:36 Sofia e Larissa e 09:48 Larissa](../../TRANSCRICAO.md)

## Alternativas Consideradas

- Limitar a três tentativas deixaria de cobrir manutenções de algumas horas, como as já observadas. [09:16 Bruno e Diego](../../TRANSCRICAO.md)
- Repetir indefinidamente manteria eventos pendentes quando um cliente abandonasse o destino. [09:15 Diego](../../TRANSCRICAO.md)
- Registrar a falha definitiva apenas na outbox foi discutido. A tabela separada facilita a leitura da fila ativa e guarda evidência para diagnóstico e replay. [09:17 Larissa e 09:18 Diego](../../TRANSCRICAO.md)

## Consequências

- O backoff dá tempo para o cliente se recuperar. A DLQ preserva o contexto da falha permanente.
- Uma falha definitiva passa a exigir intervenção manual. A operação mantém uma tabela adicional e precisa confirmar como os cinco intervalos cabem no total registrado. [09:18 Diego e 09:48 Larissa](../../TRANSCRICAO.md)

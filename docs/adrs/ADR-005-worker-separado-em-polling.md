# ADR-005 — Worker separado em polling

## Status

Aceito na reunião técnica.

## Contexto

O cliente considera aceitável uma notificação abaixo de 10 segundos em condições normais. O processamento de entregas precisa continuar independente dos reinícios da API. [09:02 Marcos e 09:11 Diego](../../TRANSCRICAO.md)

## Decisão

Rodar um único worker em processo Node separado, consultando a outbox a cada 2 segundos e buscando em lotes os pendentes mais antigos pelo `created_at`. Ele usa o mesmo MySQL e `DATABASE_URL`, com sua própria instância do Prisma, seguindo o modelo de entrada de [`src/server.ts`](../../src/server.ts). [09:08–09:12 Diego, 09:10–09:11 Larissa e 09:30 Bruno](../../TRANSCRICAO.md)

## Alternativas Consideradas

- Acionar o processo por trigger exigiria um mecanismo adicional para avisar o worker. A consulta periódica atende à janela discutida com menos dependências. [09:09 Bruno e Diego](../../TRANSCRICAO.md)
- Rodar dentro da API vincularia a disponibilidade do worker à do processo HTTP. [09:11 Diego](../../TRANSCRICAO.md)

## Consequências

- API e worker podem reiniciar independentemente. O polling acrescenta espera até a próxima consulta e gera leituras recorrentes no banco.
- O single-worker dá uma ordem implícita por pedido para eventos elegíveis. A ordenação global e a chegada com retry ficam fora dessa garantia. A escala com mais workers exige rever o modelo de concorrência. [09:12–09:14 Diego, Larissa e Marcos](../../TRANSCRICAO.md)

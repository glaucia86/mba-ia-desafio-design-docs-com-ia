# ADR-006 — Reuso dos padrões do OMS

## Status

Aceito na reunião técnica.

## Contexto

O módulo de clientes exemplifica a separação entre controller, service, repository, routes e schemas. O OMS já centraliza validação, erros, autenticação e logs. A montagem dos domínios ocorre em [`src/app.ts`](../../src/app.ts), com rotas em [`src/routes/index.ts`](../../src/routes/index.ts). [09:27 Bruno e 09:29–09:30 Bruno e Larissa](../../TRANSCRICAO.md)

## Decisão

Estruturar webhooks como os domínios existentes e reaproveitar schemas Zod, [`AppError`](../../src/shared/errors/app-error.ts), [`errorMiddleware`](../../src/middlewares/error.middleware.ts) e o [`logger` Pino](../../src/shared/logger/index.ts). O módulo usa códigos `WEBHOOK_*` para seus erros. A autenticação é a da API e o replay reaproveita [`requireRole`](../../src/middlewares/auth.middleware.ts) para exigir `ADMIN`. [09:28–09:30 Bruno e Larissa e 09:36 Larissa](../../TRANSCRICAO.md)

## Alternativas Consideradas

- Um módulo com convenções próprias de erro, validação e log seria uma alternativa plausível. Teria contratos e ferramentas paralelos, duplicando comportamentos já implementados e contrariando o reuso acordado. [09:29–09:30 Bruno e Larissa](../../TRANSCRICAO.md)

## Consequências

- O cliente da API encontra o mesmo envelope de erro e a mesma autenticação dos demais domínios.
- O módulo precisa encaixar seus próprios erros no tratamento centralizado e compartilhar os padrões de identificação e log existentes entre API e worker. [09:29–09:30 Bruno e Larissa](../../TRANSCRICAO.md)

# Da reunião ao documento

## Sobre o desafio

Este pacote transforma a reunião sobre webhooks de pedidos do OMS em documentação para produto, engenharia e segurança. O trabalho parte da transcrição e do código existente para registrar o que ficou decidido, oferecer um desenho implementável e indicar o que a equipe precisa revisar.

Cada documento responde a uma pergunta diferente, da necessidade dos clientes B2B aos contratos da API e à operação da entrega. O Tracker permite voltar às falas e aos arquivos que fundamentam cada item. [Enunciado original](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia/blob/e7f6311b96ee3b21bf8cb7077f53a6e4045143eb/README.md)

## Ferramentas de IA utilizadas

- ChatGPT Codex para interpretar o enunciado, recuperar evidências da transcrição, conferir a implementação atual do OMS, redigir em Markdown e revisar a consistência do pacote.

## Workflow adotado

1. Li o enunciado e a transcrição e tracei no código o caminho entre as rotas, o serviço de pedidos, a transação e o banco. Também conferi autenticação, erros e logging antes de propor interfaces.
2. Registrei as seis decisões nos ADRs e usei seus links para compor o RFC para revisão. O RFC reúne as alternativas rejeitadas e os pontos que ainda precisam de decisão.
3. Escrevi o FDD a partir das decisões e do código. Depois escrevi o PRD em linguagem de produto, com escopo, métrica, riscos e cenários de aceitação.
4. Cruzei os itens dos documentos com as fontes no Tracker e passei pela checklist do enunciado. Conferi se os links de transcrição apontavam para as falas certas, se os caminhos do código existiam e se os exemplos HTTP eram consistentes.

## Prompts customizados

~~~text
Leia TRANSCRICAO.md e, para cada tema, registre a última fala que fecha ou corrige a decisão, com horário e falante. Distinga decisão fechada, alternativa rejeitada, ponto adiado e detalhe que a reunião não definiu. Confronte 09:31 com 09:32 sobre customer_id, 09:17 com 09:48 sobre as cinco tentativas e os cinco intervalos, e 09:12–09:13 com o fluxo de retries sobre a ordem de chegada.
~~~

~~~text
Revise o FDD contra TRANSCRICAO.md e o código. Siga a transação em OrderService.changeStatus, o prefixo e os middlewares da API, o formato de AppError e os campos reais do JWT. Para cada contrato, mostre uma requisição e uma resposta consistentes. Marque como proposta os detalhes de implementação que não foram fechados, especialmente fan-out, reinício do worker e rotação. Confira os links e gere o Tracker usando somente falas e caminhos reais.
~~~

## Iterações e ajustes

O trabalho passou por quatro ciclos principais.

1. **Extração das decisões.** A primeira afirmação sobre cadastro sugeria inferir `customer_id` do JWT. Ao cruzar a continuação da conversa com `AuthUser`, adotei o fechamento de Larissa, que põe o cliente na requisição, e registrei a autorização entre clientes como ponto para revisão.
2. **Revisão arquitetural.** Ao transformar os intervalos em uma linha do tempo, a contagem mostrou que cinco tentativas totais geram quatro esperas depois de um envio inicial imediato. Mantive o total e a lista como falados, levantei a dúvida no RFC e expus as interpretações no FDD. Também delimitei a ordem de processamento a eventos elegíveis, pois retries podem alterar a ordem de chegada.
3. **Revisão dos contratos.** Os caminhos falados na reunião eram relativos. A leitura de `buildApp` e dos controllers levou aos exemplos de rotas completas sob `/api/v1`, aos status de CRUD do projeto e ao envelope de erro real. Escolhas de desenho como a assinatura durante rotação e o destino do replay ficaram expressamente como propostas.
4. **Conferência cruzada.** Revisei cada ID à luz da origem e acrescentei referências específicas às falas e aos arquivos. Conferi que decisões fechadas nos ADRs, questões no RFC e cenários de aceite no PRD e no FDD descrevem a mesma fase.

## Como navegar a entrega

1. [PRD](docs/PRD.md) para o problema dos clientes, escopo, objetivo de latência e critérios de aceitação.
2. [RFC](docs/RFC.md) para a arquitetura proposta, as alternativas descartadas e as questões de revisão.
3. [ADRs](docs/adrs/) para consultar as seis decisões individuais e suas consequências.
4. [FDD](docs/FDD.md) para os fluxos de implementação, os contratos HTTP e as integrações com o OMS.
5. [Tracker](docs/TRACKER.md) para localizar as evidências na [transcrição](TRANSCRICAO.md) e no código.

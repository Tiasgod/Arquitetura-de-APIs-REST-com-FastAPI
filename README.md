# Caderno Temático NotebookLM — Arquitetura de APIs REST com FastAPI

Repositório feito para o desafio de projeto da DIO sobre uso de IA como ferramenta de aprendizagem ativa.

Documentei aqui como usei o NotebookLM pra estudar a arquitetura de APIs REST em Python com FastAPI, tema que escolhi porque tem tudo a ver com um projeto pessoal que estou desenvolvendo no momento.

---

## Contexto e Objetivos

Assunto escolhido: arquitetura de APIs REST com FastAPI — chamadas assíncronas, schemas com Pydantic, ORM com SQLAlchemy e separação de responsabilidades em camadas.

Escolhi esse tema porque já estava desenvolvendo uma API RESTful com FastAPI e queria parar pra entender de verdade a arquitetura por trás do framework, não só fazer funcionar sem saber o porquê das decisões.

Objetivos de estudo:
- Entender quando o `async`/`await` no FastAPI realmente traz ganho de performance e quando não faz diferença nenhuma.
- Diferenciar o papel dos schemas Pydantic (validação/serialização) dos models SQLAlchemy (persistência).
- Organizar mentalmente uma arquitetura em camadas (router, service, repository, model) e entender as vantagens de separar assim.
- Sair com um material de consulta rápida pra usar em projetos futuros, sem precisar reler documentação inteira de novo.

---

## Curadoria de Fontes

Fontes abertas que carreguei no NotebookLM:

1. FastAPI — Documentação Oficial: https://fastapi.tiangolo.com/
2. FastAPI — Concurrency and async/await: https://fastapi.tiangolo.com/async/
3. Pydantic — Documentação Oficial (Concepts): https://docs.pydantic.dev/latest/concepts/models/
4. SQLAlchemy — ORM Tutorial (Documentação Oficial): https://docs.sqlalchemy.org/en/20/orm/quickstart.html
5. Real Python — "Build a REST API with FastAPI": https://realpython.com/fastapi-python-web-apis/

Todas são de acesso aberto e entraram no NotebookLM como fontes de texto/URL.

---

## Engenharia de Prompts e Cicatrizes

### Prompt 1 — Visão geral
Perguntei: "Com base nas fontes, explique de forma simples a diferença entre um schema Pydantic e um model SQLAlchemy no contexto de uma API FastAPI."

A resposta veio boa no geral, mas misturou um pouco os conceitos de serialização e persistência, ficou meio confuso de acompanhar.

Ajustei pedindo formato de tabela com 3 colunas: responsabilidade, quando é usado, exemplo de código. Resolveu — a resposta ficou bem mais clara.

### Prompt 2 — Aprofundamento técnico
Perguntei: "Segundo as fontes, quando realmente vale a pena declarar uma rota como async def no FastAPI, e quando isso pode até prejudicar a performance?"

Primeira resposta foi genérica demais, tipo "use async sempre que possível", sem citar nada específico da fonte sobre concorrência.

Pedi pra citar direto a fonte de concurrency e trazer o exemplo prático que ela usa. Aí sim veio uma resposta mais precisa, falando sobre I/O-bound vs CPU-bound.

### Prompt 3 — Arquitetura em camadas
Perguntei: "Crie um resumo estruturado explicando como organizar um projeto FastAPI em camadas (router, service, repository, model), citando as fontes usadas."

Aqui esbarrei numa dificuldade real: as fontes oficiais não tratam diretamente de "arquitetura em camadas" porque isso é mais prática de mercado do que algo documentado na doc oficial. O NotebookLM avisou que não tinha base suficiente nas fontes pra responder isso com segurança.

Foi um bom aprendizado — o NotebookLM não inventa fora do que foi carregado, o que é ótimo pra confiabilidade, mas significa que preciso incluir fontes complementares (tipo o artigo da Real Python) quando o assunto é mais prático do que teórico.

### Principais dificuldades no processo
Perguntas muito abertas voltavam com respostas genéricas — só melhorou quando comecei a pedir formato específico (tabela, bullet points, exemplo de código). Perguntas sobre prática de mercado precisaram de fonte extra além da doc oficial. E pedir exemplo de código junto com a explicação rendeu respostas bem mais úteis do que só teoria.

---

## Miniguia de Estudo

### Resumos

**Concorrência assíncrona no FastAPI.** O FastAPI é construído sobre o Starlette e aceita rotas síncronas e assíncronas. Rotas async def só trazem ganho real quando fazem operação I/O-bound — chamada de rede, banco assíncrono, requisição externa — usando bibliotecas compatíveis com await. Se dentro de uma rota async você chama código bloqueante, pode travar o event loop e piorar a performance em vez de melhorar.

**Pydantic.** Define schemas (classes baseadas em BaseModel) que validam automaticamente o que chega na API e formatam o que sai. Garante tipagem forte, mensagens de erro claras e converte tipo quando dá.

**SQLAlchemy.** É o ORM que mapeia classes Python pra tabelas do banco. Enquanto o schema Pydantic vive só na camada da API, o model SQLAlchemy representa o que de fato está persistido.

**Separação de responsabilidades.** Uma organização comum divide o projeto em router (define os endpoints), service (regra de negócio), repository (acesso a dados) e models/schemas (estrutura de dados). Facilita teste, manutenção e evolução do código com o tempo.

### Glossário

| Termo | Definição |
|---|---|
| FastAPI | Framework Python para construir APIs, baseado em Starlette e Pydantic, com suporte nativo a async. |
| Pydantic | Biblioteca de validação e serialização de dados baseada em type hints do Python. |
| SQLAlchemy | ORM Python que mapeia objetos a tabelas de banco relacional. |
| Async/Await | Sintaxe do Python pra escrever código assíncrono, útil em operações de I/O. |
| I/O-bound | Operação limitada pela espera de entrada/saída (rede, disco, banco), não pelo processamento da CPU. |
| Schema | Estrutura de dados usada pra validar e serializar requisições e respostas de uma API. |
| ORM | Camada que traduz objetos do código pra registros de um banco relacional. |
| Router | Componente do FastAPI responsável por agrupar e definir os endpoints. |
| Middleware | Camada intermediária que processa requisição/resposta antes ou depois das rotas, como autenticação ou log. |

### Prompts reutilizáveis

1. "Com base nas fontes, explique [conceito X] em formato de tabela comparativa, incluindo quando usar e um exemplo de código."
2. "Segundo as fontes, quando o uso de [técnica X] é recomendado e quando pode ser prejudicial? Cite a fonte específica."
3. "Crie um resumo estruturado sobre [tópico X], indicando se a informação vem das fontes carregadas ou se é uma prática de mercado não documentada nelas."
4. "Gere 5 perguntas de revisão sobre [tópico X] com base nas fontes, sem me dar a resposta ainda."
5. "Compare [conceito A] e [conceito B] destacando responsabilidade, camada da arquitetura e um exemplo prático de código pra cada um."

---

## Conclusão

O NotebookLM funciona melhor quando as perguntas são específicas, pedem formato estruturado e pedem citação da fonte. Isso evita respostas genéricas e mantém o aprendizado ancorado no material real, em vez de depender só do que a IA "acha" que sabe sobre o assunto.

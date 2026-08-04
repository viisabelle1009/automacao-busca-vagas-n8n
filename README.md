# Automação de Busca de Vagas com n8n

Estou desenvolvendo um projeto pessoal utilizando **n8n**. A ideia surgiu durante minha procura por oportunidades de emprego, quando percebi que precisava acessar diversos sites todos os dias. Foi então que pensei em automatizar esse processo para facilitar a busca por vagas.
Além de resolver um problema do dia a dia, o projeto também está sendo uma forma de praticar integrações entre APIs, manipulação de dados e automações utilizando o n8n.

---

# Objetivo

Automatizar um processo que era totalmente manual:

- Buscar vagas em diferentes plataformas;
- Reunir todas em um único fluxo;
- Filtrar oportunidades relevantes;
- Classificar automaticamente cada vaga;
- Remover vagas repetidas;
- Salvar os resultados para acompanhamento.

---

# Evolução do projeto

## Versão 1

A primeira versão foi criada para validar a ideia. Apesar de funcionar, ela apresentou algumas limitações durante os testes.

O workflow consulta a **API da Adzuna** em cinco categorias diferentes:

- Estágio em TI
- TI Geral
- TI Hospitalar
- Administrativo Hospitalar
- Administrativo Geral

Depois disso, transforma os resultados em itens individuais, identifica a categoria de cada vaga, aplica filtros por palavras-chave e envia um resumo por e-mail.

### Fluxo

```text
Schedule Trigger
        ↓
5 consultas na API da Adzuna
        ↓
Split Out
        ↓
Set (Categoria)
        ↓
Filter
        ↓
Aggregate
        ↓
Envio por e-mail
```

### Principais problemas encontrados

- Dependência de apenas uma fonte de vagas;
- Envio de múltiplos e-mails por causa do Aggregate;
- Alguns filtros removiam vagas que ainda eram interessantes;
- Ausência de deduplicação;
- Classificação totalmente baseada em regras.

Esses problemas motivaram o desenvolvimento da segunda versão.

---

## Versão 2

A segunda versão representa uma reformulação da arquitetura do projeto.

Em vez de utilizar apenas uma API, o workflow consulta **três serviços diferentes simultaneamente**, padroniza os dados recebidos, realiza a deduplicação das vagas e prepara cada registro para uma análise utilizando Inteligência Artificial.

### Fluxo

```text
Schedule Trigger
        ↓
Adzuna
JSearch
Jooble
        ↓
Split Out
        ↓
Padronização dos campos
        ↓
Merge
        ↓
Deduplicação
        ↓
Filtros por categoria
        ↓
Agente IA (Google Gemini)
        ↓
Google Sheets
```

Após a consolidação, as vagas passam por filtros específicos de categoria e seguem para um agente de IA.
O agente recebe informações da vaga juntamente com o currículo utilizado como referência e retorna uma decisão indicando se aquela oportunidade faz sentido ou não, além de justificar a resposta.
As vagas são registradas automaticamente no Google Sheets como **Aprovadas** ou **Reprovadas**, permitindo acompanhar as decisões da IA e identificar possíveis descartes incorretos de vagas relevantes.

---

# Tecnologias utilizadas

- n8n
- Docker
- Adzuna API
- JSearch (RapidAPI)
- Jooble API
- Google Gemini
- Google Sheets
- HTTP Requests
- JSON

---

# O que aprendi durante o projeto

- Integração de múltiplas APIs REST;
- Manipulação de respostas JSON diferentes;
- Normalização de dados;
- Execução paralela de workflows;
- Utilização de Merge em cascata;
- Deduplicação de registros;
- Criação de filtros utilizando expressões e Regex;
- Integração com serviços Google;
- Automação utilizando Docker;
- Organização de workflows maiores no n8n.

Também aprendi que integrar diferentes APIs exige uma etapa de padronização dos dados antes que eles possam ser processados em conjunto.

---

# Situação atual

O projeto ainda está em desenvolvimento.

Os próximos passos são:

- Melhorar a deduplicação entre diferentes fontes;
- Finalizar a autenticação do Google Gemini;
- Padronizar completamente os campos retornados pelas APIs;
- Finalizar os testes completos do fluxo;
- Gerar um ranking das vagas utilizando IA;
- Criar um painel para acompanhamento das oportunidades;
- Adicionar novas fontes de vagas;
- Melhorar o tratamento de erros e logs do workflow.

---

# Considerações finais

Este está sendo meu primeiro projeto utilizando o n8n.
Ao longo do desenvolvimento, ele evoluiu de uma automação simples baseada em uma única API para uma arquitetura que integra múltiplas fontes de dados, tratamento de informações e apoio de Inteligência Artificial.
Estou aprendendo bastante durante esse processo. Apesar de o n8n ser uma plataforma low-code e facilitar muito o desenvolvimento, percebi que ele exige lógica, organização e entendimento das integrações para construir workflows maiores.
A automação não substitui a candidatura manual às vagas, mas confesso que ver a integração funcionando na prática é sensacional. Em breve trago atualizações!
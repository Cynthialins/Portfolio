# Projeto de BI — Análise de Atendimentos SAC

Dashboard desenvolvido no **Microsoft Power BI Desktop** para analisar o histórico de atendimentos de um Serviço de Atendimento ao Cliente (SAC), identificando padrões de demanda, problemas recorrentes, tempo de atendimento, cancelamentos e características dos usuários.

Este é um projeto de estudo baseado em uma aula prática da **Hashtag Treinamentos**, utilizada como ponto de partida para a construção do relatório. A partir dessa referência, foram realizadas adaptações, análises complementares e melhorias com o objetivo de ampliar o conhecimento e explorar outros recursos do Power BI.

---

## Visualizações do Dashboard

### 1. Visão Geral do SAC

![Visão Geral do SAC](Imagens/01-visao-geral.png)

### 2. Perfil dos Usuários

![Perfil dos Usuários](Imagens/02-perfil-usuarios.png)

### 3. Problemas por Faixa Etária

![Problemas por Faixa Etária](Imagens/03-problemas-faixa-etaria.png)

### 4. Análise por Sexo

![Análise por Sexo](Imagens/04-analise-sexo.png)

---

## 1. Referência didática e créditos

O desenvolvimento inicial foi baseado na aula:

**Curso Básico de Power BI 2026 — Hashtag Treinamentos**

- **Vídeo:** [Curso Básico de Power BI 2026](https://www.youtube.com/watch?v=7cUrsltJbEI)
- **Professor:** Alon Pinheiro.
- **Data de publicação do vídeo:** 12/01/2026.
- **Página do curso de Power BI:** [Power BI — Hashtag Treinamentos](https://www.hashtagtreinamentos.com/curso-power-bi)
- **Site da instituição:** [Hashtag Treinamentos](https://www.hashtagtreinamentos.com/)

A aula apresenta o desenvolvimento de um dashboard de atendimento ao cliente, partindo da importação e preparação dos dados até a construção de indicadores, gráficos e filtros interativos.

A base de dados e os materiais didáticos utilizados como referência foram disponibilizados na descrição do vídeo.

**Crédito:** a estrutura inicial do exercício, a proposta do dashboard e os materiais originais pertencem à Hashtag Treinamentos e ao respectivo instrutor. Este projeto é uma adaptação educacional, com alterações e análises adicionais, e não uma criação integralmente independente da referência.

---

## 2. O que foi desenvolvido com base na aula

A primeira etapa do projeto acompanhou os conceitos e procedimentos apresentados no vídeo.

### Importação e tratamento dos dados

Importação das tabelas disponibilizadas em Excel e utilização do Power Query para preparar os dados antes de carregá-los no modelo.

Foram trabalhados conceitos como:

- Importação de tabelas do Excel.
- Limpeza e organização das informações.
- Remoção de linhas, colunas e informações desnecessárias.
- Ajustes de nomes e tipos de dados.
- Criação de colunas para calcular o tempo de atendimento em minutos.
- Cálculo do intervalo entre a abertura do chamado e a resposta.

### Modelagem e relacionamentos

Construção de relacionamentos entre a tabela principal de ocorrências e as tabelas auxiliares de usuários, atendentes e problemas.

O exercício apresenta os conceitos de tabela fato e tabelas dimensão, fundamentais para organizar os dados no Power BI.

### Indicadores e medidas DAX

Criação de medidas para calcular indicadores operacionais, incluindo:

- Total de atendimentos.
- Quantidade de chamados cancelados.
- Percentual de cancelamentos.
- Tempo médio de retorno em dias.
- Tempo médio de atendimento em minutos.
- Média diária de chamados.

### Visualizações e dashboard

Construção de indicadores e gráficos apropriados para cada tipo de análise:

- Cartões de indicadores (KPIs).
- Gráfico de velocímetro para percentual de cancelamentos.
- Gráficos de colunas e área para análises temporais.
- Gráficos de barras para rankings de problemas e atendentes.
- Filtros Top N.
- Interações entre gráficos e indicadores.
- Formatação visual, cores e organização das informações.

---

## 3. Minhas contribuições e melhorias no projeto

Após desenvolver a estrutura apresentada na aula, ampliei e ajustei o relatório para aprofundar as análises e explorar outros recursos do Power BI.

As melhorias foram realizadas gradualmente, com o objetivo de compreender melhor a ferramenta e tornar o projeto mais completo.

### 3.1. Organização e ampliação das análises

O relatório foi organizado em quatro páginas, facilitando a leitura e a exploração dos dados por assunto:

| Página | Objetivo |
|---|---|
| Visão Geral do SAC | Apresentar os principais indicadores e a evolução dos atendimentos. |
| Perfil dos Usuários | Analisar as faixas etárias, os atendimentos e os cancelamentos. |
| Problemas por Faixa Etária | Comparar os problemas mais recorrentes entre os grupos etários. |
| Análise por Sexo | Comparar o volume de chamados e o perfil dos usuários por sexo. |

### 3.2. Criação da dimensão calendário

Acrescentei uma tabela chamada `dCalendario`, criada com DAX, para organizar as análises temporais.

A tabela possui campos como:

- Data.
- Ano.
- Ano-Mês.
- Mês e mês abreviado.
- Trimestre.
- Dia.
- Dia da semana.
- Ordem do dia da semana.

Também configurei os relacionamentos com as datas da tabela `fOcorrencias`:

- Relacionamento ativo com a data de abertura do chamado.
- Relacionamento inativo com a data de resposta.

Essa melhoria permitiu utilizar o campo Ano-Mês para apresentar os gráficos em ordem cronológica e analisar a evolução dos indicadores mensalmente.

### 3.3. Análise do perfil dos usuários

Ampliei a análise demográfica com indicadores e visualizações para comparar:

- Quantidade de usuários únicos.
- Volume de chamados por faixa etária.
- Chamados cancelados por faixa etária.
- Percentual de cancelamentos em cada grupo.
- Problemas mais recorrentes em cada faixa etária.

Também utilizei uma segmentação de dados para permitir a seleção de uma faixa etária e a atualização dos indicadores e gráficos relacionados.

### 3.4. Comparação dos problemas por faixa etária

Desenvolvi uma comparação dos cinco problemas mais recorrentes em cada grupo:

- Até 29 anos.
- 30 a 39 anos.
- 40 anos ou mais.

Acrescentei textos de principais insights para destacar os resultados mais relevantes da comparação.

Também ajustei as interações entre os gráficos para utilizar o realce das categorias selecionadas, preservando a visualização dos rankings de cada faixa etária.

### 3.5. Análise por sexo dos usuários

Ampliei a análise para comparar o perfil dos usuários masculinos e femininos, incluindo:

- Usuários únicos por sexo.
- Distribuição dos chamados por sexo.
- Percentual de participação de cada grupo.
- Quantidade de chamados por usuário.

### 3.6. Novas medidas DAX e indicadores dinâmicos

Acrescentei medidas para aprofundar as análises do perfil dos usuários:

- `Usuários Únicos`
- `Usuários Masculinos`
- `Usuárias Femininas`
- `% Usuários Masculinos`
- `% Usuárias Femininas`
- `Chamados por Usuário`

Também utilizei a função `COALESCE` nas medidas de quantidade por sexo, para apresentar zero quando não existem registros daquela categoria no filtro selecionado, evitando que os cartões exibam valores em branco.

Com isso, os cartões passaram a responder dinamicamente às seleções feitas nos gráficos.

### 3.7. Testes de interação e validação

Realizei testes manuais para verificar o comportamento dos indicadores e gráficos ao selecionar:

- Períodos específicos.
- Faixas etárias.
- Problemas.
- Atendentes.
- Categorias de sexo.

Os testes permitiram conferir se os relacionamentos e as medidas estavam respondendo corretamente aos filtros aplicados.

### 3.8. Análise temporal mensal

Ampliei as visualizações temporais, substituindo a apresentação diária por uma visão mensal nos gráficos de:

- Evolução mensal de atendimentos.
- Tempo médio mensal de atendimento.

Essa alteração facilitou a comparação dos resultados ao longo do período analisado, permitindo observar oscilações no volume de chamados e no tempo médio de atendimento.

---

## 4. Modelagem de dados

O projeto utiliza um modelo em estrela (*Star Schema*), com uma tabela fato central e quatro tabelas dimensão.

| Tabela | Tipo | Descrição |
|---|---|---|
| `fOcorrencias` | Fato | Registros dos atendimentos do SAC. |
| `dUsuario` | Dimensão | Informações cadastrais dos usuários. |
| `dSuporte` | Dimensão | Informações dos atendentes. |
| `dProblema` | Dimensão | Cadastro dos tipos de problemas. |
| `dCalendario` | Dimensão | Datas e atributos para análises temporais. |

As dimensões se relacionam à tabela fato por relacionamentos de um para muitos.

A tabela calendário possui dois relacionamentos com a tabela fato, permitindo trabalhar separadamente com a data de abertura e a data de resposta dos chamados.

---

## 5. Indicadores analisados

Entre os principais indicadores do relatório estão:

| Indicador | Resultado geral |
|---|---:|
| Total de atendimentos | 11.999 |
| Usuários únicos | 434 |
| Chamados cancelados | 2.323 |
| Percentual de cancelamentos | 19,36% |
| Tempo médio de retorno | 2,26 dias |
| Tempo médio de atendimento | 5,63 minutos |
| Média diária de chamados | 10,96 |
| Chamados por usuário | 27,65 |

Os resultados são recalculados conforme os filtros e as seleções realizadas no relatório.

---

## 6. Principais análises e resultados

### Visão geral

A base apresenta 11.999 atendimentos registrados entre janeiro de 2023 e dezembro de 2025.

Do total:

- 72,87% foram encerrados.
- 19,36% foram cancelados.
- 7,78% estavam aguardando resposta do usuário.

### Perfil dos usuários

Foram identificados 434 usuários únicos com pelo menos um atendimento:

- 233 usuários masculinos.
- 201 usuárias femininas.

Os usuários masculinos representam 53,69% do público, enquanto as usuárias femininas representam 46,31%.

Apesar do maior volume total de chamados entre os homens, as mulheres apresentaram uma média ligeiramente maior de atendimentos por usuária: aproximadamente 28,0, contra 27,3 entre os homens.

### Faixa etária

A faixa de 30 a 39 anos concentrou o maior volume de atendimentos, com 5.625 ocorrências, correspondendo a aproximadamente 46,88% do total.

O percentual de cancelamentos foi:

- Até 29 anos: 19,06%.
- 30 a 39 anos: 19,27%.
- 40 anos ou mais: 20,02%.

### Problemas recorrentes

Entre os problemas mais recorrentes estão:

- Recursos não disponíveis.
- Emitir certificado.
- Conexão lenta.
- Dúvidas/Outros.
- Página indisponível.
- Tempo de resposta.

A análise por faixa etária permite observar diferenças na ordem e no volume dos problemas mais frequentes em cada grupo.

---

## 7. Ferramentas e tecnologias utilizadas

- **Microsoft Power BI Desktop:** construção do modelo, medidas, indicadores e dashboards.
- **Power Query:** importação, limpeza e transformação dos dados.
- **DAX (Data Analysis Expressions):** criação de medidas e cálculos.
- **Microsoft Excel:** base de dados utilizada no exercício.
- **Git e GitHub:** versionamento e documentação do projeto.

---

## 8. Aprendizados

Este projeto foi desenvolvido como parte do meu processo de aprendizado em Business Intelligence e análise de dados.

Durante a construção, pratiquei:

- Importação e transformação de dados.
- Organização de tabelas fato e dimensão.
- Criação e interpretação de relacionamentos.
- Desenvolvimento de medidas DAX.
- Construção de indicadores e gráficos.
- Utilização de filtros e segmentações.
- Análise de dados por período, perfil e categoria.
- Validação de resultados e comportamento dos visuais.
- Organização e apresentação de informações em dashboards.

Além de acompanhar a aula de referência, procurei entender os cálculos, testar as funcionalidades e acrescentar análises que ampliassem o objetivo inicial do relatório.

---

## 9. Observações sobre os dados e a interpretação

Este projeto tem finalidade educacional e utiliza a base de atendimentos disponibilizada como material de apoio da aula.

A matriz de problemas por faixa etária apresenta os oito problemas mais recorrentes. Por isso, seu total não representa 100% dos atendimentos: ela exibe somente as categorias selecionadas pelo filtro Top N.

Os textos da seção **Principais Insights** foram escritos manualmente e representam interpretações da visão geral dos dados. Eles não são textos dinâmicos vinculados aos filtros.

A faixa etária é considerada no contexto do chamado, e não necessariamente como a idade atual do usuário.

---

## 10. Créditos e direitos de uso

Os conceitos, a estrutura inicial do exercício, a base de referência e os materiais didáticos são creditados à **Hashtag Treinamentos** e ao professor **Alon Pinheiro**, conforme a aula e as referências indicadas neste README.

O projeto foi ampliado e adaptado para fins de estudo e portfólio.

A disponibilização da base original, dos materiais do curso e de arquivos que incorporem esses conteúdos, incluindo o arquivo `.pbix`, deve respeitar as condições de uso e redistribuição definidas pelos respectivos responsáveis. A publicação desses arquivos será feita somente após a confirmação de que sua redistribuição é permitida.

---

**Projeto desenvolvido para fins de estudo em Business Intelligence.**
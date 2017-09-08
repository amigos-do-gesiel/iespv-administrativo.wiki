# Plano de Gerenciamento de Qualidade

## Histórico de Versões

|    Data    |  Versão |        Descrição       |        Autor(es)          |
|:----------:|:-------:|:----------------------:|:-----------------------:|
|24 de agosto de 2017| 0.1| Criação do documento, definição e elaboração do GQM| Marco Kuroiva|
|24 de agosto de 2017  | 0.2 | Ferramentas de qualidade, revisão do plano GQM | Caio Nunes |
|25 de agosto de 2017 | 0.3 | Refinamento das métricas determinadas | Caio Nunes |
|04 de setembro de 2017| 0.4 |Introdução ao GQM e correçoes de ferramentas|Ulysses Lara|
|08 de setembro de 2017| 0.5 | Correções indicadas pelo monitor | Anderson Silva | 
## Introdução

Este documento visa o planejamento de aplicação de técnicas de medição para a garantia da qualidade do produto final. Para realização de medições efetivas dentro do contexto de software, a seleção das métricas, forma de coleta e ferramentas são parte fundamental. Diante disso, a equipe de Desenho de Software optou por utilizar o GQM (Goal-Question-Metric) como abordagem.

## GQM

A abordagem empregada no GQM tem a finalidade de medir para melhorar, onde ele se propõe a definir objetivos para o projeto e quebra-los em questões e por último chegar a parte menos abstraída das métricas a serem coletadas.  Quando executado de maneira correta o GQM da ao projeto uma visão geral dos embargos no caminho dos objetivos do seu projeto.

Para a definição e seleção das métricas, a abordagem GQM (Goal-Question-Metric) propõe um modelo de medição com três níveis:
* Nível Conceitual (Goal - Objetivo): Define-se um objetivo à um objeto, que pode ser um produto, processo ou recurso.
* Nível Operacional (Question - Pergunta): De cada objetivo, derivam-se questões, que tentam caracterizar o objetivo a partir de determinado ponto de vista.
* Nível Quantitativo (Metric - Métrica): As métricas sao definidas com o objetivo de responder às perguntas.
Estes níveis se organizam de forma hierárquica e cada ítem de um nível é capaz de gerar um ou vários ítens do nível abaixo. Observe a representação da hierarquia na figura 1.

![image.jpg](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/plan.jpeg)

Figura 1: Estrutura hierárquica do GQM. FONTE: BASILI, 1994, p. 529.

## Goal (Objetivos)
G1 - Garantir a qualidade do código

| | |
|:----------:|:-------:|
|Analisar|o código desenvolvido|
|Com o propósito de|avaliar e corrigir|
|Com respeito a|qualidade do código|
|Sob o ponto de vista de| desenvolvedor|
|No contexto de|da disciplina de Desenho de Software|

## Questões

Q1 - O código está manutenível?

## Métricas

| Métrica             | M1 - Complexidade Ciclomática  |
|--------------------------|-----------------------------------------------------------------------------------|
| Objetivo da Medição | Avaliar a qualidade e manutenibilidade do código.  |
| Descrição           |  A complexidade ciclomática contempla o número de caminhos possíveis dentro de um sistema, que pode ser representado por um grafo, onde cada nó representa um bloco de código e cada aresta, um caminho diferente. |
| Fórmula             | V(G) = e - n + p Onde ‘V(G)' é a complexidade ciclomática, ‘n’, o número de vértices; ‘e’, de arestas; e ‘p’, de componentes conectados. |
| Escala da Medição   | Racional  |
| Coleta              | A coleta será elaborada por meio da ferramenta _Codepaths_  |
| Procedimentos       | Coleta da métrica através da ferramenta presente na integração contínua, analisando commits que ultrapassem  o limite determinado e caso não haja motivo que justifique a alta complexidade, bloquear commit, que deve ser implementado apenas quando refatorado. |
| Análise             | Nível aceitável - 0 a 25; Refatoração de método - 26 a 60; Muito complexa (perigo) - 61 e acima   |
| Ação                | Realizar uma refatoração dos métodos com alta complexidade. |

| Métrica             | M2 - Duplicidade do Código  |
|--------------------------|-----------------------------------------------------------------------------------|
| Objetivo da Medição |  Garantir reaproveitamento de código, tornando a modularização mais efetiva. |
| Descrição           |  Blocos de código semelhantes ou idênticos que poderiam ter sido ser reaproveitados. |
| Fórmula             | ---  |
| Escala da Medição   | Racional  |
| Coleta              | A coleta será efetuada através da ferramenta _PyFlakes_  |
| Procedimentos       | Coleta da métrica através da ferramenta presente na integração contínua.  |
| Análise             | Índices abaixo de 25 são considerados ideais. |
| Ação                | Realizar uma refatoração visando o reaproveitamento de blocos código. |

| Métrica             | M3 - Folha de estilo |
|--------------------------|-----------------------------------------------------------------------------------|
| Objetivo da Medição | Garantir uma padronização estética do código, clareza e boas práticas da programação.  |
| Descrição           | Trata-se de um conjunto de regras baseados na linguagem e boas práticas da comunidade.|
| Fórmula             | --- |
| Escala da Medição   |  Racional |
| Coleta              | A coleta será efetuada através da folha de estilo padrão do python: _Pep8_.  |
| Procedimentos       | Coleta da métrica através da folha de estilo presente na integração contínua, impedindo commits que não respeitem a mesma.  |
| Análise             |A ferramenta irá apontar trechos do código onde regras da folha de estilo forem violadas, não será aceito código fora do padrão, o commit só será incorporado e implementado apos refatoração.|
| Ação                | Refatorar as linhas apontadas pela ferramenta.  |

| Métrica             | M4 - Média de linhas por método |
|--------------------------|-----------------------------------------------------------------------------------|
| Objetivo da Medição | Garantir que os atomicidade dos métodos, deixando-o mais claro, manutenível e deixando o código mais bem modularizado.|
| Descrição           | Trata-se de uma média entre o número de linhas e o número de métodos. |
| Fórmula             |  M = linhas de código/ número de métodos |
| Escala da Medição   | Racional  |
| Coleta              | A coleta será efetuada através da ferramenta PyFlakes.  |
| Procedimentos       | Coleta da métrica através da ferramente presente na integração contínua.  |
| Análise             | A ferramenta irá apontar trechos de código onde os métodos ultrapassam a média de linhas sugeridas, até 15 linhas bom, até 20 linhas aceitável.  |
| Ação                | Refatorar o método com um grande número de linhas em dois ou mais, com um número menor de métodos e com menos tarefas. |

| Métrica             | M5 - Cobertura de testes  |
|--------------------------|-----------------------------------------------------------------------------------|
| Objetivo da Medição | Avaliar a qualidade do software e detectar erros no desenvolvimento.  |
| Descrição           | Verifica a porção do código que passou por testes unitários  |
| Fórmula             |  C = total de linhas/linhas testadas |
| Escala da Medição   | Racional  |
| Coleta              | A coleta será efetuada através da ferramenta _PyTest_  |
| Procedimentos       | Coleta da métrica através da ferramente presente na integração contínua, impedindo commits que não estejam devidamente testados.  |
| Análise             | Como meta de desenvolvimento foi definido que o teste deve cobrir pelo menos 90% do código |
| Ação                | Caso a meta esteja longe de ser cumprida, alocar mais responsáveis por realizar os testes. |

## Matriz de Rastreabilidade
![image.jpg](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/rastreabilidade.jpeg)

## Ferramentas

Para análise das métricas estabelecidas no plano GQM, foram selecionadas as seguintes ferramentas:
* pytest, pytest-cov, pytest-django: Ferramenta da linguagem de programação python utilizada para criação de testes unitários.
* flake8: Folha de estilo padrão da linguagem python, para avaliação das boas práticas de programação da mesma.
* PyFlakes: Ferramenta para análise estática de código que detecta erros anti-patterns e erros lógicos.
* Codepaths: Ferramenta para análise de complexidade ciclomática do código.

As ferramentas serão inseridas através da integração contínua no repositório, possibilitando uma verificação completa de todas as métricas determinadas.
## Referências Bibliográficas

* PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: Project Management Institute, 2013.

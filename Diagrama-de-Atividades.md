# Diagrama de Atividades

## Histórico de Versões

|    Data    |  Versão |        Descrição       |        Autor(es)          |
|:----------:|:-------:|:----------------------:|:-----------------------:|
|30 de agosto de 2017| 0.1| Criação do documento e justificativas da elaboração| Caio Nunes|
|03 de setembro de 2017| 0.2| Adição das atividades de doação| Jeferson Alves|
|03 de setembro de 2017| 0.3 | Adição das atividades de usuários | Anderson Silva |
|03 de setembro de 2017|0.4 | Adição das atividades de dadores | Caio Nunes |

## 1. Introdução

Este documento visa detalhar, a nível micro, o fluxo de operações desempenhados pelo software desenvolvido, a fim de oferecer aos desenvolvedores uma visão clara de cada passo a ser desenvolvido/utilizado, possibilitando uma visão de baixo nível de abstração do sistema como todo.

## 2. Justificativa

O diagrama de atividades é um diagrama proposto pela _UML_ (_Unified Modeling Language_) com objetivo de ilustrar graficamente o funcionamento do software em cada uma de suas partes, de um ponto de vista funcional. É semelhante a um fluxograma, e tem o importante objetivo de refletir o que será desenvolvido, diminuindo o nível de abstração do escopo. Vale ressaltar que o diagrama foi decidida pela elaboração desse artefato com propósito de documentar o aspecto funcional do software e mostrar como as funcionalidades vão realizar os requisitos funcionais, que são os propósitos de uso deste diagrama.

## 3. Atividades

### 3.1. Atividade cadastrar doação
Atividade para criação de uma nova doação no sistema. Possui as pré-condições de que um usuário(secretário) esteja logado no sistema e atenda um doador cadastrado no sistema.
![image.jpg](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/atividades/cadastrar-doacao.jpg)

### 3.2. Atividade agendar doação
Atividade para agendar uma doação e seu recolhimento junto a um doador. Possui a pré-condição de um doador ativo no sistema.
![image.jpg](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/atividades/agendar-doacao.jpg)

### 3.3. Atividade atualizar doação
Atividade para alterar dados de uma doação para um determinado doador. Para esta atividade é necessário que a doação esteja cadastrada no banco de dados.

![image.jpg](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/atividades/atualizar-doacao.jpg)

### 3.4. Monitoramento de login
Atividade que policia acesso dos usuários. Para essa atividade é necessária que o administrador libere o acesso ao usuário.

![imagem](https://imgur.com/GCaFfeD.png)

### 3.4. Cadastro de usuários
Atividade em que um administrador cadastra um usuário.

![](https://imgur.com/VzbLtgK.png)

### 3.5. Cadastrar doador
Atividade referente ao cadastro dos doadores no sistema.

![image.jpg](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/atividades/cadastrar-doador.png)

### 3.6. Ativar doador
Atividade referente a ativação dos doadores no sistema, no contexto de serem doadores ativos no momento.

![image.jpg](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/atividades/ativar-doador.png)

### 3.7. Desativar doador
Atividade referente a desativação dos doadores no sistema, no contexto de não serem doadores ativos no momento.

![image.jpg](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/atividades/desativar-doador.png)

## Referências Bibliográficas

* PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: Project Management Institute, 2013.

* http://www.ateomomento.com.br/uml-diagrama-de-atividades/

* https://pt.wikipedia.org/wiki/Diagrama_de_atividade

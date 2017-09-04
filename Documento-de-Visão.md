#### Histórico de Versão
| Data | Versão | Descrição da alteração | Autor |
|------|--------|------------------------|-------|
|24/08/2017|0.1| Criação da estrutura e elaboração dos tópicos 1, 2 e 3 | Gesiel Freitas, Guilherme Sant’Ana |
|24/08/2017|0.2| Tópico 4 não escopo | Guilherme Sant'Ana|
|24/08/2017|0.3| Tópico 5 Entregáveis| Gesiel Freitas|
|03/09/2017|0.4| Evolução do documento| Jeferson Alves|

# 1. Introdução

## 1.1. Objetivo
<p style="text-align: center;">Este documento aborda o escopo do projeto, as necessidades do cliente e o entendimento do engenheiro de software e os demais membros da equipe, sobre o produto e o projeto. </p>

## 1.2. Visão Geral
<p style="text-align: center;">A seguir vamos explicar quem são os envolvidos no projeto, ou seja, quem é o cliente, para quem é destinado o produto e o responsável por criar e elaborar o produto. Posteriormente será abordado uma visão macro do escopo do projeto, na qual temos uma explicação mais detalhada do produto, das necessidades do cliente e dos requisitos básicos devem ser atendidos. E por último temos os entregáveis que são os itens que devem ser entregues para cliente ao final de todo o processo do projeto.</p>  

<p style="text-align: center;">O conteúdo dos itens citados acima foram adquiridos através das reuniões com o cliente e da entrevista que a equipe elaborou para o cliente responder algumas perguntas que ajudaram a esclarecer dúvidas que a equipe tinha.</p>

# 2. Posicionamento 
## 2.1. Instrução do Problema
O problema surge do cenário de uma instituição social que busca amparar, apoiar e proteger a família, a infância, a maternidade, a adolescência, e ao idoso. A instituição conta com parceiros e doadores que contribuem com dinheiro e equipamentos para sua manuteção e realização de seus serviços. A instituição enfrenta problemas com o gerenciamento financeiro e organização de doações e registros de doadores, desta forma, perde doações por falta de contato, está sugeita a furtos e tem prejuízos ao realizar suas funções.

## 2.2. Instrução de Posição do Produto
<p style="text-align: center;">
O produto a ser desenvolvido se preocupa em apoiar e auxiliar a realização das atividades já realizadas atualmente, o cadastro de doações e doadores para que um funcionário possa gerenciar, também a estatísticas de doações em dinheiro. Não faz parte do escopo do produto as atividades de gerenciamento automático dos doadores, substituição do principal meio de contato da instituição e substituição da forma como os doadores realizam suas doações.
</p>

# 3. Descrições da Parte Interessada e do Usuário
## 3.1. O Cliente

<p style="text-align: center;">O Instituto Elos de Solidariedade é um instituto que realiza muitos trabalhos beneficentes com um público muito diversificado, e para ajudar tanta gente o instituto dispõe apenas das doações de pessoas que se solidarizam pela causa pois eles não recebem  nenhuma ajuda do governo. As pessoas que ajudam o instituto são chamadas de doadores(as).</p> 

<p style="text-align: center;">Assim o cliente é o Instituto Elos de Solidariedade, que é administrado e dirigido pela Kathia com ajuda da Marina, necessita de um sistema para gerenciar as doações que atualmente é feita de forma manual, em fichas e cadernos.</p>

## 3.2. A Equipe de Projeto
<p style="text-align: center;">A equipe de projeto é composta pelos alunos da disciplina de Desenho de Software do curso de graduação em Engenharia de Software da Universidade de Brasília. A equipe de projeto será responsável por elaborar toda documentação do produto e desenvolver o mesmo. Seguindo a metodologia híbrida, a equipe deve se envolver bastante com o cliente e com os usuários para definição dos requisitos. É importante que os encontros entre a equipe e o cliente sejam semanais ou quinzenais.</p>

## 3.3. O Usuário 
<p style="text-align: center;">Os usuários do sistema são basicamente as atendentes/telefonistas, a administradora e a diretora. A ideia é que o acesso seja restrito a apenas alguns cargos do instituto, por exemplo, os motoboys não devem ter acesso ao sistema. Os cargos que possuem acesso ao sistema devem ser divididos em níveis de usuários, pois algumas informações referente as doações e aos doadores devem ser acessadas apenas por alguns cargos.</p>

### 3.3.1. Ambiente do Usuário
O usuário está imerso no ambiente do instituto, realizando atendimentos e comunicando doadores. O usuário é responsável por gerenciar o processo de doação. Para uma visualização do ambiente do usuário acesse o [rich picture](https://github.com/amigos-do-gesiel/iespv-administrativo/wiki/Rich-Picture)

# 4. Principais Necessidades da Parte Interessada ou do Usuário

<p style="text-align: center;">Atualmente o Instituto Elos de Solidariedade é mantido por doações de pessoas que se solidarizam pela causa, ou seja,  dinheiro que entra no instituto vem das doações dessas pessoas. Os doadores são cadastrados em fichas e suas doações são registradas em recibos e cadernos, tudo isso de forma manual. Dentro desse contexto existem três problemas principais.</p> 

## 4.1. Armazenamento 

<p style="text-align: center;">Como o registro é todo feito em papel, a qualquer momento o instituto pode perder o cadastro dos doadores e os registros das doações.</p>

## 4.2. Tempo

<p style="text-align: center;">A quantidade de tempo dedicada para preencher as fichas e os registros das doações gira em torno de uma a duas horas por dia, o que é bastante desgastante para os funcionários pois se trata de uma atividade repetitiva e manual.</p>

## 4.3. Segurança

<p style="text-align: center;">Como o cadastro com os dados dos doadores é guardado apenas em fichas, existe a necessidade de uma maior segurança no armazenamento dos dados. Em episódios anteriores, informações foram roubadas por pessoas má intencionadas que, no atual modelo de gerenciamento de doações do instituto, possuem acesso às fichas dos doadores, ou seja, a todas as informações dos mesmos.</p>

O [Diagrama de Causa-Efeito](https://github.com/amigos-do-gesiel/iespv-administrativo/wiki/Diagrama-de-Causa-Efeito)  mostra de que forma os diferentes subsistemas contribuem para o problema analisado. Os vários subsistemas são conectados por um linha central, que por sua vez é conectada a um problema central. ( Ranstrad, H.;Ziaeenia,M., 2013 ).

# 5. Visão Geral do Produto

<p style="text-align: center;">Para resolver os problemas listados acima a solução mais adequada é um site que faça a gestão das doações e dos doadores. O administrador cadastra os doadores nos site, e suas respectivas doações, assim todos os dados são digitalizados e salvos na nuvem*.</p>

## 5.1 Benefícios

<p style="text-align: center;">Com os dados salvos na nuvem*, não existe mais a necessidade de preencher fichas e recibos dos doadores e das doações, o que diminui muito a chance do instituto perder os dados. Nesse sistema de cadastro só é preciso cadastrar os doadores e as doações uma única vez, já que  site fica responsável por informar quando aquele doador vai realizar a doação dele.</p>

<p style="text-align: center;">Após cadastrar todos os doadores e as doações, os funcionários ficam responsáveis apenas por confirmar ou cancelar as doações do dia seguinte, e reagendar alguma doação. O sistema também fica responsável por gerar os recibos das doações e a folha com o valor de todas as doações daquele dia, essa folha é destinada à contabilidade.  Com isso o instituto não precisa perder várias horas todos os dias para organizar as doações.</p>

<p style="text-align: center;">Os funcionários são os únicos autorizados a acessar o sistema, logo somente eles podem visualizar os dados dos doadores. Para que os dados não sejam roubados, cada cargo do instituto poderá acessar determinados dados dos doadores, ou seja, de acordo com o nível de usuário é possível visualizar determinado dado, isso resolve o problema da segurança, pois dificulta muito que os dados sejam ser roubados do sistema.</p>

# 6. Recursos do Produto

<p style="text-align: center;">Os recursos são serviços prestados pelos sistema  que atingem os interesses de algum stakeholder, ficam entre as necessidades dos usuários e o desenho do sistema.</p>

| **Nº** | **Nome** | **Descrição** |
|--------|----------|---------------|
| 1 | Gerenciar dados dos doadores| Possibilita que os dados dos doadores sejam gerenciados de forma mais produtiva e organizada. |
| 2 | Gerenciar acesso dos usuários|Possibilita controle dos acessos dos usuários no sistema com o intuito de evitar acessos não permitidos. |
| 3 | Gerenciar doações| Possibilita que haja um controle no processo de captação de recursos, que são através das doações.|
| 4 | Gerenciar receita| Possibilita o controle de gerência das receitas, e do exercício contábil.|

## 6.1 Especificações Gerais
<p style="text-align: center;">O sistema será hospedado num servidor online, na forma de uma aplicação web (site).</p>

<p style="text-align: center;">O acesso ao sistema será feito por login, em dois níveis de utilização : Administrador e atendentes.</p>

<p style="text-align: center;">Para realizar acesso ao sistema, é necessário um login cadastrado e a liberação do sistema pelos perfis de administradores.</p>

<p style="text-align: center;">A utilização de um sistema na forma de site é mais adequada, devido a proibição por parte do cliente do uso de celulares no local de trabalho, e pela maior facilidade de acesso.</p>

<p style="text-align: center;">Necessário que exista uma impressora para impressão dos recibos gerados automaticamente pelo sistema.</p>

<p style="text-align: center;">Necessário que exista uma serviço de e-mail contratado próprio, para que a instituição consiga enviar e-mails para todos os doadores com uma maior facilidade.</p>

## 6.2 Entregáveis

<p style="text-align: justify;"><b>Ao final de todo o processo a equipe deve entregar:</b></p> 

* A documentação do produto, para ajudar em futuras manutenções e refatorações que o cliente deseja fazer no sistema. 
* O sistema com todas as funcionalidades descritas no item 3.3, exatamente como foi combinado com o cliente.
* Um manual com instruções de como usar o sistema, ou fazer um treinamento para ensinar o cliente como usar as funcionalidades do produto.
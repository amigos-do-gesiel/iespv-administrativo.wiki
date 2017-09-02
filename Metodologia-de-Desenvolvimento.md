### Histórico de Versão
| Data | Versão | Descrição da alteração | Autor |
|------|--------|------------------------|-------|
|20/08/2017|0.1| criação dos tópicos 1, 1.1 e seus subtopicos | Gesiel Freitas |
|22/08/2017|0.2| criação do subtopico 1.3 | Gesiel Freitas|
|22/08/2017|0.2| criação do subtopico 2 | Gesiel Freitas|
|22/08/2017|0.2| criação dos tópicos 3.1, 3.3 e 4| Gesiel Freitas|
|24/08/2017|0.2| criação do tópico 3.6.2 | Anderson Silva |
|27/09/2017|0.2.1| atualização do tópico 3.5 | Marco Kuroiva |

# 1.  Metodologias de desenvolvimento

<p style="text-align: justify;">Metodologias de desenvolvimento de software é uma maneira coerente e ordenada de se utilizar um conjunto de métodos para se desenvolver softwares, esses métodos são determinados por boas práticas adotadas em ciclos de  desenvolvimento de software.</p>
<p style="text-align: center;">Nesta sessão vamos analisar as principais características do RUP, SCRUm e XP, os quais foram utilizados para desenvolver a metodologia de desenvolvimento híbrida do software proposto para este projeto.</p>

## 1.1 - Rational Unified Process (RUP)

<p style="text-align: center;">O Rational Unified Process (RUP) é um processo da Engenharia de Software, o qual fornece uma abordagem disciplinada para distribuir tarefas e responsabilidades dentro de uma organização de desenvolvimento. Foi criado com o objetivo de garantir o desenvolvimento de software com alta qualidade, que atenda às necessidades de seus usuários finais, garantindo que os prazos e orçamentos previamente estabelecidos sejam atendidos. (fonte: IBM - Best Practices for Software Development Teams).</p>

<p style="text-align: center;">O RUP é centrado em criar e desenvolver modelos utilizando a UML (Unified Modeling Language) para documentar e produzir uma base de conhecimento comum para toda a equipe de desenvolvimento, aumentando a produtividade da equipe, fornecendo uma linguagem comum e uma visão comum de como o software deve ser desenvolvido. (fonte: IBM - Best Practices for Software Development Teams).</p>

**Principais características**
* Utiliza UML para Especificar, Modelar e Documentar Artefatos.(O.O Cunha)
* Iterativo e Incremental.(Kruchen)
* Dirigido por Casos de Usos.(O.O Cunha).
* Centrado na Arquitetura - Baseado em Componentes.(Rational Software Update).
* Focado em Tratamento de Riscos.(O.O Cunha).
* A qualidade é parte intrínseca do processo de produção.(Rational Software Update).

<p style="text-align: center;">O RUP pode ser facilmente compreendido utilizando o diagrama de baleia como mostra a imagem a seguir.</p>
	Imagem diagrama de baleia

<p style="text-align: center;">Como pode ser observado, na horizontal podem ser vistas as interações: Concepção, Elaboração, construção e transição. Já na vertical podem ser vistas as disciplinas: modelagem do negócio, requisitos, análise e projeto, implementação, testes, implantação, gerência de configuração e mudanças, gerência de projeto e por último ambiente.</p>

### 1.1.1 Fases

<p style="text-align: center;">Como já comentado anteriormente, o RUP possui quatro fases, cada uma com um objetivo diferente, porém todas com foco em gerar incrementos para o produto final de software.(Rational Software Update).</p>

#### 1.1.1.1 Fase Concepção

<p style="text-align: center;">Nesta fase define-se um caso de negócio para o sistema e limita o escopo do projeto. (fonte: IBM - Best Practices for Software Development Teams).</p>

![concepcao.jpg](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/concepcao.jpg)

**A fase de concepção tem por objetivos:*
* Definir o escopo do software:
  * Visão do Projeto.
  * Definir os critérios de aceitação do produto final.
  * O que faz parte e o que não faz parte do produto (Kruchten) .
* Descobrir os casos de uso críticos ou cenários críticos de caso de uso (Kruchten).
* Estimar por alto o custo e o cronograma de todo o projeto:
  * Estimar em detalhes os custos e cronograma da fase seguinte de Elaboração.(Kruchten).
* Levantar os potenciais riscos (Kruchten).
* Preparar o ambiente de suporte do projeto:  
  * Definir e preparar os processos e ferramentas a serem utilizados (O.O cunha).
* Definir e, eventualmente, demonstrar com protótipos ao menos um candidato de arquitetura:
  * Avaliar alternativas de projeto.
  * Que componentes fazer, comprar ou reusar? (Kruchten).

#### 1.1.1.2 Fase Elaboração

<p style="text-align: center;">A fase de Elaboração é a segunda fase a ser executada no RUP e tem por finalidade: Analisar o domínio do problema, definir a arquitetura e desenvolver o plano do projeto e eliminar os riscos. (fonte: IBM - Best Practices for Software Development Teams).</p>

![concepcao.jpg](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/elaboracao.jpg)

**A fase de Elaboração tem por objetivos:**
* Capturar a maioria dos requisitos.
* Construir a arquitetura do sistema
  * Na forma de um executável (arquitetura executável)
  * Que demonstre a capacidade de esta arquitetura acomodar o resto do sistema.
* Produzir protótipos evolucionários ou descartáveis que eliminam riscos de
  * Requisitos ou projeto
  * Reusabilidade de componentes
  * Viabilidade técnica (Kruchten).

#### 1.1.1.3 Fase Construção

<p style="text-align: center;">Durante a fase de construção, é desenvolvido e testado todos os recursos do sistema restantes. Esta fase é conhecida como sendo um processo de fabricação onde o produto final é um software funcional. (fonte: IBM - Best Practices for Software Development Teams).</p>

![concepcao.jpg](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/construcao.jpg)

**A fase de Construção tem por objetivos:**
* Produzir a versão para beta-testes
* A ênfase é na produção de um software operacional
* Envolve análise, projeto e implementação dos requisitos levantados na Elaboração
  * Pelo menos 80% dos casos de uso foram levantados (identificados) e entendidos durante a Elaboração
  * A Construção finaliza o sistema, atingindo 100% das funcionalidades implementadas. (Kruchten).

#### 1.1.1.4 Fase Transição
<p style="text-align: center;">Durante a fase de transição o produto de software sai do ambiente de desenvolvimento e vai para o de produção para uso dos usuários finais, nesta fase espera-se feedback para corrigir erros e lançar atualizações. (fonte: IBM - Best Practices for Software Development Teams).</p>

![Transicao.jpg](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/transicao.jpg)

**A fase de Transição tem por objetivos:**
* Validar o sistema em relação às expectativas dos usuários.
* Beta testes e operacionalização do software.
* Conversão de dados.
* Treinamento de usuários.
* Correção de erros, pequenas melhorias, pequenos ajustes. (Kruchten).

## 1.2 SCRUM	 
### 1.2.1 Introdução

O Scrum é um framework ágil usado para o desenvolvimento e manutenção de produtos complexos, em contrapartida dos frameworks tradicionais, o scrum é focado na produtividade de itens que agregam alto valor ao projeto, dispensando trabalhos que não se mostrem relevantes para o desenvolvimento do produto final.

Das vantagens mais significativas do uso do scrum, está a leveza e a simplicidade do framework, sendo relativamente fácil a execução do framework em organizações de baixo a médio porte, o que dá à equipe uma noção muito boa do escopo do projeto trabalhado, o que ameniza atritos dentro da organização.

Apesar da simplicidade, o scrum por muitas vezes pode se demonstrar difícil de dominar, pois sua aplicação na prática pode-se tornar desarmônica em determinadas organizações, por essas razões o scrum deixa alguns quesitos bem flexíveis dentro do seu framework sendo sujeito a adaptações que melhor abordam o contexto situado.

### 1.2.2 Time Scrum

O scrum trabalha empregando papéis simples em sua abordagem, sendo composto pelos Product Owner, o time de desenvolvimento e o scrum master. Os times scrum são visto como auto-organizáveis sem a necessidade de um agente externo para realizar a entrega do produto.

Os papéis principais do scrum são:

**Product Owner**

O Product Owner é caracterizado por ser um membro da equipe que representa o dono do produto, este é o responsável pelo valor do produto, sendo ele a pessoa encarregada pelo gerenciamento do 	backlog do produto e por fazer o time compreender os itens do backlog de produto.

**Time de Desenvolvimento**

O time de desenvolvimento consiste de pessoas profissionalmente especializadas que realizam o trabalho de incrementar o produto, com os itens do backlog . Um time de 	desenvolvimento ideal são multifuncionais com cada membro possuindo as mesmas habilidade para contribuir no incremento do produto.

**Scrum Master**

O Scrum Master é o membro com a função de fazer com que o scrum funciona,porém não é visto como um líder ou um chefe do processo, já que o time de desenvolvimento, teoricamente, não necessita de uma pessoa com essas características.  Sua função é 	empregada como um auxiliador da execução do framework de modo a garantir o entendimento da equipe sobre artefatos e processos empregados.


### 1.2.3 Sprint

A sprint é o principal evento que o framework scrum adota, sendo ele o centro de toda gestão elaborada. Tal evento é dividido em alguns eventos de menores porte, sendo eles:

* Planejamento da Sprint
* Execução da sprint
* Revisão da Sprint
* Retrospectiva da Sprint

O Planejamento da sprint é feito a partir de uma reunião envolvendo os membros do times scrum, nesta reunião são avaliados os item do backlog do produto a serem desenvolvidos durante o período da sprint, quebrando eles em histórias de usuários, sendo priorizado os itens mais importantes contido nesse backlog. Nesta etapa é necessário que todos os membros da equipe cheguem a um consenso do objetivo da sprint a ser realizada.

A execução da sprint é onde ocorre a realização das historias dos usuários. Nesta etapa é que os requisitos do produto se apresentam com a menor abstração, sendo implementadas pequenas funcionalidades que, por fim, agregarão ao produto final. Nessa etapa a o scrum aplica algumas regras empíricas para o bom desenvolvimento como a reunião diária e o pareamento.

Na etapa da revisão da sprint temos a apresentação do incremento elaborado no decorrer da sprint mostrando o que foi possível realizar. Nessa parte é necessário definir quais incrementos entrarão para o produto e quais serão descontinuados ou adaptados para sprint futuras.

Enquanto na etapa de revisão, o foco está no produto. Na etapa de retrospectiva o assunto abordado pelo time é o processo utilizado no decorrer da sprint, avaliando o que foi benéfico para o desenvolvimento e o que se demonstrou ser empecilhos para o projeto, essa discussão tem por objetivo melhorar a adaptação do processo no contexto do desenvolvimento do produto.


### 1.2.4 Artefatos do Scrum

Os artefatos realizados no scrum objetivam representar o valor do projeto, auxiliando o time scrum a enxergar seu escopo, eles são:

**Backlog do produto**		

O Backlog do produto é a lista de requisitos da aplicação, nela é contida todas as informações do projeto e tudo que a aplicação necessita para ser entregue. 	

**Backlog da sprint**

O 	backlog da sprint é o conjunto de requisitos que serão elaborados 	na sprint, esses requisitos são retirados do backlog do produto. A sua criação ocorre durante o planejamento da sprint.	 

**Histórias de usuários**

As	histórias são um descritivo claro do ponto de vista de um stakeholder do projeto. São desenvolvidas para serem simples e bem descritivos sobre a funcionalidade a ser implementada. Em geral, as histórias são partes de requisitos retirados do backlog da sprint.

### 1.2.5 Visão geral

![imagem_scrum.jpeg](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/ciclo_scrum.jpeg)



## 1.3 Extreme Programming (XP)

<p style="text-align: center;">Extreme Programming (XP) é uma metodologia de desenvolvimento de software ágil com foco em qualidade da equipe e qualidade dos projetos, apoiada por seus valore: comunicação, simplicidade, coragem feedback e respeito esses valores nos submetem ao conhecimento de que o XP é uma metodologia baseada em comportamentos e atitudes dos envolvidos. Dessa forma ela proporciona que o projeto seja executado dentro do prazo e orçamento.</p>

### 1.3.1 Principais Papéis do XP

**Analista de testes**
<p style="text-align: center;">Analistas de teste em um projeto XP têm um papel proativo. No início de cada iteração, eles ajudam clientes e desenvolvedores a escrever testes para as histórias, antes mesmo que elas sejam implementadas.</p>

**Arquitetos de software**
<p style="text-align: center;">Arquitetos de software em um projeto XP, asseguram que a arquitetura seja suficiente e adequada ao sistema proposto.</p>

**Gerente do projeto**
<p style="text-align: center;">Gerentes de projeto servem de ponte entre a equipe, os clientes e eventuais fornecedores. Ele assegura que as pessoas certas dialoguem dentro da equipe e fora dela. Nesse sentido, age como um facilitador no fluxo de comunicação do projeto.</p>

**Programadores**  
<p style="text-align: center;">Programadores em uma equipe XP trabalham em pares implementando histórias. Eles também estimam as histórias no Jogo do Planejamento e automatizam tarefas repetitivas.</p>

### 1.3.2 Principais Práticas do XP

**Integração contínua**
<p style="text-align: center;">Integração contínua consiste em integrar o trabalho diversas vezes ao dia, assegurando que a base de código permaneça consistente ao final de cada integração.</p>

**Programação em Par (pareamento)**
<p style="text-align: center;">Esta técnica consiste em duas pessoas (desenvolvedores) desenvolvendo na mesma máquina ao mesmo tempo, somando seus conhecimentos para a implementação do código.</p>

**Desenvolvimento orientado a testes**
<p style="text-align: center;">Nesta prática usa-se o TDD - Test Driver Development, onde os testes são escritos antes da implementação do requisito.</p>


# 2. Justificativa da Abordagem

## Ciclo de vida adotado no projeto

	Este projeto adotará um ciclo de vida híbrido onde utilizará de artefatos do RUP, SCRUM e do XP, assim como boas práticas dos mesmos para um melhor aproveitamento dos recursos disponíveis;

# 3. Processo de desenvolvimento

Um processo de desenvolvimento é um conjunto de passos ordenados e executados que tem por objetivo criar um software ou desenvolver um já existente.

## 3.1 Nível Modelagem de  Requisitos

Este nível tem o objetivo de entendimento do problema, análise da viabilidade, e elicitação dos requisitos do software. Uma vez que esta etapa for concluída, a mesma poderá sofrer mudanças e estas podem ser detectadas em qualquer fase do projeto uma vez que a gerência de mudanças é executada em todo o processo.

## 3.2 Arquitetura e design
Este nível tem o objetivo de determinar as atividades no nível de arquitetura e design do projeto determinando as atividades e os artefatos necessários para um bom entendimento da arquitetura do software como um todo, determinar o plano de gerenciamento de configuração e de qualidade assim como o diagrama de classes.

## 3.3 Time

O nível de time está fortemente baseado no Scrum e tem por objetivo a implementação das histórias de usuários.

## 3.4 Papéis

**Arquiteto de software**
É o responsável por definir a arquitetura e as tecnologias que serão usadas para o desenvolvimento do projeto, assim como validar artefatos relacionados ao design do software como diagrama de classe e demais que se forem necessários.

**Engenheiro de Software**
Responsável por analisar a viabilidade do projeto seus riscos e elicitar os requisitos assim como determinar o prazo de conclusão do projeto.

**Product Owner (P.O)**
É o membro responsável por manter o backlog do produto visível a todos, priorizar as histórias que vão fazer parte do backlog da sprint, ele deve garantir o valor do trabalho que a equipe entrega. O Product Owner é o único membro responsável por aceitar as histórias implementadas na sprint.

**Scrum Master**
Membro da equipe responsável por garantir que cada uma das práticas do Scrum seja cumprida corretamente pelo restante do time.

**Time de desenvolvimento (Time)**
Membros responsáveis pelo desenvolvimento e implementação da solução em software baseado nos problemas do cliente que foram identificados.

# 3.5 Processo

![Processo](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/processo/processo_desenho_v3.jpg)
<span style="text-align: center;"><i>Imagem 5 - Processo de desenvolvimento</i></span>

![Elicitar Requisitos](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/processo/elicitar_requisitos.jpg)
<span style="text-align: center;"><i>Imagem 6 - Subprocesso elicitar requisitos</i></span>

![Planejar Sprint](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/processo/processo_desenho_planejar_sprint.jpg)
<span style="text-align: center;"><i>Imagem 7 - Planejar Sprint</i></span>

![Realizar Sprint ](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/processo/processo_desenho_realizar_sprint.jpg)
<span style="text-align: center;"><i>Imagem 8 - Realizar Sprint</i></span>

![Gerendia de Mudanças](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/processo/processo_desenho_mudancas.jpg)
<span style="text-align: center;"><i>Imagem 9 - Subprocesso Gerencia de mudanças</i></span>

## 3.6 Detalhamento das Atividades

### 3.6.1 Modelagem Requisitos

#### 3.6.1.1 Entendimento do problema

Essa atividade consiste no primeiro contato da equipe com a cliente, para entendimento do projeto e análise de viabilidade no contexto de Desenho de Software.

**Papéis envolvidos:*
  - Product Owner.
  - Engenheiro de Software.

**Artefatos de Entrada:**
  -

**Artefatos de saída:**
  - Documento de visão (versão inicial).

#### 3.6.1.2 Elicitar Requisitos (+):

##### 3.6.1.2.1 Criar Questionário para entrevista
Esta atividade consiste em criar um questionário para elicitação de requisitos. Onde o proposito é intentificar requisitos em alto e baixo nível como features e histórias de usuários do software proposto.

**Papéis envolvidos:**
  - Product Owner.
  - Engenheiro de Software.

**Artefatos de Entrada:**
  - documento de visão(versão inicial)

**Artefatos de saída:**
  - questionário para levantamento de requisitos.

##### 3.6.1.2.2 Planejar Entrevista

Essa atividade consiste no planejamento da entrevista, onde serão considerados as variáveis necessárias para uma boa execução da entrevista,

**Papéis envolvidos:**
  - Product Owner.
  - Engenheiro de Software.

**Artefatos de Entrada:**
  - questionário para entrevista

**Artefatos de saída:**
  - planejamento da entrevista.

##### 3.6.1.2.3 Realizar Entrevista

Esta atividade consiste em realizar uma entrevista com a cliente afim de elicitar os requisitos do sistema através do questionário elaborado anteriormente. Esta entrevista tem por objetivo elicitar os requisitos em nível abstrato como as features e as histórias de usuários já em nível de implementação

**Papéis envolvidos:**
  - Product Owner.
  - Engenheiro de Software.

**Artefatos de Entrada:**
  - Questionário para entrevista
  - Planejamento da entrevista

**Artefatos de saída:**
  - Documento de visão (versão incremental).

##### 3.6.1.2.4 Elicitar Requisitos não funcionais
Esta atividade consiste em elicitar os requisitos de qualidade do sistema, utilizando o framework NFR.

**Papéis envolvidos:**
  - Product Owner.
  - Engenheiro de Software.

**Artefatos de Entrada:**
  - Documento de visão

**Artefatos de saída:**
  - Documento de Requisitos (NFR).

##### 3.6.1.2.5 Aplicar 5W2H:

Esa atividade consiste na criação de um plano de ação no qual o check-list do 5W3H possa da clareza na execução do projeto.

**Papéis envolvidos:**
  - Product Owner.
  - Engenheiro de Software.

**Artefatos de Entrada:**
  - Documento de Visão

**Artefatos de saída:**
  - Documento 5W3H

##### 3.6.1.2.6 Aplicar I*:

Esta atividade consiste em realizar uma modelagem intencional sobre as abstrações do software.

**Papéis envolvidos:**
  - Product Owner
  - Engenheiro de Software

**Artefatos de Entrada:**
  - Documento de visão, 5W3H

**Artefatos de saída:**
  - Modelagem I*

### 3.6.2 Arquitetura e Design

#### 3.6.2.1 Definição do processo

Essa atividade consiste em elaborar o processo de desenvolvimento do software, englobando todas as fases do projeto, desde níveis mais baixos onde foram levantado requisitos até níveis mais altos onde esses requisitos são implementados em histórias de usuário.

**Papéis envolvidos:**
  - Product Owner;
  - Engenheiro de Software;

**Artefatos de entrada:**
  - Não possui.

**Artefatos de saída:**
  - Processo modelado na ferramenta.

#### 3.6.2.2 Elaborar Visão

Atividade visa elaborar o documento de visão, documento essencial para definir escopo do projeto.

**Papéis envolvidos:**
  - Todos stakeholders;

**Artefatos de entrada:**
  - Não possui.

**Artefatos de saída:**
  - Documento de visão.

#### 3.6.2.3 Elaborar plano de qualidade

O plano de qualidade é um documento que especifica como sera abordada a questão da qualidade do produto, abordando nossa estratégia de métricas para garantir que os objetivos sejam alcançados.  

**Papéis envolvidos:**
  - Engenheiro de Software.
  - Product Owner.

**Artefatos de entrada:**
  - Não possui.

**Artefatos de saída:**
  - Plano de gerenciamento de qualidade.

#### 3.6.2.4 Elaborar plano de gerência de configuração

Atividade onde são definidas práticas de desenvolvimento como controle de versão, controle de mudanças e auditorias das configurações.

**Papéis envolvidos:**
  - Engenheiro de Software.

**Artefatos de entrada:**
  - Não possui.

**Artefatos de saída:**
  - Planos de gerência de configuração de software.

#### 3.6.2.5 Diagrama de classes

Atividade para ela elaboração do diagrama de classes. Documento arquitetural essencial que para execução do projeto. Destacado por sua importância.

**Papéis envolvidos:**
  - Engenheiro de Software.

**Artefatos de entrada:**
  - Não possui.

**Artefatos de saída:**
  - Diagrama de classes.

#### 3.6.2.6 Definir arquitetura

Atividade que define decisões arquiteturais do desenvolvimento do software, captura e transmite as decisões arquiteturas significativas que foram tomadas em relação ao sistema e como esse funciona e sua integração entre partes.

**Papéis envolvidos:**
  - Engenheiro de Software.

**Artefatos de entrada:**
  - Diagrama de classe.

**Artefatos de saída:**
  - Documento de arquitetura.

#### 3.6.2.7 Diagrama de atividades

Atividade que visa detalhar o fluxo de operações realizadas pelo software. Oferecendo uma visão dinâmica da aplicação. 

**Papéis envolvidos:**  

  - Todos stakeholders

**Artefatos de entrada:**
 
 - Documento de arquitetura

**Artefatos de saída:**

  - Diagrama de atividades

#### 3.6.2.8 Contrato de operações

Documento que tem como objetivo um entendimento macro das operações do sistema, policiando os estados alterados.  

**Papéis envolvidos:**  

  - Arquiteto de software

**Artefatos de entrada:**

  - Documento de arquitetura
 
**Artefatos de saída:**
 
  - Contrato de operações

### 3.6.3 Time

#### 3.6.1 Definir Backlog do produto

#### 3.6.3.2 Planejar a Sprint (+): Esse subprocesso consiste em um conjunto de atividades cujo o objetivo é planejar o que será feito na sprint.

##### 3.6.3.2.1 Priorizar histórias de usuários:

Esta atividade consiste em priorizar as histórias de usuários que serão implementadas na sprint e movê-las do backlog do produto para o backlog da sprint.

**Papéis envolvidos:**
  - Product Owner;

**Artefatos de entrada:**
  - Backlog do produto

**Artefatos de saída:**
  - Backlog da sprint.

##### 3.6.3.2.2 Validar histórias de usuários:

Essa atividade consiste em validar as histórias selecionadas para a sprint.

**Papéis envolvidos:**
  - Product Owner  

**Artefatos de entrada:**
  - Backlog da sprint.

**Artefatos de saída**
  -

##### 3.6.3.2.3 Refatorar histórias de usuários:

Essa atividade consiste em refatorar as histórias de usuários de acordo com as modificações solicitadas pelo P.O

**Papéis envolvidos:**
  - Scrum Master
  - Time;

**Artefatos de entrada:**
  - Backlog da sprint

**Artefatos de saída:**
  - Backlog da sprint

##### 3.6.3.2.4 Realizar planning poker:

Essa atividade consiste na técnica de priorização de user stories por meio de pontos.

**Papéis envolvidos:**
  - Scrum Master
  - Time;

**Artefatos de entrada:**
  - Backlog de time.

**Artefatos de saída:**
  -

##### 3.6.3.2.5 Elaborar kanban:

Essa atividade consiste na elaboração do quadro controle de atividades da sprint (kanban).

**Papéis envolvidos:**
  - Scrum Master;
  - time;

**Artefatos de entrada:**
  - Backlog da sprint.

**Artefatos de saída:**
  - Kanbam

#### 3.6.3.3 Realizar Sprint (+):  Subprocesso de elaboração de uma sprint.

##### 3.6.3.3.1 Criar burndown:

Essa atividade consiste no cálculo do burndown da equipe pelo Scrum Master.

**Papéis envolvidos:**
  - Scrum Master

**Artefatos de entrada:**
  - Kanban

**Artefatos geradas:**
    - Burndown.

##### 3.6.3.3.2 Implementar histórias de usuários:

Essa atividade consiste na implementação de fato das histórias de usuários referentes a sprint.

**Papéis envolvidos:**
  - Time
  - Scrum Master

**Artefatos de entrada:**
  - Backlog da sprint

**Artefato de saída:**
  - Product increment

##### 3.6.3.3.3 Realizar reuniões diárias:

Essa atividade consiste nas reuniões diárias propostas pela metodologia ágil (Scrum) para sanar dúvidas e dificuldades, e acelerar o processo de desenvolvimento do produto.

**Papéis envolvidos:**
  - Time
  - Scrum Master

**Artefatos de entrada:**
  -
**Artefatos de saída:**
  -

##### 3.6.3.3.4 Realizar a revisão e retrospectiva da sprint:

Essa atividade consiste num rito da metodologia ágil (Scrum) de rever os pontos bons e ruins da sprint para melhorar e integrar mais a equipe de desenvolvimento, além da análise do que foi entregue por parte do P.O.

**Papéis envolvidos:**
  - Time
  - Product Owner.
  - Scrum Master.

**Artefatos de Entrada**
  -
**Artefatos de saída**
  -
--------------------------------------------------------------------------------------------------------

#### 3.6.3.4 Gerar versão estável:

Essa atividade consiste no processo de integração de tudo que foi realizado na última sprint na versão estável incrementada do projeto.

**Papéis envolvidos:**
  - Time.
  - Scrum Master.

**Artefatos gerados:**
  - Versão estável.

### 3.6.4 Gerencia de Configuração

## 4 Referencias

Devmedia - metodologia-de-desenvolvimento-de-software - disponível em <http://www.devmedia.com.br/metodologia-de-desenvolvimento-de-software/1903>

PUC Rio - Processos de Software - disponível em <http://www.les.inf.puc-rio.br/wiki/images/c/c7/PRDS2008-1_Modulo2.pdf>

Scrum Guilde Disponível em: <http://www.scrumguides.org/scrum-guide.html>
Desenvolvimento ágil - extreme programming: valores disponível em < http://www.desenvolvimentoagil.com.br/xp/valores/>

Desenvolvimento ágil - extreme programming: papeis - disponível em <http://www.desenvolvimentoagil.com.br/xp/papeis/>

Desenvolvimento ágil - extreme programming: programação em par - disponível em <http://www.desenvolvimentoagil.com.br/xp/praticas/programacao_par>

Desenvolvimento ágil - extreme programming: tdd - disponível em <http://www.desenvolvimentoagil.com.br/xp/praticas/tdd/>

Devmedia - extreme programmin: boas práticas - disponível em <http://www.devmedia.com.br/extreme-programming-conceitos-e-praticas/1498>

Scrum. Disponível em: <http://www.desenvolvimentoagil.com.br/scrum/>. Acesso em 3 de agosto de 2017.

Scrim Guilde. Disponível em: <http://www.scrumguides.org/scrum-guide.html>. Acesso em 3 de agosto de 2017.

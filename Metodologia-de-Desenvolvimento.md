### Histórico de Versão
| Data | Versão | Descrição da alteração | Autor |
|------|--------|------------------------|-------|
|20/08/2017|0.1| creação do tópico 1, 1.1 e seus subtopicos | Gesiel Freitas |
|22/08/2017|0.2| creação do subtopico 1.3 e | Gesiel Freitas| 

# 1.  Metodologias de desenvolvimento

<p style="text-align: center;">Metodologias de desenvolvimento de software é uma maneira coerente e ordenada de se utilizar um conjunto de métodos para se desenvolver softwares, esses métodos são determinados por boas práticas adotadas em ciclos de  desenvolvimento de software.</p>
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

![concepcao.jpg](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/transicao.jpg)

**A fase de Transição tem por objetivos:** 
* Validar o sistema em relação às expectativas dos usuários. 
* Beta testes e operacionalização do software. 
* Conversão de dados. 
* Treinamento de usuários. 
* Correção de erros, pequenas melhorias, pequenos ajustes. (Kruchten).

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

ciclo de vida adotado no projeto
	Este projeto adotará um ciclo de vida híbrido onde utilizará de artefatos do RUP, SCRUM e do XP, assim como boas práticas dos mesmos para um melhor aproveitamento dos recursos disponíveis;

# 3. Processo de desenvolvimento
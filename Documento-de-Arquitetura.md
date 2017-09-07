#### Histórico de Versão
| Data | Versão | Descrição da alteração | Autor |
|------|--------|------------------------|-------|
|30/08/2017|0.1| Criação e elaboração da primeira versão do documento | Marco Kuroiva e Ulysses Bernard|
|06/09/2017|0.2| Correção de erros do documento | Guilherme Sant'Ana |

# 1. Introdução

## 1.1 - Finalidade
Este documento tem como finalidade elucidar os aspectos arquiteturais do sistema, além de apresentar decisões, no âmbito arquitetural, tomadas pela equipe responsável pelo projeto IESPV Administrativo, desenvolvido na disciplina de Desenho de Software do curso de Engenharia de Software da Universidade de Brasília.

## 1.2 - Escopo
O projeto IESPV Administrativo tem como foco gerenciar as operações realizadas pela Organização Não Governamental Instituto Elos de Solidariedade Pró VIdas (IESPV). Tais operações envolvem o recebimento de doações, controle de doadores e empréstimo de equipamentos. Atualmente, isso é realizado sem por meio de anotações, o que torna todo o processo da ONG vulnerável à desorganização e à perda de dados. Diante disso, este documento descreve os aspectos e peculiaridades da tecnologia que será utilizada para resolver o problema esses problemas.

## 1.3 - Visão Geral
Este documento descreve os detalhes sobre as características arquiteturais do software IESPV Administrativo. Nele, são especificados os problemas relacionados a arquitetura da solução em software. O documento se apresenta da seguinte maneira: inicialmente é apresentada a arquitetura da solução, que segue o padrão do framework Django, em seguida as metas e restrições desta arquitetura, depois são apresentadas as visões sobre lógica e de implementação e, por fim, os recursos referentes ao tamanho e desempenho do software.

# 2 - Representação da Arquitetura
O atual projeto utilizará o Model-Template-View (MTV), que é utilizada por padrão pelo framework Django e é uma variação do Model-View-Controller (MVC), como arquitetura que separará em camadas a aplicação, visando a organização e modularização do código. Cada uma das três camadas possui um papel específico e fundamental para o sistema.

Figura 1 - Representação do MTV.

![image.jpg](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/django-mtv.png)

Fonte: Implementing MTV model in Python Django - EasyLearning<sup>1</sup>



## 2.1 - Model

A Model é a camada onde escrevemos as classes que, mais tarde, serão representadas por tabelas no banco de dados. Nela, descrevemos os atributos das classes, seus métodos e relacionamentos.

## 2.2 - Templates

A camada Templetes descreve a interface que se comunica com o usuário, a forma com que o site se apresenta e, em alguns casos, como ele se comporta após certas interações. Os arquivos em HTML, CSS e Javascript são utilizados para representar esta camada.

## 2.3 - View

A camada da View é equivalente à Controller da arquitetura MVC tradicional, é essa camada que controla o fluxo de dados entre o sistema e a interface. Pode-se dizer que a View representa aquilo que será mostrado ao usuário. Ao contrário da Templetes, ela não representa “como” e sim o “quê”.

# 3 - Metas e Restrições de Arquitetura
**Metas**

A arquitetura proposta tem como objetivo promover facilidade e flexibilidade para o desenvolvimento do projeto, proporcionando um produto com alta coesão e baixo acoplamento.

**Restrições de Arquitetura**

* Uso da versão 1.9.8 do framework Django
* Uso da linguagem python versão 3.5
* Utilização do modelo MTV
* Conexão com a internet

# 4 - Backlog do produto

[Backlog do Produto](https://github.com/amigos-do-gesiel/iespv-administrativo/wiki/Backlog-do-Produto)

# 5 - Visão Lógica

A plataforma do Instituto Pró-Vidas utiliza como base o MTV, apesar da variedade dos usuários ser baixa todos terão acesso ao site por meio de um navegador web, ao acessar a página ele deverão ter contato com a view que irá executar todas as ações lógicas para desempenhar a função da aplicação web.

## 5.1 - Pacotes de Design Significativos do Ponto de Vista da Arquitetura
![diagram_class_v3.png](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/diagram_class_v3.png)  
Fonte: Elaborada pelo autor  

[diagram_class_v2.png](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/diagram_class_v2.png)

# 6 - Visão de Implementação

A arquitetura proposta pelo framework django como dito anteriormente é feita pelo uso do modelo Model-Template-View (MTV), apesar de similar ao modelo muito utilizado de model-views-controllers (MVC) eles possuem diferenças que devem ser especificadas para que não haja confusões ao utilizá-lo.

As semelhanças vistas nos dois modelos está na estrutura do projeto, em ambos nota-se a implantação de estruturas com objetivo de proporcionar desacoplamento ao sistema, de forma que os tornam mais independentes e modularizadas das outras classes do sistema.
O modelo MVC é muito difundido em aplicações web isso pois ele se adequa bastante em modelos client-server, neste modelo possui-se três estruturas principais:

**Models**

As models é a parte dessa arquitetura que representa o dado armazenado no sistema, porém não deve ser confundido com onde o dado é armazenado, esse papel  é feito pelo banco de dados, o papel da model está mais para mediador entre o sistema e o banco de dados, trabalhando de modo mais abstraido se comparado com linguagens de banco de dados.

**Views**

Nesse modelo as views são o que o usuário vê da aplicação, este é o nível que muitas vezes é interpretado por um browser em caso de aplicações web, em nível de código temos a utilização de html, css, e javascript.

**Controller**

A controller é a responsável pelo controle de informação feita entre a model e a view, é usada para controlar a lógica e definir quais informações serão requisitadas do banco de dados e quais serão registradas nele.

Apesar do modelo MTV do django ser de grande semelhança com o MVC, ele possui sua própria lógica implementada sendo diferenciado principalmente na parte da controller que tem boa parte de sua característica implementada dentro do framework, dentro do MTV temos como no MVC três estruturas principais estas sendo as:

**Models**

Como no MVC as models no django tem papel de mediador com o banco de dados, porem ao contrario de outros framework ele possui uma conexão por mapeamento objeto-relacional (OMR) que da a ao django a capacidade de implementar as models no  banco de dados sem precisar de um desenvolvedor para escrever diretamente no banco de dados.

**Templates**

Os templates no modelo MTV tem o mesmo papel das views no modelo MVC, ela tem o papel de retornar o que o usuário vê, o código contido aqui é composto linguagens voltadas a disposições de elementos gráficos na tela como html, javascript ,css e etc.

**Views**

As views no MTV são as que causam maior desentendimento para os usuario do MVC, porem pode ser visto apenas como uma questão de nomenclatura, por esses motivos é importante deixar claro que essas views são mais próximas do conceito de controller do que propriamente as views do modelo MVC, elas são denominadas dessa maneira pois foi a maneira que os criadores viram, que a view são os dados que o usuário pode visualizar e nao como eles visualizam, portanto, nessa arquitetura a view é a responsável pelo o retorno da url junto do respectivos dados a serem exibidos para o usuário, em comunicação constante entre a camada dos templates e a camada das models.


![mtv_implementacao.png](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/mtv_implementacao.png)  
Fonte: MVC and Django - Lectures Webcourse<sup>2</sup>





# 7 - Visão de Caso de Uso


# 8 - Tamanho e Desempenho

Por conta da natureza da aplicação, espera-se que os usuários sejam apenas os funcionários, devidamente cadastrados, do Instituto Elos de Solidariedade. Por conta disso, não é prevista uma quantidade diária de acessos maior do que o número de doadores cadastrados no sistema, nem o processamento de um grande volume de dados, por tanto não será exigente quanto ao hardware de hospedagem da plataforma. Portanto, o grande fator limitante no quesito desempenho é a velocidade da conexão e do servidor.

# 9. Referências Bibliográficas

DJANGO PROJECT. FAQ Geral. Disponível em: <https://docs.djangoproject.com/pt-br/1.11/faq/general/>. Acesso em 30 de agosto de 2017.

FACOM UFU. Artefato: Documento de Arquitetura de Software. Disponível em: <http://www.facom.ufu.br/~flavio/pds1/files/2016-01/Documento%20de%20Arquitetura%20de%20Software%20do%20SPEU%201-Exemplo-RUP.pdf>. Acesso em 30 de agosto de 2017.

BLOG EASY LEARNING GURU. Implementing MTV model in Python Django. Disponível em: <http://blog.easylearning.guru/implementing-mtv-model-in-python-django/>. Acesso em 30 de agosto de 2017.

DJANGO BOOK. Disponível em: <https://djangobook.com/model-view-controller-design-pattern/>. Acesso em 30 de agosto de 2017.  
<sup>1</sup> Disponível em: < http://blog.easylearning.guru/implementing-mtv-model-in-python-django/ >. Acessado em: 30 de agosto de 17.    
<sup>2</sup> Disponível em: < http://lectures.webcourse.niksula.hut.fi/05_mvc_django.html#/2/4 >. Acessado em: 30 de agosto de 17.  

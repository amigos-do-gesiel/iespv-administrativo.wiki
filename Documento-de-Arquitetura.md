#### Histórico de Versão
| Data | Versão | Descrição da alteração | Autor |
|------|--------|------------------------|-------|
|30/08/2017|0.1| Criação e elaboração da primeira versão do documento | Marco Kuroiva e Ulysses Bernard|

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

FONTE : Blog easylearning


## 2.1 - Model

A Model é a camada onde escrevemos as classes que, mais tarde, serão representadas por tabelas no banco de dados. Nela, descrevemos os atributos das classes, seus métodos e relacionamentos.

## 2.2 - Templates

A camada Templetes descreve a interface que se comunica com o usuário, a forma com que o site se apresenta e, em alguns casos, como ele se comporta após certas interações. Os arquivos em HTML, CSS e Javascript são utilizados para representar esta camada.

## 2.3 - View

A camada da View é equivalente à Controller da arquitetura MVC tradicional, é essa camada que controla o fluxo de dados entre o sistema e a interface. Pode-se dizer que a View representa aquilo que será mostrado ao usuário. Ao contrário da Templetes, ela não representa “como” e sim o “quê”.

# 3 - Metas e Restrições de Arquitetura

# 4 - Backlog do produto

# 5 - Visão Lógica

## 5.1 - Pacotes de Design Significativos do Ponto de Vista da Arquitetura

# 6 - Visão de Implementação

# 7 - Visão de Caso de Uso

# 8 - Tamanho e Desempenho

# 9. Referências Bibliográficas

DJANGO PROJECT. FAQ Geral. Disponível em: <https://docs.djangoproject.com/pt-br/1.11/faq/general/>. Acesso em 30 de agosto de 2017.

FACOM UFU. Artefato: Documento de Arquitetura de Software. Disponível em: <http://www.facom.ufu.br/~flavio/pds1/files/2016-01/Documento%20de%20Arquitetura%20de%20Software%20do%20SPEU%201-Exemplo-RUP.pdf>. Acesso em 30 de agosto de 2017.

BLOG EASY LEARNING GURU. Implementing MTV model in Python Django. Disponível em: <http://blog.easylearning.guru/implementing-mtv-model-in-python-django/>. Acesso em 30 de agosto de 2017.

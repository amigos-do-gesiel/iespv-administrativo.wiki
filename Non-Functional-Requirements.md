## Histórico de Versões

|    Data    |  Versão |        Descrição       |        Autor(es)          |
|:----------:|:-------:|:----------------------:|:-----------------------:|
| 17/08/2017| 0.1 | NFR | Anderson Silva e Guilherme Sant'Ana |
| 19/08/2017| 0.2 | Descrição dos requisitos | Anderson Silva |
| 25/08/2017| 0.3 | Descrição do grafo SIG | Guilherme Sant'Ana|

# NFR Framework
O grafo SIG(Softgoal Interdependency Graph) é responsável pelo detalhamento dos requisitos não funcionais, desde seu nível mais abstrato, quando é captado com o processo de elicitação de requisitos , até sua possível solução e implementação no produto final. O grafo também auxilia da visualização das dependência dos requisitos e auxiam os desenvolvedores a tomar as medidas necessárias para assegurar a qualidade do produto.

![GrafoSIGV1](https://github.com/GPP-MDS-2016/ImagensDaWiki/blob/master/GrafoSIG(1).png)

## R1 Segurança de dados

Para garantir a segurança de dados que é um problema que vem prejudicando e muito a ONG foi encontrada uma possível solução através de logins. Sendo assim, somente usuário permitidos podem ter acesso aos dados da ONG.

## R2 O sistema deve estar disponível durante todo o período de trabalho

O sistema deve atender a demanda de uso dos funcionários, mitigando possíveis inconsistências que impeça o seu uso. A solução encontrada é possuir servidor dedicado  

## R3 O sistema deve impedir que o os usuários coloquem valores inválidos

Para manter a consistência de dados e supervisionar possíveis erros de digitação, dados inválidos devem ser bloqueados, policiando possíveis incoerências.

## R4 Usabilidade do sistema

O usuário deve ser capaz de utilizar o sistema sem grandes dificuldades, através de uma interface simples e intuitiva, que o auxilie em suas tarefas. Teste de usabilidade nos proporciona uma métrica de grande valor para assegurar facilidade de uso do sistema.  

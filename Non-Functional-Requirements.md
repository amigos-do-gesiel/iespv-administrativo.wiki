## Histórico de Versões

|    Data    |  Versão |        Descrição       |        Autor(es)          |
|:----------:|:-------:|:----------------------:|:-----------------------:|
| 17/08/2017| 0.1 | NFR | Anderson Silva e Guilherme Sant'Ana |
| 19/08/2017| 0.2 | Descrição dos requisitos | Anderson Silva |
| 25/08/2017| 0.3 | Descrição do grafo SIG | Guilherme Sant'Ana|
| 01/09/2017| 1.0 | Refatoração do grafo SIG e de alguns requisitos| Marco Kuroiva|

# NFR Framework
O grafo SIG(Softgoal Interdependency Graph) é responsável pelo detalhamento dos requisitos não funcionais, desde seu nível mais abstrato, quando é captado com o processo de elicitação de requisitos , até sua possível solução e implementação no produto final. O grafo também auxilia da visualização das dependência dos requisitos e auxiliam os desenvolvedores a tomar as medidas necessárias para assegurar a qualidade do produto.

![GrafoSIG2 ](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/NFR/grafo_sig_2.jpg)
<span style="text-align: center;"><i>Grafo SIG v2</i></span>

[Clique aqui para ver a primeira versão do grafo SIG ](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/NFR/grafo_sig_1.png)
<span style="text-align: center;"><i>Grafo SIG</i></span>


## R1 Segurança de dados

A segurança dos dados dos doadores é uma preocupação real do Instituto. Para que este requisito seja comprido, será implementado um sistema de login, impedindo assim, o acesso de pessoas não autorizadas à informações sensíveis. Existirá também múltipos níveis de acesso, que permitirá o controle do cadastro e remoção de funcionários.


## R2 Confiabilidade

A atual aplicação lidará com dados sensíveis como: controle de bens, dinheiro e dados pessoais. Portanto, o sistema deve ser confiável e garantir a integridade dos dados, protegendo-os contra erros e persistindo esses dados. Para satisfazer tal requisito, serão implementados tratamentos de exceção, que garantirá apenas a entrada de valores válidos, e um banco de dados persistente, que manterá os valores salvos após a aplicação ser encerrada.

## R3 Usabilidade do sistema

O usuário deve ser capaz de utilizar o sistema sem grandes dificuldades, através de uma interface simples e intuitiva, que o auxilie em suas tarefas. Para garantir que tal requisito seja cumprido, serão definidas princípios de usabilidade, conforme diretrizes de IHC (Interação de Humano Computador), como Consistência e Padronização. A consistência, por exemplo, é capaz de aprimorar o aprendizado do usuário e tornar o sistema mais intuitivo.

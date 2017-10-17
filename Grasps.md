## Padrões GRASP
Os padrões de projeto GRASP (General Responsability Assignment Software Patterns) são padrões que fornecem uma abordagem sistemática para a atribuição de responsabilidades às classes de um projeto:

* De conhecimento(knowing): sobre dados privativos e encapsulados; sobre objetos relacionados; sobre coisas que pode calcular e derivar.

* De realização(doing): fazer alguma coisa em si mesmo; iniciar uma ação em outro objeto; controlar e coordenar atividades em outros objetos.

## Aplicação no projeto
No projeto, foram aplicados vários dos padrões GRASP em conjunto com os padrões GOF, como pode ser evidenciado no diagrama de classes do projeto e na implementação do mesmo. Abaixo estão estes padrões e exemplo de aplicações.

## Strategy/State

No uso do strategy e state, vale ressaltar o uso dos seguintes padões GRASP:

* High cohesion

Podemos perceber que o stategy oferece uma maneira de variar estrategias para resolver um certo problema. Essa maneira que o strategy faz essa distinção possui alta coesão ao prover a distribuição de responsabilidades entre classes.

* Low Coupling
* Polymorphism

 As classes concretas que executam a estrategia ainda possuem independência entre si e possuem o mínimo de dependências em geral, existe uma dependência proposital, para que o método que executa a estrategia seja executado, caracterizando o polimorfismo.   

## Observer

* Polymorphism

Uma das maiores preocupações do projeto é tentar solucionar um problema vinculado a segurança, monitorar o acesso de pessoas logadas no sistema. O padrão obserever proporciona uma solução para realizar esse controle de acesso. É implementado interfaces com métodos que garantem realizar o controle, que é o "core" do polimorfismo, essa sobrescrica de métodos.   

* Expert



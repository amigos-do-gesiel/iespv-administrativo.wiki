## Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|23/08/2017|0.1|Versão inicial |Anderson Silva, Ulysses Bernard|
|25/08/2017|0.2|Detalhando o Ambinete e refinando o documento|Ulysses Bernard|
|30/08/2017|0.3|Atualização no banco de dados utilizado, correções ortográficas no documento, Referências Bibliográficas|Caio Nunes|
|07/09/2017|0.4|Evoluções propostas pelo monitor|Guilherme Sant'Ana e Marco Kuroiva|
#### Versão 0.3

## 1. Introdução
O plano de gerenciamento de configuração de software tem a finalidade de definir as ferramentas utilizadas nesse projeto. Este documento irá detalhar toda a infraestrutura do projeto, detalhando tópicos relevantes para a organização, controle de mudanças e Commits e o ambiente de desenvolvimento.


### 1.2. Resultados esperados
Com o desenvolvimento e a aplicação desse plano espera-se que o ambiente se apresente estável para os integrantes do time e para o sistema destinado a produção do software.

## 2. Organização
Essa etapa do documento especifica a parte organizacional do projeto, esclarecendo politica de documentos, artefatos e branchs.

### 2.1. Identificação dos documentos

Todos os artefatos produzidos devem possuir nome significativos que indique o seu propósito, ocasionalmente em que seu título fique bastante extenso, abreviação devem ser feitas com a primeira letra de cada palavra que componha seu título.

### 2.2. Localização dos Artefatos

Os artefatos estão estruturados em campos da engenharia de software: Engenharia de requisitos, Processo, Gerência de projeto e Arquitetura e design

### 2.3. Versão dos Artefatos

Os artefatos de documentação são criados no google drive, e quando finalizados são enviados para a wiki do projeto. E todas as futuras evoluções de documentação ocorrem na wiki sem a necessidade de edição no google drive.
Toda evolução de documentação deve ser indicado o envolvido e um breve resumo das área alteradas.

### 2.4. Baseline do Projeto

A cada sprint a baseline do projeto deve ser atualizada, tem início na versão 1.0, que será atribuída após a sprint zero ser concluída.

### 2.5. Branches

O projeto deve conter duas principais branchs. A branch master e a branch development. Para ilustrar seu funcionamento vamos simular o funcionamento de uma funcionalidade x, sendo codificada. O primeiro passo é criar uma branch a partir da master que contém o código estável na versão mais atual, a partir dessa nova branch então é desenvolvida a funcionalidade x, após o desenvolvimento da funcionalidade x ser completado deve ser feito um pull request para a branch development que deve aceitar essa funcionalidade e as demais desenvolvidas da sprint, e somente quando todas as funcionalidades desenvolvidas na sprint foram incorporadas e testadas na development que deve ocorrer o merge entre as branchs master e development.

![image.jpg](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/branch.jpg)

#### 2.5.1. Testes

Os testes unitários deverão ser feitos e commitados na branch da sua respectiva função/método. Desta forma, todos os testes estarão dentro da branch da sua funcionalidade, tornando mais fácil o rastreamento de cada teste.

## 3. Controle de Mudança

### 3.1. Issues

As solicitações de mudanças no código serão realizadas através de issues, e todas as issues deverão estar agrupadas em milestones. Além disso, elas devem esclarecer as áreas de mudanças propostas. Dessa forma, é possível obter um maior controle e organizações das mudanças e dos impactos de cada issue no projeto. Na descrição da issue deve estar presente: data de solicitação, data de aprovação, responsável por aprovar alterações e detalhamento da alteração proposta.

### 3.2. Milestones

As milestones funcionarão como um container de issues. Elas agruparão as issues que estão relacionadas, seja por funcionalidade, tema ou período de tempo. O título de cada milestone deverá possuir um nome significativo e descrição informando os impactos gerais das issues que pertencerão à esta milestone.

## 4. Commits

### 4.1. Comentário do commit

O comentário do commit devem ser feitos especificando a modificação realizada no código, deve ser escrito em língua inglesa e de maneira sucinta, no gerúndio, sem informações não relevantes para o contexto do projeto.   

Exemplo:

```shell
    git commit -m "Creating Car Model"
```

### 4.2. Política de Commits

Em caso  de pareamento o commit deverá possuir a assinatura das pessoas envolvidas no pareamento. Nestes casos deverá ser utilizado o uso do --author ou do siggned-off-by, para que todos que contribuíram para o desenvolvimento tenham visibilidade na contribuição do github.

Exemplos:

```shell
git commit --author
```
```shell
git commit -s
```  
### 4.3. Resolução de Issues
Após solucionar uma issue o commit com a solução deverá possuir a mensagem de correção, de acordo com as regras expostas no tópico 4.1, seguido pelo número de identificação da issue que está sendo corrigida.

Exemplo:  
```shell
git commit -m "Fixing loading page problem #1234"
```


## 5. Ambiente

O conflitos causados por diferenças de configurações no ambiente de desenvolvimento muitas vezes acarretam em esforço excessivo para o desenvolvimento do software, isso ocorre pois o número de dependências de uma tecnologia pode se mostrar grande, e a equipe de desenvolvimento gastaria demasiado tempo fazer uma configuração de ambiente igual em todos os ambientes de desenvolvimento e do ambiente de produção, para sanar esse problema foi desenvolvido algumas soluções automatizadas, que trabalham desenvolvendo ambientes iguais com o uso de máquina virtuais ou containers.


### 5.1. Vagrant

O vagrant será o fornecedor de ambiente de desenvolvimento, ele junto do programa virtualbox irá gerar um sistema operacional idêntico para todos os membros da equipe, junto com as dependências para rodar a linguagem python e o framework Django.
A ferramenta vagrant também auxiliará a ter um ambiente de produção estável, auxiliando a identificar as dependências do produto para configurar o ambiente do servidor de produção.

## 6. Ferramentas

A tabela abaixo descreve as ferramentas a serem utilizadas no projeto.

Ferramenta | Versão | Descrição
-----------|--------|----------------
Python     |3.5     |Linguagem de programação utilizada
Django     |1.9.8   |Framework de desenvolvimento web
Git        |2.14    |Sistema de versionamento de código
GitHub     |2.14    |Ferramenta de gerenciamento dos artefatos
MariaDB    |10.1.9  |Banco de dados relacional open source
Travis CI  |--------|Ferramenta de Integração Contínua
Google Drive| ------|Ferramenta para armazenagem de artefatos

### 6.1. Travis CI

O Travis CI será a ferramenta de integração contínua utilizada no projeto, nela será analisado a boa execução do programa e métricas de boa qualidade que código tais como complexidade ciclomática, duplicidade do código, folha de estilo, média de linhas por método e testes unitários.


## 7. Deployment

Após o desenvolvimento de uma versão estável do software a aplicação será hospedada no serviço heroku, e em comunicação com os stakeholders será decidido a compra de domínios e a evolução do serviço com versões pagas do heroku.

## 8. Tutorial de Instalação

### 8.1 Ferramentas necessárias__
- Vagrant: https://www.vagrantup.com/downloads.html
- virtualbox: https://www.virtualbox.org/wiki/Downloads

### 8.2 Principais comandos

__2.1 Inicia a máquina virtual mantendo-a no virtualbox__  
`$  vagrant up --provider=virtualbox`

__2.2 O vagrant provision atualiza a box com os scripts do puppet e do shell.__  
`$ vagrant provision`

__2.3 Devemos entrar na maquina virtual através do comandos__  
`$ vagrant ssh`

__2.4 A pasta com o projeto pode ser encontrada com o seguinte comando__  
`$ cd /vagrant/<Pasta do Projeto>`

__2.5 Para rodar a aplicação execute o comandos__   
`$ python manage.py runserver 0.0.0.0:8000`


__2.6 Agora para acessarmos o sistema colocamos o endereço IP disponível na arquivo VagrantFile na url do browser.__  
`<IP>`

__2.7 Para encerrar a box, digite no terminal:__
`$ vagrant halt`

__Caso queira destruir a máquina virtual criada, utilize o ''vagrant destroy'' que remove todos os traços do ambiente de desenvolvimento.__

  `$ vagrant destroy`

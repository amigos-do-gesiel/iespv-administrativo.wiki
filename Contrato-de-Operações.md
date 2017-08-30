# Contrato de Operações

#### Histórico de Versão
| Data | Versão | Descrição da alteração | Autor |
|------|--------|------------------------|-------|
|29/08/2017|0.1| Criando documento, tópicos 1 e 2 | Gesiel Freitas, Guilherme Sant'Ana |
|30/08/2017|0.2| Edição do tópico 2 e formatação do documento| Gesiel Freitas |


# 1. Introdução

# 2. Contratos de Operações
	

## 2.1 Doador

### 2.1.1 Cadastrar Doador  

* **Parâmetros:**

* **Pré-Condições:** Possuir um usuário logado.

* **Pós-Condições:** Possuir o doador armazenado no banco de dados.

### 2.1.2 Desativar Doador

* **Parâmetros:**   

* **Pré-condições:** Possuir o doador específico cadastrado e possuir seu como verdadeiro seu parâmetro de doador ativo.  

* **Pós-condições:** O parâmetro de doador ativo será marcado como falso e o doador sairá da lista de doadores ativos.  

### 2.1.3 Ativar Doador

* **Parâmetros:**

* **Pré-Condições:** Possuir o doador específico cadastrado e possuir como falso seu parâmetro de doador ativo.

* **Pós-Condições:** O parâmetro de doador ativo será marcado como verdadeiro e o doador entrará na lista de doadores ativos.  

## 2.2 Usuários

### 2.2.1 Monitoramento de Login

* **Parâmetros:** 

* **Pré-condições:** usuário realizar login fora do horário de trabalho. 

* **Pós-condições:** Atualização da tabela de login fora do horário do trabalho e um e-mail é enviado do sistema para o administrador avisando sobre o acesso.

### 2.2.2 Cadastrar Usuários

Parâmetros: 
			
* **Pré-condições:** Ter um administrador com permissões de criar usuário no sistema 
		
* **Pós-condições:** Um novo usuário cadastrado no sistema.

## 2.3 Doação

### 2.3.1 Cadastrar doação
	
* **Parâmetros:** 
			
* **Pré-condições:** Usuário logado no sistema, doador cadastrado no sistema.				

* **Pós-condições:** Uma nova doação no sistema.

### 2.3.2 Agendar doação
	
* **Parâmetros:** 
			
* **Pré-condições:** Um doador ativo no sistema com doação pré agendada. 

* **Pós-condições:** Uma doação agendada junto ao doador para recolhimento

### 2.3.3 Atualizar dados da doação(o que será doado / data da doação)  

* **Parâmetros:**   

* **Pré-condições:** Possuir uma doação cadastrada no banco de dados.

* **Pós-condições:** Dados da doação de um determinado doador alterados no sistema.  

# 3. Referências 

* Diagrama de sequências do sistema . Disponivel em: <<https://edisciplinas.usp.br/mod/resource/view.php?id=29618>>. Acessado em : 29 de agosto de 2017  
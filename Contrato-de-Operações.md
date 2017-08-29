# Contrato de Operações

#### Histórico de Versão
| Data | Versão | Descrição da alteração | Autor |
|------|--------|------------------------|-------|
|29/08/2017|0.1| Criando documento, tópicos 1 e 2 | Gesiel Freitas, Guilherme Sant'Ana |

# 2. Contratos de Operações
## 2.1 Doador
### 2.1.1 Cadastrar Doador  
* Parâmetros:
* Pré-Condições: Possuir um usuário logado.
* Pós-Condições: Possuir o doador armazenado no banco de dados.
### 2.1.2 Desativar Doador
* Parâmetros:   
* Pré-condições: Possuir o doador específico cadastrado e possuir seu como verdadeiro seu parâmetro de doador ativo.  
* Pós-condições: O parâmetro de doador ativo será marcado como falso e o doador sairá da lista de doadores ativos.  
### 2.1.3 Ativar Doador
* Parâmetros:
* Pré-Condições: Possuir o doador específico cadastrado e possuir como falso seu parâmetro de doador ativo.
* Pós-Condições: O parâmetro de doador ativo será marcado como verdadeiro e o doador entrará na lista de doadores ativos.  

## 2.3 Doação
### 2.3.3 Atualizar dados da doação(o que será doado / data da doação)  
* Parâmetros:   
* Pré-condições: Possuir uma doação cadastrada no banco de dados.
* Pós-condições: Dados da doação de um determinado doador alterados no sistema.  

## Referências 
* Diagrama de sequências do sistema . Disponivel em: <<https://edisciplinas.usp.br/mod/resource/view.php?id=29618>>. Acessado em : 29 de agosto de 2017  
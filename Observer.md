## 1. Padrão GOF Observer
A intenção do padrão Observer é a seguinte:
```
Definir uma dependência um-para-muitos entre objetos,
de maneira que quando um objeto muda de estado todos 
os seus dependentes são notificados e atualizados
automaticamente [1].
```
Dada a definição da intenção, optou-se por utilizá-lo como um espião de acessos no IESPV. Permitindo o controle de acesso ao sistema.

### 1.2. Problema e Motivação para uso do Observer
No IESPV, aconteceram episódios de furto de informações por funcionários. Pensando nesse problema, modelou-se a aplicação para notificar a pessoa responsável pelo instituto e permitir a esta bloquear um acesso não autorizado.

## 2. Modelagem
## 3. Implementação

## 4. Referências
> [1] Gamma, Erich; Richard Helm, Ralph Johnson, John M.
Vlissides. *Padrões de projeto: soluções reutilizáveis de
software orientado a objetos*. Porto Alegre, RS: Bookman, 2005. xii, 364 p.
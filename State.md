## 1. Padrão GOF State
O padrão State, pertencente à categoria GOF tem a seguinte intenção:
```
Permite a um objeto alterar seu comportamento quando o seu 
estado interno muda. O objeto parecerá ter mudado sua classe [1].
```
O padrão State, resolve o problema de objetos que possuem estados e precisam realizar ações que dependem de seu estado atual. Devido à grande recorrência dessa classe de problemas, o padrão pôde também ser incorporado na aplicação do Instituto Pró-vidas. 

### 1.2. Problema e Motivação para uso do State
No contexto do IESPV, um equipamento pode estar disponível para uso, pode estar indisponível por quebra, ou por ter sido emprestado a algum parceiro. Observou-se uma situação potencial para aplicação do padrão State, que modela estas situações como estados e permite a transição entre eles.  

## 2. Modelagem
[[images/padroes/state.png| height=300px]]

## 4. Referências
> [1] Gamma, Erich; Richard Helm, Ralph Johnson, John M.
Vlissides. *Padrões de projeto: soluções reutilizáveis de
software orientado a objetos*. Porto Alegre, RS: Bookman, 2005. xii, 364 p.
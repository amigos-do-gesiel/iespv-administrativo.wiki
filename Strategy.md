## 1. Padrão GOF Strategy
Intenção do padrão Strategy:
```
Definir uma família de algoritmos, encapsular cada uma delas
e torná-las intercambiáveis. Strategy permite que o algoritmo
varie independentemente dos clientes que o utilizam.
```
A intenção do padrão nos direciona a situações de decisão, onde podemos usar estratégias diferentes para resolver uma nova situação. Este é um problema extremamente recorrente e por isso têm-se um padrão de projeto que o soluciona.

### 1.2. Problema e Motivação para uso do Strategy
O problema típico resolvido pelo padrão Strategy foi identificado também no IESPV. Um doador pode doar ao instituto uma quantia em dinheiro, mas também pode doar equipamentos úteis ao mesmo. As duas estratégias para realizar uma doação foram então modeladas e implementadas usando o padrão GOF Strategy.

## 2. Modelagem
[[images/padroes/strategy/DiagramaHeranca.png]]

## 3. Padrões

## 3.1 Como ocorre a escolha da estrategia
![](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/padroes/strategy/select_donation.png)

## 3.2 Cliente e classe com métodos abstratos
![](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/padroes/strategy/donation_statrategy.png)

## 3.3 Classe concreta 
![](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/padroes/strategy/cash_donation.png)

## 3.4 Classe concreta
![](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/padroes/strategy/equipment_donation.png)


## 4. Referências
> [1] Gamma, Erich; Richard Helm, Ralph Johnson, John M.
Vlissides. *Padrões de projeto: soluções reutilizáveis de
software orientado a objetos*. Porto Alegre, RS: Bookman, 2005. xii, 364 p.
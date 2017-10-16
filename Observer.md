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
No Istituto Elos de Solidariedade Pró Vidas, aconteceram episódios de furto de informações por funcionários, essas informações (dados dos doadores), garantem que os mesmos continuam doando para o instituto, os funcionários que furtaram as informações as vendiam para outros instituições para as mesmas tentarem levar o doador para sua instituição, com isso quando tinham sucesso os doadores na maioria das vezes deixam de doar para o IESPV. Pensando nesse problema e com a chegada do software para gestão dos doadores, modelou-se a aplicação para notificar os administradores do instituto caso os secretarios façam login fora do horário de trabalho e permitir a esta bloquear um acesso não autorizado. 

Como o IESPV não tem horário de funcionamento definido, o Padrão observer irá funcionar com alguns criterios que são:

1 - Notificar os Administradores quando um secretário realizar login em dia diferente da liberação do login 
2 - Notificar os Administradores quando um secretário realizar login depois de 6 horas do login liberado

## 2. Modelagem
[[images/padroes/observer.png| height=300px]]

## 3. Implementação

### 3.1 classes Observer e Observable
![observer_observable.jpg](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/padroes/observer_observable.jpg)

### 3.2 Secretario implements Observable

![observable.jpg](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/padroes/observable.jpg)

### 3.3 Administrator implements Observer

![observer.jpg](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/padroes/observer.jpg)

![update_administrator.jpg](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/iespv-administrativo/images/padroes/update_administrator.jpg)

	
## 4. Referências
> [1] Gamma, Erich; Richard Helm, Ralph Johnson, John M.
Vlissides. *Padrões de projeto: soluções reutilizáveis de
software orientado a objetos*. Porto Alegre, RS: Bookman, 2005. xii, 364 p.
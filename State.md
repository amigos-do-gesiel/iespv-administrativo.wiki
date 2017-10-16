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

## 3. Implementação

***EquipmentState - Classe abstrata que molda os estados***

```python
class EquipmentState(PolymorphicModel):

    class meta:
        abstract =True

    def fix_equipment(self):
        raise TypeError("Not possible to fix because the equipment is " + self)

    def borrow_equipment(self,partner):
        raise TypeError("Not passible to borrow because the equipment is " + self)

    def take_back_equipment(self):
        raise TypeError("Not possible to take back because the equipment is "+ self)

    def disable_equipment(self):
        raise TypeError("Not possible to take back because the equipment is "+ self)


```

***Estados da classe***

```python
class BrokenEquipment(EquipmentState):
    broken_date = models.DateField(auto_now=True)
    price_repair = models.FloatField(blank=True,null=True)

    def fix_equipment(self):
        available_equipment = AvailableEquipment()
        available_equipment.save()
        return available_equipment

    def __str__(self):
        return "Broken"

class BorrowedEquipment(EquipmentState):
    borrow_date = models.DateField(auto_now=True)
    partner = models.ForeignKey(Partner)

    def take_back_equipment(self):
        available_equipment = AvailableEquipment()
        available_equipment.save()
        return available_equipment

    def disable_equipment(self):
        broken_equipment = BrokenEquipment()
        broken_equipment.save()
        return broken_equipment

    def __str__(self):
        return "Borrowed"

class AvailableEquipment(EquipmentState):

    def borrow_equipment(self,partner):
        borrowed_equipment = BorrowedEquipment(partner=partner)
        borrowed_equipment.save()
        return borrowed_equipment

    def disable_equipment(self):
        broken_equipment = BrokenEquipment()
        broken_equipment.save()
        return broken_equipment

    def __str__(self):
        return "Available"


``` 
***Classe de Equipamento***

```python
class Equipment(models.Model):
    state = models.ForeignKey(EquipmentState,null=True)
    equipment_name = models.CharField(max_length=30,default="blank")
    date_danation = models.DateField(auto_now=True)

    def start_state(self):
        available = AvailableEquipment()
        available.save()
        self.state = available
        super(Equipment,self).save()

    def fix_equipment(self):
        try:
            previous_state = self.state.fix_equipment()
            (self.state).delete()
            self.state = previous_state
        except TypeError:
            pass

    def borrow_equipment(self, partner):
        try:
            previous_state = self.state.borrow_equipment(partner) 
            (self.state).delete()
            self.state = previous_state
        except TypeError:
            pass

    def take_back_equipment(self):
        try:
            previous_state = self.state.take_back_equipment()
            (self.state).delete()
            self.state = previous_state
        except TypeError:
            pass

    def disable_equipment(self):
        try:
            previous_state = self.state.disable_equipment()
            (self.state).delete()
            self.state = previous_state
            pass
        except TypeError:
            pass
    def __str__(self):
        return self.equipment_name
```

## 4. Referências
> [1] Gamma, Erich; Richard Helm, Ralph Johnson, John M.
Vlissides. *Padrões de projeto: soluções reutilizáveis de
software orientado a objetos*. Porto Alegre, RS: Bookman, 2005. xii, 364 p.
> ```java
> DefaultInventoryBuilder()
> ```  
> Упрощает работу с CustomInventory (реализует патерн "Builder").

.
> ```java 
> InventoryRegister(CustomInventory ci)
> ```  
> Позволяет удобно работать с созданными инвентарями.  
> В будущем будет добавлены UUID для инвентарей.

.
> ```java 
> DefaultInventory(InventoryHolder owner, String title, int size, SlotManager manager)
> ```  
> Реализует интерфейс CustomInventory - является стандартным типом интерфейса.  

.
> ```java 
> DefaultSlotManager(int size)
> ```  
> Реализует интерфейс SlotManager - является стандартным менеджером слотов.  
> Заданные слоты будут по умолчанию активными (setSlots. DefaultInventoryBuilder задаёт слоты за вас).
# In Plans
> - [x] Locked slots  
> Запрещаем пользоваться слотами - тут все просто

> - [x] Drag logic  
> Если провести стаком предметов по слотам, с зажатой ЛКП, то он распределиться поровну между ними. Эта механика не реализована в большинстве плагинов и просто отменяет это действие и игрок не может этого сделать. Эта базовая механика из-за которой и закрутилась вся история

> - [x] Механика Take/Put/Use  
> Если помните, то у наковальни в третий слот нельзя ничего положить, но можно забрать, именно это и подразумевает данная механика  
![image](https://github.com/user-attachments/assets/0663a5a9-b23a-4937-ba60-a03ed645e959)


> - [ ] Shift move logic **[W.I.P]**  

> - [ ] Custom stack size for slot  

> - [ ] Resourcepack generator (somewhere far away)  

> - [ ] Block Item / Default  
> Возможность заполнять заблокированные слоты предметом. У этого предмета будет читаться название, но зато улучшиться механика drag-and-drop (нужно будет вставить гифку, чтобы показать о чем идет речь) 

---

### Se also [images](https://github.com/Werckut/CustomInventoryAPI/wiki/Images-%F0%9F%91%8D)

# Quick start
**With DefaultInventoryBuilder**
```java
InventoryRegister.register(
    new CustomInventoryBuilder()
        .setRows(3)
        .setTitle(ChatColor.WHITE + "Title")
        .setSlots(10, 13)
        .setSlotManager(DefaultSlotManager.class)
        .build()
);
```

**Without DefaultInventoryBuilder**
```java
DefaultSlotManager defaultSlotManager = new DefaultSlotManager(9 * 6);
dsm.setSlots(10, 13);

InventoryRegister.register(
    new DefaultInventory(
        ChatColor.WHITE + "Title",
        9 * 6,
        defaultSlotManager
    )
);
```
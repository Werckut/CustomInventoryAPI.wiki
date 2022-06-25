# In Plans
- [x] Locked slots
- [x] Drag logic
- [ ] Shift move logic **[W.I.P]**
- [ ] Custom stack size for slot
- [ ] Resourcepack generator (somewhere far away)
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
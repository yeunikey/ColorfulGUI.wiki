Dynamic items are used for items that can be updated. For example, you need to update an item that shows the current time.

Dynamic items lose their ability to be updated if the inventory is not updated. You need to specify `updateTime` in the provider constructor.

Let's, create a dynamic object that shows the time:
```java
DynamicItem testItem = colorfulGUI.dynamicItem()
                .material(Material.CLOCK)
                .name("Clock")
                .lore(Arrays.asList(
                        "loading time..."
                ))
                .amount(1)
                .enchant(Enchantment.ARROW_INFINITE, 1)
                .flags(ItemFlag.HIDE_ENCHANTS, ItemFlag.HIDE_ATTRIBUTES)
                .action(event -> {
                    getPlayer().sendMessage("u are clicked me :D");
                })
                .update(event -> {
                    ItemMeta meta = event.getItem().getItemMeta();
                    meta.setLore(Arrays.asList(
                            "Current time: " + LocalDateTime.now().format(DateTimeFormatter.ofPattern("HH:mm:ss"))
                    ));
                    event.getItem().setItemMeta(meta);
                    event.getItem().setAmount(LocalDateTime.now().getSecond());
                }).build();
```
We ended up with an item that, when updated, sets the current time in the description and sets the number of items to seconds.

The full class looks like this:
```java
public class TestInventory extends ColorfulProvider<Gui> {

    public TestInventory(Player player) {
        super(player, 1); // update time - 1 second
    }

    @Override
    public void init() {
        ColorfulGUI colorfulGUI;
        DynamicItem testItem = colorfulGUI.dynamicItem()
                .material(Material.CLOCK)
                .name("Clock")
                .lore(Arrays.asList(
                        "loading time..."
                ))
                .amount(1)
                .enchant(Enchantment.ARROW_INFINITE, 1)
                .flags(ItemFlag.HIDE_ENCHANTS, ItemFlag.HIDE_ATTRIBUTES)
                .action(event -> {
                    getPlayer().sendMessage("u are clicked me :D");
                })
                .update(event -> {
                    ItemMeta meta = event.getItem().getItemMeta();
                    meta.setLore(Arrays.asList(
                            "Current time: " + LocalDateTime.now().format(DateTimeFormatter.ofPattern("HH:mm:ss"))
                    ));
                    event.getItem().setItemMeta(meta);
                    event.getItem().setAmount(LocalDateTime.now().getSecond());
                }).build();
        getGui().addMask(testItem);
    }

    @Override
    public void onClick(InventoryClickEvent event) {
        event.setResult(Event.Result.DENY);
    }

    public static void showGUI(Player player) {
        colorfulGUI.gui()
                .title("Test gui!")
                .rows(5)
                .holder(new TestInventory(player))
                .build();
    }

}
```
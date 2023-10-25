Static items cannot be updated and are used for items that do not require updating description, title and other modifications.

Let's try to create a static object:
```java
        StaticItem testItem = colorfulGUI.staticItem()
                .material(Material.CHEST)
                .name("Test Item")
                .lore(Arrays.asList(
                        "hello world?"
                ))
                .amount(1)
                .enchant(Enchantment.ARROW_INFINITE, 1)
                .flags(ItemFlag.HIDE_ENCHANTS, ItemFlag.HIDE_ATTRIBUTES)
                .action(event -> {
                    getPlayer().sendMessage("u are clicked me :D");
                }).build();
```
**Note:** items are advised to be initialized in the `init()` method

As you can see, in our library, static items are created easily using the item builder helper. Everything has been applied here.

The full class looks like this:
```java
public class TestInventory extends ColorfulProvider<Gui> {

    public TestInventory(Player player) {
        super(player);
    }

    @Override
    public void init() {
        StaticItem testItem = colorfulGUI.staticItem()
                .material(Material.CHEST)
                .name("Test Item")
                .lore(Arrays.asList(
                        "hello world?"
                ))
                .amount(1)
                .enchant(Enchantment.ARROW_INFINITE, 1)
                .flags(ItemFlag.HIDE_ENCHANTS, ItemFlag.HIDE_ATTRIBUTES)
                .action(event -> {
                    getPlayer().sendMessage("u are clicked me :D");
                }).build();
        getGui().addItem(testItem);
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
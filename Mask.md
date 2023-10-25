Masks are used for convenient filling of menus.

The mask for the inventory is set when the inventory is created.

Let's try to create a mask:
```java
    public static void showGUI(Player player) {
        colorfulGUI.gui()
                .title("Test gui!")
                .rows(5)
                .mask(Arrays.asList(
                        "BBBBBBBBB",
                        "BOOOOOOOB",
                        "BOOOOOOOB",
                        "BOOOOOOOB",
                        "BBBBBBBBB"
                ))
                .holder(new TestInventory(player))
                .build();
    }
```
**Note:** if `row` specifies 5, then the height of the mask must also be 5, with a width of 9

Let's now create a static item for the barrier, which will be set to the letter B:
```java
        StaticItem barrierItem = colorfulGUI.staticItem()
                .material(Material.BLACK_STAINED_GLASS_PANE)
                .name("Barrier item")
                .build();
        getGui().addMask("B", barrierItem);
```

As a result, our full class looks like this:
```java
public class TestInventory extends ColorfulProvider<Gui> {

    public TestInventory(Player player) {
        super(player);
    }

    @Override
    public void init() {
        StaticItem barrierItem = colorfulGUI.staticItem()
                .material(Material.BLACK_STAINED_GLASS_PANE)
                .name("Barrier item")
                .build();
        getGui().addMask("B", barrierItem);
    }

    @Override
    public void onClick(InventoryClickEvent event) {
        event.setResult(Event.Result.DENY);
    }

    public static void showGUI(Player player) {
        colorfulGUI.gui()
                .title("Test gui!")
                .rows(5)
                .mask(Arrays.asList(
                        "BBBBBBBBB",
                        "BOOOOOOOB",
                        "BOOOOOOOB",
                        "BOOOOOOOB",
                        "BBBBBBBBB"
                ))
                .holder(new TestInventory(player))
                .build();
    }

}
```
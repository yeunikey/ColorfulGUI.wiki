An example of a simple menu that shows player information with a mask applied.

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

        StaticItem infoItem = colorfulGUI.staticItem()
                .material(Material.BOOK)
                .name("Player information")
                .lore(Arrays.asList(
                        "UUID: " + getPlayer().getUniqueId().toString(),
                        "Nickname: " + getPlayer().getName(),
                        "Health: " + getPlayer().getHealth(),
                        "Is op: " + (getPlayer().isOp() ? "Yes" : "No")
                ))
                .build();
        getGui().addMask("H", infoItem);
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
                        "BOOOHOOOB",
                        "BOOOOOOOB",
                        "BBBBBBBBB"
                ))
                .holder(new TestInventory(player))
                .build();
    }

}
```
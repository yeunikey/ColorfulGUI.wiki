Menu that shows the current time.

```java
public class TestInventory extends ColorfulProvider<Gui> {

    public TestInventory(Player player) {
        super(player, 1); // update time 1 seconds
    }

    @Override
    public void init() {
        StaticItem barrierItem = colorfulGUI.staticItem()
                .material(Material.BLACK_STAINED_GLASS_PANE)
                .name("Barrier item")
                .build();
        getGui().addMask("B", barrierItem);

        DynamicItem clockItem = colorfulGUI.dynamicItem()
                .material(Material.CLOCK)
                .name("Clock")
                .lore(Arrays.asList(
                        "loading time..."
                ))
                .update(event -> {
                    ItemMeta meta = event.getItem().getItemMeta();
                    meta.setLore(Arrays.asList(
                            "Current time: " + LocalDateTime.now().format(DateTimeFormatter.ofPattern("HH:mm:ss"))
                    ));
                    event.getItem().setItemMeta(meta);
                    event.getItem().setAmount(LocalDateTime.now().getSecond());
                })
                .build();
        getGui().addMask("C", clockItem);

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
                        "BOOOCOOOB",
                        "BOOOOOOOB",
                        "BBBBBBBBB"
                ))
                .holder(new TestInventory(player))
                .build();
    }

}

```
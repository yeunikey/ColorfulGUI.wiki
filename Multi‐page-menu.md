Multi-page menu that shows a list of all players online, if players don't fit on a page they will be moved to another:

```java
public class TestInventory extends ColorfulProvider<PaginatedGui> {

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

        StaticItem nextItem = colorfulGUI.staticItem()
                .material(Material.LIME_STAINED_GLASS_PANE)
                .name("Next page")
                .action(event -> {
                    getGui().next();
                })
                .build();
        getGui().addMask("N", nextItem);

        StaticItem prevItem = colorfulGUI.staticItem()
                .material(Material.RED_STAINED_GLASS_PANE)
                .name("Prev page")
                .action(event -> {
                    getGui().previous();
                })
                .build();
        getGui().addMask("P", prevItem);

        for (Player player : Bukkit.getOnlinePlayers()) {
            StaticItem infoItem = colorfulGUI.staticItem()
                    .material(Material.PLAYER_HEAD)
                    .skull(player)
                    .name("Player information")
                    .lore(Arrays.asList(
                            "UUID: " + player.getUniqueId().toString(),
                            "Nickname: " + player.getName(),
                            "Health: " + player.getHealth(),
                            "Is op: " + (player.isOp() ? "Yes" : "No")
                    ))
                    .build();
            getGui().addItem(infoItem);
        }
    }

    @Override
    public void onClick(InventoryClickEvent event) {
        event.setResult(Event.Result.DENY);
    }

    public static void showGUI(Player player) {
        colorfulGUI.paginated()
                .title("Test gui!")
                .rows(5)
                .mask(Arrays.asList(
                        "BBBBBBBBB",
                        "BOOOOOOOB",
                        "BOOOOOOOB",
                        "BOOOOOOOB",
                        "PBBBBBBBN"
                ))
                .holder(new TestInventory(player))
                .build();
    }

}
```
```java
package me.xflyiwnl.testplugin;

import me.xflyiwnl.colorfulgui.ColorfulGUI;
import me.xflyiwnl.colorfulgui.object.DynamicItem;
import me.xflyiwnl.colorfulgui.object.Gui;
import me.xflyiwnl.colorfulgui.object.StaticItem;
import me.xflyiwnl.colorfulgui.provider.ColorfulProvider;
import org.bukkit.Material;
import org.bukkit.entity.Player;
import org.bukkit.event.Event;
import org.bukkit.event.inventory.InventoryClickEvent;
import org.bukkit.inventory.meta.ItemMeta;

import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.Arrays;

public class TestInventory extends ColorfulProvider<Gui> {

    public TestInventory(Player player) {
        super(player);
    }

    private int clicksCount = 15;

    @Override
    public void init() {
        StaticItem staticItem = TestPlugin.getInstance().getColorfulGUI().staticItem()
                .material(Material.CLOCK)
                .name("Clicks to delete - " + clicksCount)
                .action(e -> {
                    clicksCount--;

                    e.getCurrentItem().builder()
                            .name("Clicks to delete - " + clicksCount)
                            .build();

                    getGui().updateItem(e.getCurrentItem());

                    if (clicksCount <= 0) {
                        getGui().removeItem(e.getCurrentItem());
                    }

                })
                .build();
        getGui().addMask("A", staticItem);
    }

    @Override
    public void onClick(InventoryClickEvent event) {
        event.setResult(Event.Result.DENY);
    }

    public static void showGUI(Player player) {
        TestPlugin.getInstance().getColorfulGUI().gui()
                .title("Clicker gui!")
                .rows(5)
                .mask(Arrays.asList(
                        "BBBBBBBBB",
                        "BBBBBBBBB",
                        "BBBBABBBB",
                        "BBBBBBBBB",
                        "BBBBBBBBB"
                ))
                .holder(new TestInventory(player))
                .build();
    }

}

```
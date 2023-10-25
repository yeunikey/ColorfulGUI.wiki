Listeners are needed to listen to events and perform actions based on the event.

The `ColorfulProvider<?>` class is responsible for the listeners.

A list of all attendees at this time:
 * **onClick(InventoryClickEvent)** - is called when the player clicks on the inventory
 * **onOpen(InventoryOpenEvent)** - is called when the player opens the inventory
 * **onClose(InventoryCloseEvent)** - is called when the player closes the inventory
 * **onDrag(InventoryDragEvent)** - is called when the player drags an item in their cursor across the inventory
 * **update()** - is called when the inventory is updated (doesn't work when you don't have `updateTime` specified in the constructor)

Let's try to use one of the listeners:
```java
    @Override
    public void onClick(InventoryClickEvent event) {
        event.setResult(Event.Result.DENY);
    }
```
Rejects the result when clicking on the inventory

Let's try to create an inventory provider and initialize it by adding one static item and then add a listener:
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
                        "hello world mode?"
                )).build();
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
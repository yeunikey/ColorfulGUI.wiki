A multi-page menu is used when you have many items that don't fit in a one-page menu.

It is announced in the provider in this way: `ColorfulProvider<PaginatedGui>`.

To move between pages, use: `getGui().next()` to move to the next page and `getGui().previous()` to move to the previous page.

Let's look at examples of its use, create a static item that directs the player to the next page when clicked:
```java
        StaticItem nextItem = colorfulGUI.staticItem()
                .material(Material.ARROW)
                .name("Next page")
                .lore(Arrays.asList(
                        "change current page to next"
                ))
                .action(event -> {
                    getGui().next();
                }).build();
```
And so we have created a static item that redirects the player to the next page when they click on it, you can do the same with `getGui().previous()`. The item is initialized in the `init()` method
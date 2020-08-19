## Option 1: Use FMGInvSys's implementation

FMGInvSys already provides an inventory menu implementation. Its C++ base class is `UFMGInvSysInventoryMenu`, and its blueprint subclass is `WBP_InventoryMenu`. You do still have the freedom of tweaking the provided `WBP_InventoryMenu`. Mainly, you can change the layout and appearance. If you plan to avoid modifying the plugin directly, due to the [caution](https://github.com/FreemanMakesGames/FMGInvSys/wiki/Overview#caution-on-modifying-and-updating-the-plugin), you can make a copy of `WBP_InventoryMenu` outside of the plugin, or make your own blueprint subclass of `UFMGInvSysInventoryMenu`. Both options should be fine when the plugin gets updated. Only regular maintenance on the inheritance may be needed.

## Option 2: Use your own implementation

Since the inventory menu is regarded as an integral part of the inventory system, at least in the case of FMGInvSys, a lot of work was put into implementing `UFMGInvSysInventoryMenu`. In addition to setting up buttons, texts, and containers that hold item icons, it also handles things like reactivity, which means when data (inventory) change, the display (inventory menu) changes accordingly.

If you decide to write your own inventory menu, it looks like you'll be benefiting from the plugin less, and need to do a lot of work yourself. However, it is recognized that FMGInvSys's inventory menu may not always meet a project's need. For example, `WBP_InventoryMenu` shows item usage buttons, and item description on the side, while you may want them to show at cursor position.

Studying the `UFMGInvSysInventoryMenu` class should help your implementation get started. You can also copy the code, and make small incremental changes at first. At this point though, I don't have plan to write a complete document on how to write an inventory menu for FMGInvSys, unless the demand becomes high.


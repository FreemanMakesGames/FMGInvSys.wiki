An important part of the inventory system, is the inventory menu UI. In the [previous article](https://github.com/FreemanMakesGames/FMGInvSys/wiki/Setting-up-input-and-character), we bound an input named "OpenInventory", which is supposed to display the inventory menu. In this article, let's look at how the inventory menu is set up.

## Option 1: Use FMGInvSys's implementation

FMGInvSys already provides an inventory menu implementation. Its C++ base class is `UFMGInvSysInventoryMenu`, and its blueprint subclass is `WBP_InventoryMenu`. If you are also using FMGInvSys's player controller `BP_BasicPlayerController`, it already has a property named "Inventory Menu Class" that points to `WBP_InventoryMenu`. It also binds the input in `SetupInputComponent`, and creates the inventory menu widget in `BeginPlay`. So when you play the game, and do whatever input you've bound to "OpenInventory", inventory menu will be opened.

If you are not using FMGInvSys's player controller, then what you need to do is similar to what it does. Namely, point to the inventory menu class, binds an input to a method that displays the menu, and creates the menu widget at some point after the game starts.

You do still have the freedom of tweaking the provided `WBP_InventoryMenu`. Mainly, you can change the layout and appearance. However, modifying the plugin directly does need extra [caution](https://github.com/FreemanMakesGames/FMGInvSys/wiki/Be-careful-when-modifying-the-plugin-directly). But it's also possible to just make a copy of `WBP_InventoryMenu` and put it outside of the plugin.

You can make your own blueprint subclass of `UFMGInvSysInventoryMenu` too. However, since the blueprint subclass is mostly a visual wrapper,  I don't think your blueprint will be much different from `WBP_InventoryMenu`.

## Option 2: Use your own implementation

Since the inventory menu is regarded as an integral part of the inventory system, at least in the case of FMGInvSys, a lot of work was put into implementing `UFMGInvSysInventoryMenu`. In addition to setting up buttons, texts, and containers that hold item icons, it also handles things like reactivity, which means when data (inventory) change, the display (inventory menu) change accordingly.

If you decide to write your own inventory menu, it looks like you'll be benefiting from the plugin less, and need to do a lot of work yourself. However, it is recognized that FMGInvSys's inventory menu may not always meet a project's need. For example, `WBP_InventoryMenu` shows item usage buttons, and item description on the side, while you may want them to show at cursor position. It may be easier if you make a copy of `UFMGInvSysInventoryMenu` class, and make small changes to it when starting out. At this point though, I don't have plan to write a complete document on how to write an inventory menu for FMGInvSys, unless the demand becomes high.


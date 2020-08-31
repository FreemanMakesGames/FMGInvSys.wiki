## Option 1: Use FMGInvSys's implementation

FMGInvSys already provides an inventory menu implementation. Its C++ base class is `UFMGInvSysInventoryMenu`, and its widget blueprint subclass is `WBP_FMGInvSysInventoryMenu`. The main objective here is to use a widget blueprint that inherits from `UFMGInvSysInventoryMenu`. [Caution and strategies](https://github.com/FreemanMakesGames/FMGInvSys/wiki/Overview#caution-on-modifying-and-updating-the-plugin) are already discussed earlier. Here are some additional tips:

1. If you are making a widget blueprint subclass of `UFMGInvSysInventoryMenu` from scratch, `UFMGInvSysInventoryMenu` has required quite a few widgets to be present, through the `meta = ( BindWidget )` specifier in the `UPROPERTY` macro. So make sure your widget blueprint has them.
2. If your widget blueprint inherits directly from `UFMGInvSysInventoryMenu`, the functionalities you add there will only be visible in blueprint, not C++. Optionally, you can create a C++ subclass of `UFMGInvSysInventoryMenu` "in the middle", and add functionalities in the C++ subclass, which can be accessed both from blueprints and C++.
3. Remember to specify the "Item Clicker Class" and "Item Usage Button Class" in your widget blueprint. These are 2 UPROPERTIES from `UFMGInvSysInventoryMenu`. For each property, the drop down menu will at least show FMGInvSys's implementation, which are prefixed by `WBP_FMGInvSys...`

## Option 2: Write your own C++ implementation

It is recognized that the underlying mechanics of FMGInvSys's inventory menu may not always meet a project's need. For example, it shows item usage buttons, and item description on the side, while you may want them to show at cursor position. FMGInvSys's implementation of an inventory menu is pretty robust. If you decide to make your own, the amount of work will be much more, but hopefully not overwhelming.

Maybe the first thing you should look at is the `OnItemCoresUpdated` event in `UFMGInvSysInventory`. It's fired when an item is added or removed from the inventory, so your inventory menu should listen to it, and update the display accordingly. You'll also need to know how an "item clicker" works, which is coded in `UFMGInvSysItemClicker`. In short, it's a widget that holds a button, which accepts mouse-clicks from the player. It also has a slot, which holds "item widgets". Item widgets are briefly covered when we were [creating items](https://github.com/FreemanMakesGames/FMGInvSys/wiki/Creating-a-new-item). The remaining tasks are probably just adding item clickers to or remove them from various containers, and setting up UI elements like buttons and texts.

A side note is that you won't be able to use FMGInvSys's player controller if you write your own C++ inventory menu, because FMGInvSys's player controller's "Inventory Menu Class" property can only be of type `UFMGInvSysInventoryMenu`. Changing its type directly in plugin's source code won't work either, as things from a plugin can't depend on things from a project.

As always, studying the source code along the way should help you. You can also copy code from FMGInvSys, and make small incremental changes to it. At this point though, I don't have plan to write a complete document on how to write an inventory menu for FMGInvSys, unless the demand becomes high.

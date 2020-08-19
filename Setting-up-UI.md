## Option 1: Use FMGInvSys's implementation

FMGInvSys already provides an inventory menu implementation. Its C++ base class is `UFMGInvSysInventoryMenu`, and its blueprint subclass is `WBP_InventoryMenu`. You do still have the freedom of tweaking the provided `WBP_InventoryMenu`. Mainly, you can change the layout and appearance.

If you need to make changes to `WBP_InventoryMenu`, due to the [complications of plugin update](https://github.com/FreemanMakesGames/FMGInvSys/wiki/Overview#caution-on-modifying-and-updating-the-plugin) mentioned before, it is recommended that you make a copy of it outside of the plugin when starting out. It is recognized that making a duplicate `WBP_InventoryMenu` is not ideal. The drawback is that if a new version of the plugin comes with a new and improved `WBP_InventoryMenu`, the plugin's user won't be able to use it, without abandoning or re-applying their modifications on the older `WBP_InventoryMenu`. Workarounds are sought after for this problem.

## Option 2: Inherit from `UFMGInvSysInventoryMenu` in blueprint

You can make your own widget blueprint that inherits from `UFMGInvSysInventoryMenu`. The C++ class has required quite a few widgets to be present, through the `meta = ( BindWidget )` specifier in the `UPROPERTY` macro. So make sure your widget blueprint has them. If you follow this option, you may add functionalities in the widget blueprint, but they can probably only be called from other blueprints. C++ code may not be aware of them.

## Option 3: Inherit from `UFMGInvSysInventoryMenu` in C++

You can create a C++ subclass of `UFMGInvSysInventoryMenu`, and add functionalities in the subclass. These added functionalities can be accessed both from blueprints and C++. Then for the visual part, create a widget blueprint subclass of your C++ subclass.

### A note about overriding base methods

The previous options allow you to add functionalities. But most of the methods in `UFMGInvSysInventoryMenu` can't be overriden. The plugin author has briefly attempted to make almost all methods `BlueprintNativeEvent` with virtual C++ implementations. But it turned out to require code change that's more than trivial. If you are finding the ability of overriding beneficial, you can change the the declaration of base methods so that they can be overriden in C++ or in blueprint. Let the author know about your use case, if you want overriding to be considered for future updates.

## Option 4: Write your own C++ implementation

Since the inventory menu is regarded as an integral part of the inventory system, at least in the case of FMGInvSys, a lot of work was put into implementing `UFMGInvSysInventoryMenu`. In addition to setting up buttons, texts, and containers that hold item icons, it also handles things like reactivity, which means when data (inventory) change, the display (inventory menu) changes accordingly.

If you decide to write your own inventory menu, it looks like you'll be benefiting from the plugin less, and need to do a lot of work yourself. However, it is recognized that FMGInvSys's inventory menu may not always meet a project's need. For example, `WBP_InventoryMenu` shows item usage buttons, and item description on the side, while you may want them to show at cursor position.

Studying the `UFMGInvSysInventoryMenu` class should help your implementation get started. You can also copy the code, and make small incremental changes at first. At this point though, I don't have plan to write a complete document on how to write an inventory menu for FMGInvSys, unless the demand becomes high.


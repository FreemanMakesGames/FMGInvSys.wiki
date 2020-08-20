## Option 1: Use FMGInvSys's implementation

FMGInvSys already provides an inventory menu implementation. Its C++ base class is `UFMGInvSysInventoryMenu`, and its widget blueprint subclass is `WBP_InventoryMenu`. You do still have the freedom of tweaking the provided `WBP_InventoryMenu`. Mainly, you can change the layout and appearance.

If you need to make changes to `WBP_InventoryMenu`, due to the [complications of plugin update](https://github.com/FreemanMakesGames/FMGInvSys/wiki/Overview#caution-on-modifying-and-updating-the-plugin) mentioned before, it is recommended that you make a copy of it outside of the plugin when starting out<sup>1</sup>.

The main objective here is to make a widget blueprint that inherits from `UFMGInvSysInventoryMenu`. Making a copy of `WBP_Inventory`, in essence, does exactly that, but with a visual setup provided by FMGInvSys. If you are making your own widget blueprint subclass from scratch, know that `UFMGInvSysInventoryMenu` has required quite a few widgets to be present, through the `meta = ( BindWidget )` specifier in the `UPROPERTY` macro. So make sure your widget blueprint has them.

You can add functionalities in your widget blueprint. But they'll only be visible in blueprint, not C++. Optionally, you can create a C++ subclass of `UFMGInvSysInventoryMenu` "in the middle", and add functionalities in the C++ subclass, which can be accessed both from blueprints and C++. Then for the visual part, create a widget blueprint subclass of your C++ subclass.

Finally, remember to specify the "Item Clicker Class" and "Item Usage Button Class" in the widget blueprint. These are 2 UPROPERTIES from `UFMGInvSysInventoryMenu`. For each property, the drop down menu will at least show FMGInvSys's implementation. Choose the option prefixed by `WBP_`.

For overriding FMGInvSys's implementation, please refer to this footnote<sup>2</sup>.

## Option 2: Write your own C++ implementation

It is recognized that FMGInvSys's inventory menu may not always meet a project's need. For example, `WBP_InventoryMenu` shows item usage buttons, and item description on the side, while you may want them to show at cursor position. FMGInvSys's implementation of an inventory menu is pretty robust. The amount of work to make your own will be much more, but hopefully not overwhelming.

Maybe the first thing you should look at is the `OnItemCoresUpdated` event in `UFMGInvSysInventory`. It's fired when an item is added or removed from the inventory, so your inventory menu should listen to it, and update the display accordingly. You'll also need to know how an "item clicker" works, which is coded in `UFMGInvSysItemClicker`. In short, it's a widget that holds a button, which accepts mouse-clicks from the player. It also has a slot, which holds "item widgets". Item widgets are briefly covered when we were [creating items](https://github.com/FreemanMakesGames/FMGInvSys/wiki/Creating-a-new-item). The remaining tasks are probably just adding item clickers to or remove them from various containers, and setting up UI elements like buttons and texts.

A side note is that you won't be able to use FMGInvSys's player controller if you write your own C++ inventory menu, because FMGInvSys's player controller's "Inventory Menu Class" property can only be of type `UFMGInvSysInventoryMenu`. Changing its type directly in plugin's source code won't work either, as things from a plugin can't depend on things from a project.

As always, studying the source code along the way should help you. You can also copy code from FMGInvSys, and make small incremental changes to it. At this point though, I don't have plan to write a complete document on how to write an inventory menu for FMGInvSys, unless the demand becomes high.


---

<sup>1</sup> It is recognized that if the plugin user wants to keep adhering to FMGInvSys's provided implementation, and preserve their own modifications to it across plugin updates, making a duplicate `WBP_InventoryMenu` is not ideal. This is because if a new version of the plugin comes with a new and improved `WBP_InventoryMenu`, the plugin's user won't be able to use it, without abandoning or re-applying their modifications on the older `WBP_InventoryMenu`. Workarounds are sought after for this problem.

<sup>2</sup> You can add functionalities on top of FMGInvSys's implementation. But most of the methods in `UFMGInvSysInventoryMenu` can't be overriden. The plugin author has briefly attempted to make almost all methods `BlueprintNativeEvent` with virtual C++ implementations. But it turned out to require code change that's more than trivial. If you are finding the ability of overriding beneficial, you can change the declaration of base methods so that they can be overriden in C++ or in blueprint. The author would like to hear about your use case, and consider supporting overrides for future updates.

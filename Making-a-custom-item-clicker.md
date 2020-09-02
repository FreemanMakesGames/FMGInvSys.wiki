FMGInvSys provides an item clicker `WBP_FMGInvSysItemClicker`. By default it's shared by all items. But you can make your own ones.

### Creating the widget blueprint

It's easier to start by making a copy of `WBP_FMGInvSysItemClicker` outside of the plugin, because it comes with some animations for highlighting various actions. Skip to the next section if you are making a copy.

To make your own item clicker from scratch, first create a widget blueprint. If the item clicker is to be shared among common items, name it something like `WBP_ItemClicker`. If it's for a special item, name it something like `WBP_<ItemName>`. Re-parent it to `FMGInvSysItemClicker`, the C++ base class, not the blueprint one. As the compiler shows, we need to add a button, and name it `Clicker`. The button will both display the item icon, and accept player's mouse click. We also need to add a text block, and name it `Text_Count`. The text will display the number of items in this stack.

### Customization

Customization is where you have a great deal of freedom.

For a starting point, let's take a look at `WBP_FMGInvSysItemClicker`. In the Graph Editing Mode, you can see it overrides various methods from the C++ base class `UFMGInvSysItemClicker`. Combined with new widgets added in the blueprint, and animations, 
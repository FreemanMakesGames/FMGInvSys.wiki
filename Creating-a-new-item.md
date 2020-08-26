The use of FMGInvSys starts with creating items that can work with it. In this article we take a blue gem item as an example.

An item needs 3 pieces of assets. It's a good idea to create a directory for each item.

### Item

For the first asset, create a blueprint class that inherits from `FMGInvSysItem`. Name it something like `BP_BlueGem`. In C++, `AFMGInvSysItem` inherits from `AActor`. So this blueprint class will be the physical representation of the item in the world. Typically we'll give it a mesh, and whatever else that's needed to make it look good in the world.

### Item core

For the second asset, create a blueprint class that inherits from `FMGInvSysItemCore`. Name it something like `BP_BlueGemCore`. `UFMGInvSysItemCore` inherits from `UObject`. It contains the info of this item, and exists without a physical form in the world.

### Item clicker

An item needs an "item clicker", which can be thought of as the item's 2D icon, and is the item's visual representation in the inventory menu. It's called a "clicker" because it also requires a button, so the player can click on it. You have the option to make your own item clicker, which is covered later. For now, we'll be using a default one, already provided by FMGInvSys.

---

Now we need to configure these assets. Open `BP_BlueGem` again. The blueprint class has a property "Item Core Class", under category "FMGInvSys". Point it to `BP_BlueGemCore`.

Open `BP_BlueGemCore`, point "Item Class" to `BP_BlueGem`, and point "Item Clicker Class" to `WBP_FMGInvSysItemClicker`. Also, assign an icon to the "Icon" property<sup>1</sup>. FMGInvSys will automatically put this icon onto the item clicker's button.

At this point, we've created an item that can work with FMGInvSys. Feel free to drag `BP_BlueGem` into the level.

---

<sup>1</sup> The exact type is `UTexture2D`.

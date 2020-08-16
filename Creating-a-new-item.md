The use of FMGInvSys starts with creating items that can work with it. In this article we take a blue gem item as an example.

Creating a new item requires the creation of 3 pieces of assets. It's a good idea to create a directory for each item.

For the first asset, create a blueprint class that inherits from `FMGInvSysItem`. Name it something like `BP_BlueGem`. `AFMGInvSysItem`, in C++, inherits from `AActor`. So this blueprint class will be the physical representation of the item in the world. Typically we'll give it a mesh, and whatever else that's needed to make it look good in the world.

For the second asset, create a blueprint class that inherits from `FMGInvSysItemCore`. Name it something like `BP_BlueGemCore`. `UFMGInvSysItemCore` inherits from `UObject`. It contains the info of this item, and exists without a physical form in the world.

For the third asset, create a __widget__ blueprint. Name it something like `WBP_BlueGem`. Re-parent it to `FMGInvSysItemWidget`. As the compiler shows, we need to add an image widget, and name it `Image_Icon`. The purpose of this widget blueprint is to give the item a representation in the inventory menu UI. So really, how it's laid out depends on your project's need. For the UI in the demo videos, I made `Image_Icon` 150x150, anchor set at the center, alignment set to (0.5, 0.5), and sized to content. This gives the item a square icon in the inventory menu UI.

Now we need to configure these assets. Open `BP_BlueGem` again. The blueprint class has a property "Item Core Class", under category "FMGInvSys". Point it to `BP_BlueGemCore`.

Open `BP_BlueGemCore`, point "Item Class" to `BP_BlueGem`, and point "Item Widget Class" to `WBP_BlueGem`.

At this point, we've created an item that can work with FMGInvSys. Feel free to drag `BP_BlueGem` into the level.






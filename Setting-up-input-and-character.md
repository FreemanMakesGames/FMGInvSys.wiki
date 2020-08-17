So far, the docs here have been assuming that the user of the plugin already has some character, that can roam the world, collect items, and open up the inventory menu. However that may not be the case. In this article, let's look at how to set up a character that can work with FMGInvSys.

### Option 1: Use what's provided by FMGInvSys
FMGInvSys actually comes with a basic character class, named `BP_FMGInvSysCharacter`, under `FMGInvSys Content` in Content Browser. `BP_FMGInvSysCharacter` is based on the character from Unreal's third person template. If your project also starts from that template, maybe the input bindings are already set up. If not, you may need to set up basic input for character's movement.

There are 2 additional input we need to set up for inventory actions. Go to Project Settings, Input, Bindings, Action Mappings. Add 2 entries, named `CollectItem` and `OpenInventory`. Set their values however you want. Note the latter entry is for opening the inventory menu.

`BP_FMGInvSysCharacter` also has a property named "Item Collection Range", under the category "FMGInvSys". This specifies the radius within which the character can collect items.

Telling the game to use `BP_FMGInvSysCharacter` is fairly straightforward. Either set the "Default Pawn Class" in your game mode to `BP_FMGInvSysCharacter`, and put a `Player Start` actor in the level; or drag `BP_FMGInvSysCharacter` into the level, and manually possess it later in your project's code.

### Option 2: Make your own
Of course, you are not bound to use the character from FMGInvSys. To make your own character work with FMGInvSys however, it's helpful to look at how FMGInvSys's character is implemented. FMGInvSys's C++ source code is located under `Plugins/FMGInvSys/Source/FMGInvSys/`. Examine the class `AFMGInvSysCharacter`. You'll see most of the functionalities are programmed to `UFMGInvSysInventory`'s API. For example, collecting item is implemented in `AFMGInvSysCharacter::Server_CollectItem_Implementation`. It simply finds adjacent `AFMGInvSysItem` actors within item collection range, gets their item cores, adds the item cores to the inventory by calling `UFMGInvSysInventory::AddItem`, and finally destroys the item's physical form from the world.
So far, the docs here have been assuming that the user of the plugin already has some character, that can roam the world, collect items, and open up the inventory menu. However that may not be the case. In this article, let's look at how to set up a character that can work with FMGInvSys.

FMGInvSys actually comes with a basic character class, named `BP_FMGInvSysCharacter`, under `FMGInvSys Content` in Content Browser. It can collect, combine, dismantle, drop, destroy, and even equip items. You do have options though.

### Option 1: Use what's provided by FMGInvSys
`BP_FMGInvSysCharacter` is based on the character from Unreal's third person template. You need to set up basic input for character's movement, unless your project also starts from Unreal's third person template. Refer to the C++ method `AFMGInvSysCharacter::SetupPlayerInputComponent`, to see what input needs to be set up.

There are 2 additional input we need to set up for inventory actions. Go to Project Settings -> Input -> Bindings -> Action Mappings. Add 2 entries, named `CollectItem` and `OpenInventory`. Set their values however you want. Note the latter entry is for opening the inventory menu.

`BP_FMGInvSysCharacter` also has a property named "Item Collection Range", under the category "FMGInvSys". This specifies the radius within which the character can collect items.

Telling the game to use `BP_FMGInvSysCharacter` is fairly straightforward. Either set the "Default Pawn Class" in your game mode to `BP_FMGInvSysCharacter`, and put a `Player Start` actor in the level; or drag `BP_FMGInvSysCharacter` into the level, and manually possess it later in your project's code.

### Option 2: Use your own character
Of course, you are not bound to use the character from FMGInvSys. Maybe you already have a character class in your project. To make your own character work with FMGInvSys however, it's helpful to look at how FMGInvSys's character is implemented. In its C++ base class `AFMGInvSysCharacter`, you'll see most of the functionalities are programmed to `UFMGInvSysInventory`'s API. For example, collecting item is implemented in `AFMGInvSysCharacter::Server_CollectItem_Implementation`. It simply finds adjacent `AFMGInvSysItem` actors within item collection range, gets their item cores, adds the item cores to the inventory by calling `UFMGInvSysInventory::AddItem`, and finally destroys the items' physical forms from the world.

The example of item collecting happens when character interacts with the world. However, do know that inventory actions can also come from inventory menu. Take a look at `AFMGInvSysCharacter::ApplyItemUsage`. This method is called by `UFMGInvSysInventoryMenu`, which passes the target item core, and specific item usage. A big switch tree "maps" different item usages to different handler methods. You are recommended to understand the article on item usages as well.

Using your own character is more complicated, but also more flexible. You can have new ways of how the character interacts with items. Maybe you'll add a method that allows character to heal from items. Maybe the character will collect one item at a time, instead of all items within range. You can also skip some functionalities that are implemented in FMGInvSys's character. Lastly, it's also okay to just grab the code in `AFMGInvSysCharacter`, and put it in your own character class.

After you've written code in your own character class, that calls `UFMGInvSysInventory`'s API, don't forget to set up input bindings.

### About expanding on FMGInvSys's character
It's tempting to start from using `BP_FMGInvSysCharacter`, and then write more functionalities to it. Please read the caution on modifying the plugin directly [here](https://github.com/FreemanMakesGames/FMGInvSys/wiki/Be-careful-when-modifying-the-plugin-directly). An alternative is to copy the code from `AFMGInvSysCharacter` into your own character class.

---
At this point, you'll have a character that can navigate the world, collect FMGInvSys items, and interact with them!



## Intro

Having an inventory system implies a character that can collect and drop items, as well as player's ability to open up an inventory menu to examine their current controlled character's inventory. In this article let's look at how to set those up.

Here's a good document on how input works in Unreal: https://docs.unrealengine.com/en-US/Gameplay/Input/index.html

## Option 1: Use [prototypes](https://github.com/FreemanMakesGames/FMGInvSys/wiki/Overview#the-prototypes)

It's probably easier to try out the prototypes first, just to see how things work. Using the prototypes mostly boils down to binding inputs, and setting default classes for the game mode.

### Game mode

There's a prototype game mode `BP_FMGInvSysGameMode`. It specifies to use the prototype player controller and the prototype character. It also creates an item combiner in `StartPlay`. You do need to specify the "Item Combiner Class". For now, just set it to be `FMGInvSysItemCombiner`, to prevent an `ensure` assertion.

### Player controller

There's a prototype player controller `BP_FMGInvSysPlayerController`. If you are using it, you'll need to add an input action named "OpenInventory". This is required by the code at `AFMGInvSysPlayerController::SetupInputComponent`. This action toggles the inventory menu.

### Character

There's an example character `BP_FMGInvSysCharacter`. It can collect, combine, dismantle, drop, destroy, and even equip items. `BP_FMGInvSysCharacter` is based on the character from Unreal's third person template. You need to set up basic input for character's movement, unless your project also starts from Unreal's third person template. Navigate to the C++ method `AFMGInvSysCharacter::SetupPlayerInputComponent`. You'll find what input need to be set up. Besides input for movement, you'll also need to add an input action named "CollectItem", as shown in `SetupPlayerInputComponent`.

`BP_FMGInvSysCharacter` has a property named "Item Collection Range", under the category "FMGInvSys". This specifies the radius within which the character can collect items.

Telling the game to use `BP_FMGInvSysCharacter` is fairly straightforward. Either set the "Default Pawn Class" in your game mode to `BP_FMGInvSysCharacter`, and put a `Player Start` actor in the level; or drag `BP_FMGInvSysCharacter` into the level, and manually possess it later in your project's code.


## Option 2: Use your own implementations

### Character

After you've tried out the prototype character, you may want to adapt your own character to use FMGInvSys. First thing you need to remember to do is to make sure your character implements the `IFMGInvSysInventoryOwner` C++ interface. Just as importantly, add an `FMGInvSysInventory` C++ component to your character<sup>1</sup>.

To make your own character work with FMGInvSys however, it's helpful to look at how FMGInvSys's character is implemented.

**The principle is very simple: Programme to `UFMGInvSysInventory`'s methods of adding and removing items.**

For a concrete example, collecting item is implemented in `AFMGInvSysCharacter::Server_CollectItem_Implementation`. It simply finds adjacent `AFMGInvSysItem` actors within item collection range, gets their item cores, adds the item cores to the inventory by calling `UFMGInvSysInventory::AddItem`, and finally destroys the items' physical forms from the world.

The example of item collecting happens when character interacts with the world. However, know that item usages come from inventory menu. Setting up item usages is described in [this article](https://github.com/FreemanMakesGames/FMGInvSys/wiki/Setting-up-item-usages) later.

Keep in mind that it's also okay to just grab the code from the prototype character and put it in your own classes.

Finally, don't forget to set up input bindings.

### Input to open the inventory menu

FMGInvSys's player controller specifies an inventory menu class, creates it when the game starts, and sets it up for the player's current controlled character. It also binds an input action to a method that toggles the display of the inventory menu. If you are not using FMGInvSys's player controller, then these are what you need to implement yourself.


---

<sup>1</sup> There is a `BP_FMGInvSysInventory`. Don't use it. When making the plugin, it's one of those blueprint asset that keeps having an unknown reference in the memory, but won't say where and cause bugs when it's force-deleted.
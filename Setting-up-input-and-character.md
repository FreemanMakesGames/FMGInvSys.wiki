## Intro

Having an inventory system implies a character that can collect and drop items, as well as player's ability to open up an inventory menu to examine their current controlled character's inventory. In this article let's look at how to set those up.

Here's a good document on how input works in Unreal: https://docs.unrealengine.com/en-US/Gameplay/Input/index.html

FMGInvSys actually comes with some example classes, under `FMGInvSys Content` in Content Browser. You do have the options of using or not using them, and the complications are already described [here](https://github.com/FreemanMakesGames/FMGInvSys/wiki/Overview#complications) in the overview.

## Option 1: Use FMGInvSys's implementations

### Player controller
There's an example player controller `BP_BasicPlayerController`. If you are using it, you'll need to add an input action named "OpenInventory". This is required by the code at `AFMGInvSysPlayerController::SetupInputComponent`.

### Character
There's an example character `BP_FMGInvSysCharacter`. It can collect, combine, dismantle, drop, destroy, and even equip items. `BP_FMGInvSysCharacter` is based on the character from Unreal's third person template. You need to set up basic input for character's movement, unless your project also starts from Unreal's third person template. Navigate to the C++ method `AFMGInvSysCharacter::SetupPlayerInputComponent`. You'll find what input need to be set up. Besides input for movement, you'll also need to add an input action named "CollectItem", as shown in `SetupPlayerInputComponent`.

`BP_FMGInvSysCharacter` has a property named "Item Collection Range", under the category "FMGInvSys". This specifies the radius within which the character can collect items.

Telling the game to use `BP_FMGInvSysCharacter` is fairly straightforward. Either set the "Default Pawn Class" in your game mode to `BP_FMGInvSysCharacter`, and put a `Player Start` actor in the level; or drag `BP_FMGInvSysCharacter` into the level, and manually possess it later in your project's code.

## Option 2: Use your own implementations

### Input to open the inventory menu

FMGInvSys's player controller creates the inventory menu widget, and sets it up for the player's current controlled character, when the game starts. It also binds the input to open the inventory menu. If you are not using FMGInvSys's player controller, then these are what you need to implement yourself. Note that typically you should use FMGInvSys's inventory menu class `WBP_InventoryMenu`, though more details about UI are discussed in [this article](https://github.com/FreemanMakesGames/FMGInvSys/wiki/Setting-up-UI) later.

### Character

If you are using your own character, first thing you need to remember to do is to make sure it implements the `IFMGInvSysInventoryOwner` C++ interface. Just as importantly, add a `UFMGInvSysInventory` component to your character. If your character needs to be able to drop items, give it a `UFMGInvSysItemDrop` component as well. The item drop component is a scene component, and its location is where the item will be dropped from the character.

To make your own character work with FMGInvSys however, it's helpful to look at how FMGInvSys's character is implemented.

**The principle is very simple: Programme to `UFMGInvSysInventory`'s methods of adding and removing items.**

For a concrete example, collecting item is implemented in `AFMGInvSysCharacter::Server_CollectItem_Implementation`. It simply finds adjacent `AFMGInvSysItem` actors within item collection range, gets their item cores, adds the item cores to the inventory by calling `UFMGInvSysInventory::AddItem`, and finally destroys the items' physical forms from the world.

The example of item collecting happens when character interacts with the world. However, know that item usages come from inventory menu. Setting up item usages is described in [this article](https://github.com/FreemanMakesGames/FMGInvSys/wiki/Setting-up-item-usages) later.

Keep in mind that it's also okay to just grab the code in `AFMGInvSysCharacter`, and put it in your own character class.

After you've written code in your own character class, that calls `UFMGInvSysInventory`'s API, don't forget to set up input bindings.

---
At this point, you'll have a character that can navigate the world, collect FMGInvSys items, and interact with them!



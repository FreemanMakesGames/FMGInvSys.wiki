## Intro

Having an inventory system implies a character that can collect and drop items, as well as player's ability to open up an inventory menu to examine their current controlled character's inventory. In this article let's look at how to set those up.

Here's a good document on how input works in Unreal: https://docs.unrealengine.com/en-US/Gameplay/Input/index.html

FMGInvSys actually comes with some example classes, under `FMGInvSys Content` in Content Browser. You do have the options of using or not using them, and the complications are already described in [overview](https://github.com/FreemanMakesGames/FMGInvSys/wiki/Overview#complications).

## Option 1: Use FMGInvSys's implementations

### Player controller
There's an example player controller `BP_BasicPlayerController`. If you are using it, you'll need to add an input action named "OpenInventory". This is required by the code at `AFMGInvSysPlayerController::SetupInputComponent`.

### Character
There's an example character `BP_FMGInvSysCharacter`. It can collect, combine, dismantle, drop, destroy, and even equip items. `BP_FMGInvSysCharacter` is based on the character from Unreal's third person template. You need to set up basic input for character's movement, unless your project also starts from Unreal's third person template. Navigate to the C++ method `AFMGInvSysCharacter::SetupPlayerInputComponent`. You'll find what input need to be set up. Besides input for movement, you'll also need to add an input action named "CollectItem", as shown in `SetupPlayerInputComponent`.

`BP_FMGInvSysCharacter` has a property named "Item Collection Range", under the category "FMGInvSys". This specifies the radius within which the character can collect items.

Telling the game to use `BP_FMGInvSysCharacter` is fairly straightforward. Either set the "Default Pawn Class" in your game mode to `BP_FMGInvSysCharacter`, and put a `Player Start` actor in the level; or drag `BP_FMGInvSysCharacter` into the level, and manually possess it later in your project's code.

## Option 2: Use your own implementations

### Input

Of course, you are not bound to use FMGInvSys's implementations. You have more freedom if you use your own.

For input, the concept is the same: To map some player input, to some inventory action. If you want to open inventory menu by a key press, do something similar to this:
```cpp
void AFMGInvSysPlayerController::SetupInputComponent()
{
    Super::SetupInputComponent();

    if ( IsLocalController() )
        InputComponent->BindAction( "OpenInventory", IE_Pressed, this, &AFMGInvSysPlayerController::ToggleInventoryMenu );
}
```
If you want to open inventory menu by clicking something on the UI instead, write some code so when that piece of UI is clicked, the inventory menu is displayed. In FMGInvSys's implementation, the inventory menu is created in the player controller. But you don't necessarily have to do this.

### Character

For character, maybe you already have a character class in your project. First thing you need to remember to do is to make sure your character implements the `IFMGInvSysInventoryOwner` C++ interface. Just as importantly, add a `UFMGInvSysInventory` component to your character. If your character needs to be able to drop items, give it a `UFMGInvSysItemDrop` component as well. The item drop component is a scene component, and its location is where the item will be dropped from the character.

To make your own character work with FMGInvSys however, it's helpful to look at how FMGInvSys's character is implemented.

**The principle is very simple: Programme to `UFMGInvSysInventory`'s methods of adding and removing items.**

For a concrete example, collecting item is implemented in `AFMGInvSysCharacter::Server_CollectItem_Implementation`. It simply finds adjacent `AFMGInvSysItem` actors within item collection range, gets their item cores, adds the item cores to the inventory by calling `UFMGInvSysInventory::AddItem`, and finally destroys the items' physical forms from the world.

The example of item collecting happens when character interacts with the world. However, do know that inventory actions can also come from inventory menu. Take a look at `AFMGInvSysCharacter::ApplyItemUsage`. This method is called by `UFMGInvSysInventoryMenu`, which passes the target item core, and specific item usage. A big switch tree "maps" different item usages to different handler methods. You are recommended to understand the article on item usages as well.

Using your own character is more complicated, but also more flexible. You can have new ways of how the character interacts with items. Maybe you'll add a method that allows character to heal from items. Maybe the character will collect one item at a time, instead of all items within range. You can also skip some functionalities that are implemented in FMGInvSys's character. All of these are possible, as long as you programme to `UFMGInvSysInventory`'s API of adding and removing items.

Keep in mind that it's also okay to just grab the code in `AFMGInvSysCharacter`, and put it in your own character class.

After you've written code in your own character class, that calls `UFMGInvSysInventory`'s API, don't forget to set up input bindings.

## About expanding on FMGInvSys's character
It's tempting to start from using `BP_FMGInvSysCharacter`, and then write more functionalities to it. Please read the caution on modifying the plugin directly [here](https://github.com/FreemanMakesGames/FMGInvSys/wiki/Be-careful-when-modifying-the-plugin-directly). An alternative is to copy the code from `AFMGInvSysCharacter` into your own character class.

---
At this point, you'll have a character that can navigate the world, collect FMGInvSys items, and interact with them!



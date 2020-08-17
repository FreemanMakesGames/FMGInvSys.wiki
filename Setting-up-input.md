Having an inventory system implies player's ability to collect and drop items, as well as to open up an inventory menu to examine their current controlled character's inventory. In this article let's look at how to "map" player's input to those various inventory actions.

Here's a good document on the basics of input in Unreal: https://docs.unrealengine.com/en-US/Gameplay/Input/index.html

### Option 1: FMGInvSys's default implementations
If you are using the player controller `BP_BasicPlayerController` provided by FMGInvSys, you'll need to add an input action named "OpenInventory". This is required by the code at `AFMGInvSysPlayerController::SetupInputComponent`.

If you are using the character `BP_FMGInvSysCharacter` provided by FMGInvSys, you'll need to add an input action named "CollectItem". This is required by the code at `AFMGInvSysCharacter::SetupPlayerInputComponent`.

The rest of the inventory actions are invoked from the inventory menu. So no further input bindings need to be added at this point.

### Option 2: Your own implementations
You have more freedom if you have your own implementations. The basic concept is the same though: To map some player input, to some inventory action. If you want to open inventory menu by a key press, do something similar to this:
```cpp
void AFMGInvSysPlayerController::SetupInputComponent()
{
    Super::SetupInputComponent();

    if ( IsLocalController() )
        InputComponent->BindAction( "OpenInventory", IE_Pressed, this, &AFMGInvSysPlayerController::ToggleInventoryMenu );
}
```
If you want to open inventory menu by clicking something on the UI instead, write some code so when that piece of UI is clicked, open up the inventory menu. In FMGInvSys's implementation, the inventory menu is created in the player controller. But you don't have to do this.

The same applies to other inventory actions.
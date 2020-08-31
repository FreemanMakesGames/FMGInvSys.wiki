FMGInvSys provides some peripheral classes, that represent one of the many ways of how FMGInvSys can be used in a game.

### Character

FMGInvSys provides a blueprint character `BP_FMGInvSysCharacter`. It inherits from `AFMGInvSysCharacter`. It can collect, combine, dismantle, drop, destroy, and equip items. It uses the character model from Unreal's third person template.

### Player controller

FMGInvSys provides a blueprint player controller `BP_BasicPlayerController`. It inherits from `AFMGInvSysPlayerController`. It creates the inventory menu widget, and enables the toggling of its display.

### Game mode

FMGInvSys provides a blueprint game mode `BP_BasicGameMode`. It inherits from `AFMGInvSysGameMode`. It specifies some FMGInvSys's classes to be the default classes of the game. It also spawns the item combiner when the game starts.
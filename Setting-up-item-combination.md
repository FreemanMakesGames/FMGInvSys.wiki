FMGInvSys uses [TMap](https://docs.unrealengine.com/en-US/Programming/UnrealArchitecture/TMap/index.html) for item combinations. It works by mapping multiple source items, to one or multiple result items.

Let's assume that we want such an item combination: 1 Blue Gem + 1 Green Gem + 1 Red Gem = 1 White Gem. Let's also assume that we've already created these items, following the instructions [here](https://github.com/FreemanMakesGames/FMGInvSys/wiki/Creating-a-new-item).

## Set up the item combiner

First we need to create a blueprint class that inherits from `FMGInvSysItemCombiner`. Name it something like `BP_ItemCombiner`. The blueprint class has 2 map properties, "Class Map" and "Class Map Multiple", under the "FMGInvSys" category. They control item combinations.

It's very fortunate that Unreal is powerful enough to support map editing in the editor. Do know that it can look a little confusing in our case at first. Start by clicking the + sign on "Class Map". You'll see "Element 0" of the map has been added. Expand element 0's __key__, by clicking ▷. Now click the + on "Item Core Classes" that just showed up, in order to insert the source items. For our example, insert `BP_BlueGemCore`, `BP_GreenGemCore`, `BP_RedGemCore`.

Next, for Element 0's __value__, specify `BP_WhiteGemCore`. This is the result item of the combination.

For an item combination with multiple result items, the process is similar. Add an element in "Class Map Multiple", and insert source items to the "key". Then insert the multiple result items to the "value".

## Using the item combiner

The item combiner is an actor, so it needs to exist in the world. In FMGInvSys's implementation, a game mode spawns an item combiner when the game starts, and provides a getter for it. Your implementation can vary, as long as the item combiner can be accessed by other classes.

Next we need to access the item combiner to actually combine source items into result items. First, remember how a character has to implement the `IFMGInvSysInventoryOwner` interface, in order to work with FMGInvSys. In that interface, one method you have to implement is `Server_CombineItems`. Now let's look at `AFMGInvSysCharacter::Server_CombineItems_Implementation`. The logic there is fairly straightforward:
1. Get the item combiner from the game mode (or wherever your implementation puts it).
2. Calls `AFMGInvSysItemCombiner::CombineItems` to combine the source items.
3. The result is an `FFMGInvSysItemCombinationResult` struct. If the result is not successful, do nothing. Otherwise, destroy source items cores, and add result item cores to the inventory.

After you've written your implementation, or simply use what FMGInvSys provides, when the player opens inventory menu, and combines the blue, green, and red gems, they will get a white gem!
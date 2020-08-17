FMGInvSys uses a data structure called "map" to do item combinations. A map is also called a "dictionary", or in Unreal C++, `TMap`. An item combination recipe works by mapping multiple source items, to one or multiple result items.

Let's assume that we want such an item combination: 1 Blue Gem + 1 Green Gem + 1 Red Gem = 1 White Gem. Let's also assume that we've already created these items, following the instructions [here](https://github.com/FreemanMakesGames/FMGInvSys/wiki/Creating-a-new-item).

First we need to create a blueprint class that inherits from `FMGInvSysItemCombiner`. Name it something like `BP_ItemCombiner`. The blueprint class has 2 map properties, "Class Map" and "Class Map Multiple", under the "FMGInvSys" category. They control item combinations.

It's very fortunate that Unreal is powerful enough that it supports map editing in the editor. Do know that it can look a little confusing in our case at first. Start by clicking the + sign on "Class Map". You'll see "Element 0" of the map has been added. Expand element 0's __key__, by clicking ▷. Now click the + on "Item Core Classes" that just showed up, in order to insert the source items. For our example, insert `BP_BlueGemCore`, `BP_GreenGemCore`, `BP_RedGemCore`.

Next, for Element 0's __value__, specify `BP_WhiteGemCore`. This is the result item of the combination.

Now, when the player opens inventory menu, and combines the blue, green, and red gems, they will get a white gem!

For an item combination with multiple result items, the process is similar. Add an entry in "Class Map Multiple", and insert source items to the "key". Then insert the multiple result items to the "value".

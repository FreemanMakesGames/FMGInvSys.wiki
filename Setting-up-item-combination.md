Now we know how to create items that work with `FMGInvSys`. Let's assume that we want such an item combination: 1 Blue Gem + 1 Green Gem + 1 Red Gem = 1 White Gem. Let's also assume that we've already created these items, following the previous instructions.

First we need to create a blueprint class that inherits from `FMGInvSysItemCombiner`. Name it something like `BP_ItemCombiner`. The blueprint class has 2 map properties, "Class Map" and "Class Map Multiple", under the "FMGInvSys" category. They control item combinations.


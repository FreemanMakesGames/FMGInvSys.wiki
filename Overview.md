# Intro

The purpose of FMGInvSys plugin is to provide a reasonably robust inventory system. The uniquely flexible item combination is where it shines, but it also tries to provide other useful implementations such as an inventory menu, a character, and so on.

# Architecture

The architecture of the plugin can be divided into an **integral** part and a **peripheral** part.

The integral part consists of the item classes, the inventory class, and the classes that make up the inventory menu. These are "integral" because item, inventory, and inventory menu are what people expect from an inventory system plugin.

The peripheral part has a character class, a game mode, and a player controller. These are peripheral because they are outside of the scope of an inventory system plugin. They represent one way of how FMGInvSys can be used, but it's impossible to cover all of the different use cases. For example, FMGInvSys provides a character that can collect, combine, dismantle, drop, destroy, and even equip items. In the future it may even support healing from items, and others. But it's still much more likely that the user of the plugin requires different item usages for their project.

Note that the division between the 2 parts is more conceptual than definitive.

# Complications

The reality is, a game's inventory system is closely tied to its character system. And you, the user of the plugin, will need to write your own implementation, to bridge the two, and to have FMGInvSys serve your project's specific needs. There are options, and each has trade-offs.

## Option: Build on the plugin's character directly

This option is okay only if you don't have a character yet. Then it's tempting and convenient to just start using FMGInvSys's character, and build more functionalities to it as your game evolves. The tricky part is when you update the plugin, if you ever need to. Updating a plugin in Unreal is done by removing the entirety of the old plugin directory under `Plugins/`, and swapping in the new one. All of your modifications to the plugin will be lost. So in this option, it's critical to use a version control system, or other means of backup. After the update, you'll need to carefully re-apply your modifications to the new version of the plugin.

## If you already have a character

Then you probably don't want to ditch your character for FMGInvSys's character. 





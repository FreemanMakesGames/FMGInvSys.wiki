# Intro

The purpose of FMGInvSys plugin is to provide a reasonably robust inventory system. The uniquely flexible item combination is where it shines, but it also tries to provide other useful implementations such as an inventory menu, a character, and so on.

# Architecture

### How to find plugin's classes

The plugin's C++ code is located under `<YourProjectName>/Plugins/FMGInvSys/Source/FMGInvSys/`. The header files are in `Public/`, and the .cpp files are in `Private/`. The plugin's C++ classes are mostly organized in files of the same names. E.g. The C++ class `AFMGInvSysInventory` can be found in `FMGInvSysInventory.h` and `FMGInvSysInventory.cpp`.

The plugin's blueprint classes can be accessed in the editor's Content Browser, under `FMGInvSys Content`.

---

The architecture of the plugin can be divided into an **integral** part and a **peripheral** part.

### The integral part

The integral part has things like the item classes, the inventory class, the classes that make up the inventory menu, and the item combiner. These are "integral" because item, inventory, and inventory menu are what people expect from an inventory system.

### The peripheral part

The peripheral part has things like a character class, a game mode, and a player controller. These are peripheral because they are outside of the scope of an inventory system plugin. [Here](https://github.com/FreemanMakesGames/FMGInvSys/wiki/Peripheral-classes) is a brief description of them.

The peripheral classes represent one way of how FMGInvSys can be used, but it's impossible to cover all of the different use cases. For example, FMGInvSys provides a character that can collect, combine, dismantle, drop, destroy, and even equip items. In the future it may even support healing from items, and others. But it's still much more likely that the user of the plugin requires different item usages for their project.

Note that the division between the 2 parts is more conceptual than definitive.

# Complications

The reality is, the peripheral part of the plugin may not be what your project needs. A game's inventory system is closely tied to its character system, and different games have different characters. There are different valid ways to handle inventory menu widget, and item combiner, other than what FMGInvSys provides too.

Therefore, you, the user of the plugin, will need to write your own implementation, to have FMGInvSys serve your project's specific needs. But first, let's beware of some precaution:

### BE CAREFUL WHEN YOU UPDATE THE PLUGIN

**The tricky part is when you update the plugin, if you ever need to.** Updating a plugin in Unreal is done by removing the entirety of the old plugin directory under `Plugins/`, and swapping in the new one. If you've made modifications to the plugin, they will be lost. The same challenge exists if you upgrade your Unreal Engine version, which requires a plugin build for the newer engine version. So if you will both modify and update the plugin, it's critical to use a version control system, or other means of backup. After the update, you'll need to carefully re-apply your modifications to the new version of the plugin. 

Now let's look at our options, and their trade-offs.

## Option: Build on the plugin's character directly

This option is okay only if you don't have the corresponding classes yet. Let's say you don't have a character yet. Then it's tempting and convenient to just start using FMGInvSys's character, and build more functionalities to it as your game evolves.

This option requires you to evaluate how often you'll upgrade the engine, or update the plugin, and how much work it will be to re-apply your modification to the newer plugin. **In summary, this option can yield immediate results when starting out, but requires labor when you update things.**

## Option: Write your own implementation

This option is for if your project already has what FMGInvSys tries to provide, or if you want to avoid the labor that comes with updating stuff. Fortunately, it's not much work to bridge FMGInvSys with your implementations, at least in my opinion. Exactly how to do so is covered in later articles, and you can always refer to FMGInvSys's implementations.

# Outro

I'm sorry for the extra complications that exists in this inventory system plugin. But to me, that seems like a nature of game, which I didn't expect when starting this project. FMGInvSys's item combination took some efforts, but at this point it also appears as a challenge to make an inventory system plugin that's robust, but also flexible for various projects. Feedbacks are greatly appreciated!





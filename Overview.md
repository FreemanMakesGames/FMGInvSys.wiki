# Intro

The purpose of FMGInvSys plugin is to provide a reasonably robust inventory system. The uniquely flexible item combination is where it shines, but it also tries to provide other useful implementations such as an inventory menu, a character, and so on.

# Architecture

### Where is the plugin

The plugin's C++ code is located under `<YourProjectName>/Plugins/FMGInvSys/Source/FMGInvSys/`. The header files are in `Public/`, and the .cpp files are in `Private/`. The plugin's C++ classes are mostly organized in files of the same names. E.g. The C++ class `AFMGInvSysInventory` can be found in `FMGInvSysInventory.h` and `FMGInvSysInventory.cpp`.

The plugin's blueprint classes can be accessed in the editor's Content Browser, under `FMGInvSys Content`.

---

The plugin can be divided into 2 parts.

### The integral part

The integral part has things like the item classes, the inventory class, the classes that make up the inventory menu, and the item combiner. These are "integral" because item, inventory, and inventory menu are what people expect from an inventory system.

### The example implementations

The example implementations is FMGInvSys's attempt to bring further convenience to the user, beyond the scope of an inventory system. It has things like a character class, a game mode, and a player controller. [Here](https://github.com/FreemanMakesGames/FMGInvSys/wiki/Peripheral-classes) is a brief description of them.

The example implementations represent one way of how FMGInvSys can be used. But the reality is, they probably won't meet all of your project's needs. A game's inventory system is closely tied to its character system, and different games have different characters. There are different valid ways to handle inventory menu widget, and item combiner, other than what FMGInvSys provides too. Therefore, you, the user of the plugin, will need to write your own peripheral implementation, to have FMGInvSys serve your project's specific needs.

### Caution on modifying and updating the plugin

It's temping to just use and modify FMGInvSys's example implementations directly. **But the tricky part comes when you update the plugin, if you ever need to.** Updating a plugin in Unreal is done by removing the entirety of the old plugin directory under `Plugins/`, and swapping in the new one. If you've made modifications to the plugin's example implementations, they will be lost. The same challenge exists if you upgrade your Unreal Engine version, which requires a plugin build for the newer engine version. So if you will both modify and update the plugin, it's critical to use a version control system, or other means of backup. After the update, you'll need to carefully re-apply your modifications to the new version of the plugin.

On the flip side, this complication can be ignored if your project is small or medium-sized, or is anticipated to not need an engine or plugin update.

# Suggested ways to use the plugin

Having learned about the plugin's architecture, and the caution on modifying the plugin directly, here are ways you can reasonably use the plugin. Keep in mind that you'll always be using the plugin's integral part. The difference basically comes down to how to use the example implementations. Also know that you can follow different options on different pieces of the example implementations.

## Option 1: Not use an example implementation

This is a typical option. For example, you can choose not to use the plugin's example character. What you need to do then is to add your implementation to your character, so it can use FMGInvSys. In the case of the character, it simply means making your character implement an interface from FMGInvSys.

This option is typical because it's rather expected that the developer of the game project implements things like the character system, not the developer of an inventory system plugin 😄 

## Option 2: Inherit from an example implementation's C++ class

This option is good if you like the an example implementation, and want to add on it. Since your subclass will inherit from, and thus depend on, a class from the plugin, when the plugin gets updated, there can be some maintenance work. But you won't downright lose your implementation.

## Option 3: Use and modify an example implementation directly

This option is good only if you don't plan to upgrade your engine, or update the plugin, during the development of your project; or if you are prototyping and want to see immediate results.
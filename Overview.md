# Intro

The purpose of FMGInvSys plugin is to provide a reasonably robust inventory system. The uniquely flexible item combinations and item widget setup are where it shines, but it also tries to provide other useful implementations such as an inventory menu, a character, and so on.

# Architecture

### Where is the plugin

The plugin's C++ code is located under `<YourProjectName>/Plugins/FMGInvSys/Source/FMGInvSys/`. The header files are in `Public/`, and the .cpp files are in `Private/`. The plugin's C++ classes are mostly organized in files of the same names. E.g. The C++ class `UFMGInvSysInventory` can be found in `FMGInvSysInventory.h` and `FMGInvSysInventory.cpp`.

The plugin's blueprint classes can be accessed in the editor's Content Browser, under `FMGInvSys Content`.

---

The plugin can be divided into 2 parts.

### The integral part

The integral part has things like the item classes, the inventory class, the classes that make up the inventory menu, and the item combiner. These are "integral" because item, inventory, and inventory menu are what people expect from an inventory system.

### The prototypes

The prototypes is FMGInvSys's attempt to bring further convenience to the user, beyond the scope of an inventory system. It has things like a character class, a game mode, and a player controller. [Here](https://github.com/FreemanMakesGames/FMGInvSys/wiki/Peripheral-classes) is a brief description of them. The prototypes represent one way of how FMGInvSys can be used. But the reality is, they probably won't fit your project completely, or meet all its needs.

### Caution on modifying and updating the plugin

It's temping to just use and modify FMGInvSys's prototypes directly. **But the tricky part comes when you update the plugin, if you ever need to.** Updating a plugin in Unreal is done by removing the entirety of the old plugin directory under `Plugins/`, and swapping in the new one. If you've made any modifications to the plugin directly, they will be lost. The same challenge exists if you upgrade your Unreal Engine version, which likely requires a plugin build for the newer engine version. Read on for various strategies to resolve this.

# Suggested ways to use the plugin

So if you plan to never update the plugin or the engine for your project<sup>1</sup>, you can use and modify the plugin however you want. But if you do anticipate updates, there are different strategies to use this plugin effectively. The author hopes not to tell you which strategy is better, but rather each strategy's implications and trade-offs.

## For the integral part

In a typical use case, you'll make no changes to the plugin's integral part. You'll just get improvements on the integral part from the plugin updates. You do have the option to modify the integral part, should the situation arise. If you do so, then your version of the plugin will diverge from official versions. From this point on you'll likely need to maintain the plugin on your own, and stop getting official updates. As an alternative, you are not prohibited from trying to bring your modification to the newer plugin. Just beware that it's possibly laborious.

## For the prototypes

Keep in mind that you can choose different strategies for different prototypes.

### Option 1: Not use a prototype at all

This is a typical option. For example, you can choose not to use the plugin's prototype character. What you need to do then is to programme your character to FMGInvSys's interface. Such processes are usually straightforward.

This option is typical because it's rather expected that the developer of the game project implements things like the character system, not the developer of an inventory system plugin 😄 

### Option 2: Inherit from a prototype's C++ class

This option is good if you like the a prototype, and want to build on it. Regular maintenance work may be needed when a plugin update changes a prototype's C++ class.

Note that if you make a copy of the concrete<sup>2</sup> blueprint class of a prototype, you not only effectively inherit from that prototype's C++ class, but also get a higher starting point because FMGInvSys has already done some work in the blueprint.

### Option 3: Use and modify an example implementation directly

This option is good only under one of these conditions:
* You don't plan to update the plugin or the engine.
* You are willing to re-apply your modification to the newer plugin.
* You are prototyping and want to see immediate results.

---
<sup>1</sup> This is not uncommon in game dev.

<sup>2</sup> Blueprint class is considered "concrete" here, because it's the end product of the implementation.
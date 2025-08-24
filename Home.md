Download: https://mcreator.net/plugin/114284/minecraft-forge-1201-mod-generator

# 2025.2-2.0.2

* [Bugfix] Custom features in sapling plant type were converted to oak tree
* [Bugfix] Recipe unlock items did not work correctly with tags
* [Bugfix] Some other minor improvements and fixes

# 2025.2-2.0.1

* [Bugfix] Items with custom inventory texture did not have correct illumination in inventory
* [Bugfix] Certain combinations of procedure blocks caused build errors
* [Bugfix] Using a custom 3D Java model for the helmet caused build errors
* [Bugfix] Some other minor improvements and fixes

# 2025.2-2.0.0

Backports from EAP 2025.2.24711 [LOCKED - https://github.com/MCreator/MCreator/compare/2025.2.20614...2025.2.24711]:

* Added support for Java models for custom item mod element
* Added a new custom recipe parameter: items that unlock this recipe
* Added new plant and fluid parameter: is ignited by lava
* Added procedure dependency amount to the "taken from GUI slot" procedure trigger
* Improved robustness and automated handling of missing references of deleted mod element
* Added new world procedure blocks: spawn entity and get its server-side reference
* Added a new procedure block that allows one to modify supported numerical and logic parameters of global triggers
* [Bugfix] Custom animal baby entity models were not scaled proportionally with the bounding box
* [Bugfix] Configured features did not have a default mapping value specified
* [Bugfix] Custom tooltips over GUI slots caused vanilla and custom tooltips to be shown one over another
* [Bugfix] Custom item disappeared when dropped using keyboard shortcut with an inventory GUI open
* [Bugfix] Custom waterloggable double plants crashed the game when placed in some cases
* [Bugfix] Custom fluids were missing the translation key for mods such as JEI or Mekanism
* [Bugfix] Setting entity attack target to null using procedures didn't work
* [Bugfix] Item mod element failed to generate in some cases

Backports from EAP 2025.2.20614 [LOCKED - https://github.com/MCreator/MCreator/compare/2025.2.16617...2025.2.20614]:

* Support for 2D icons for items/tools in GUI
* Allow executing procedures with null dependencies
* Added parameter to projectile mod element to disable gravity
* Allow using tags for plant "Can be placed on" list
* Custom conditional block Java model animations
* Added an option to disable the block item of custom blocks and plants
* Added some new block and plant item parameters: rarity, immune to fire, and stack size
* GUI text field and checkbox procedures now operate in any context where entity dependency is available
* GUI text field and checkbox value procedures now work on both client- and server-side
* [Bugfix] Has entity attribute procedure block did not work correctly in some cases
* [Bugfix] Player right-click global procedure triggers fired inconsistently in some cases

Backports from EAP 2025.2.16617 [LOCKED - https://github.com/MCreator/MCreator/compare/2025.1.13416...2025.2.16617]:

* Blocks: Added support for note block instrument, ignited by lava, and block set type parameters
* Added support for optional tags
* Villager living entity model item holding render support
* Added support for Java models for custom block mod element
* Added support for basic animations for blocks with Java models
* [Bugfix] Custom GUI buttons did not reappear after visibility state changes

Other:

* Switched build toolkit to MDG
* Improved generated code
* Added support for making resource packs for 1.20.1
* Added support for running test Minecraft client with data pack loaded in all worlds
* [Bugfix] Some other minor improvements and fixes
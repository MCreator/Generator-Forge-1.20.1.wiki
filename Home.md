Download: https://mcreator.net/plugin/114284/minecraft-forge-1201-mod-generator

# 2025.2-1.1.0

Backports from EAP 2025.2.24711 [TODO - https://github.com/MCreator/MCreator/compare/2025.2.20614...2025.2.24711]:


* https://github.com/MCreator/MCreator/commit/42a922eda8ef9798ae8c17bba102485ec1ddd3c2
* https://github.com/MCreator/MCreator/commit/82a450043d599f3a1ca5fde49c2b88aab7e4319e
* https://github.com/MCreator/MCreator/commit/9fa92ae5ba3289afb8064f3e13bbc60bf6ddcd37
* https://github.com/MCreator/MCreator/commit/1ced4addd2f83e5cf80866eeb6477fbd728f9178
* https://github.com/MCreator/MCreator/commit/b56e6c11e2a991eb2c608c0356415de3d8de0928
* https://github.com/MCreator/MCreator/commit/8317e12ec5d6087410f5db5473b998aba14e7517
* https://github.com/MCreator/MCreator/commit/99acfc207105dc105e1c3bb09a0ad3477461ce7a
* https://github.com/MCreator/MCreator/commit/0f6e7caafcb214663ac72753a1763ce3148230c9
* Added new plant and fluid parameter: is ignited by lava
* Added procedure dependency amount to the "taken from GUI slot" procedure trigger
* Improved robustness and automated handling of missing references of deleted mod element
* Added new world procedure blocks: spawn entity and get its server-side reference
* The "has player item in inventory" procedure block no longer checks for a data component match
* [Bugfix] Custom animal baby entity models were not scaled proportionally with the bounding box
* [Bugfix] Configured features did not have a default mapping value specified
* [Bugfix] Custom tooltips over GUI slots caused vanilla and custom tooltips to be shown one over another
* [Bugfix] Custom item disappeared when dropped using keyboard shortcut with an inventory GUI open
* [Bugfix] Custom waterloggable double plants crashed the game when placed in some cases
* [Bugfix] Custom fluids were missing the translation key for mods such as JEI or Mekanism
* [Bugfix] Setting entity attack target to null using procedures didn't work
* [Bugfix] Item mod element failed to generate in some cases

Additional check: check how switching between 1.21.4 and 1.20.1 works in both directions with new non-invasive workspace cleanup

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
* [Bugfix] Some other minor improvements and fixes
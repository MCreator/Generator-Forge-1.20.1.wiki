Download: https://mcreator.net/plugin/114284/minecraft-forge-1201-mod-generator

# 2025.2-1.1.0

Backports from EAP 2025.2.24711 [TODO - https://github.com/MCreator/MCreator/compare/2025.2.20614...2025.2.24711]:

* https://github.com/MCreator/MCreator/commit/4ccfbfc9429c8e93a50b42f5af5241d7ba0057c1
* https://github.com/MCreator/MCreator/commit/d67c2fc031b8ccce1110ff2049e680820ac8dfc5
* https://github.com/MCreator/MCreator/commit/e04d67ca79f5a81af8ddc39750e1b880cae4b7dd
* https://github.com/MCreator/MCreator/commit/42a922eda8ef9798ae8c17bba102485ec1ddd3c2
* https://github.com/MCreator/MCreator/commit/82a450043d599f3a1ca5fde49c2b88aab7e4319e
* https://github.com/MCreator/MCreator/commit/5d3b4470b48d10b9fcd085b288a139916c4a486a
* https://github.com/MCreator/MCreator/commit/e171a7a2fb5a094d917ba3da89f0b34541fa68d3
* https://github.com/MCreator/MCreator/commit/c165f288134c22eabd8b2192c088577c06af57a1
* https://github.com/MCreator/MCreator/commit/7ca2adf1ebd409e7aabc4cccf37426a77aa2415a
* https://github.com/MCreator/MCreator/commit/9fa92ae5ba3289afb8064f3e13bbc60bf6ddcd37
* https://github.com/MCreator/MCreator/commit/1ced4addd2f83e5cf80866eeb6477fbd728f9178
* https://github.com/MCreator/MCreator/commit/d46eec427f95d5fd247408b68c67138d501fa1c2
* https://github.com/MCreator/MCreator/commit/7f20157773239527514c965758b6dde46b891451
* https://github.com/MCreator/MCreator/commit/afe7bccf3d72a3860ecbab6c5a18ab46a5802b45
* https://github.com/MCreator/MCreator/commit/b56e6c11e2a991eb2c608c0356415de3d8de0928
* https://github.com/MCreator/MCreator/commit/8317e12ec5d6087410f5db5473b998aba14e7517
* https://github.com/MCreator/MCreator/commit/99acfc207105dc105e1c3bb09a0ad3477461ce7a
* https://github.com/MCreator/MCreator/commit/0f6e7caafcb214663ac72753a1763ce3148230c9
* https://github.com/MCreator/MCreator/commit/d3f913a894e7bf45faaab4e84ad1338c5fa94bfe
* https://github.com/MCreator/MCreator/commit/68de7d827954f25ff261ac9256980caaaf3e82dd
* https://github.com/MCreator/MCreator/commit/d04706524e959ad958a7e44467df843022bafdbc
* https://github.com/MCreator/MCreator/commit/0a427985d94b337cbdba4b7a967ce2b1d786cafe
* https://github.com/MCreator/MCreator/commit/d1da83a146436461950cb85abba3ec09c22f801b
* Additional check: check how switching between 1.21.4 and 1.20.1 works in both directions with new non-invasive workspace cleanup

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
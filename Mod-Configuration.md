# Understanding the config.cpp
* Inside your _Workbench Source Directory\Test Mod\Scripts_ directory, you should find a config.cpp. Open it.
* testmod_scripts refers to the _classname?_ of this unpacked mod folder. I believe this is used if someone were to require your mod in the _CfgPatches.testmod_scripts.requiredAddons_ array of their mod's config.cpp.
* _CfgMods.testmod_ should really just be the name of your mod. I don't 100% know the purpose of this.
* _CfgMods.dir_ should really just be the name of your mod. I don't 100% know the purpose of this.
* _CfgMods.dependencies_ should be the game script modules you depend on. The possible values here should be : 
1. Core
2. GameLib
3. Game
4. World
5. Mission
* _CfgMods.defs_ should point to the relative paths inside the eventual packed pbo of the script modules. If you require more or less script modules, you have to change the values here aswell as in _CfgMods.dependencies_. What is crucial here is the 'Test Mod/Scripts' prefix infront of the script module directories. This refers to the PBO prefix. You can see this prefix by opening the _$PREFIX$_ file in the _Test Mod/Scripts_ directory.

This page is a reference of the containers found in Borderlands 2 (and associated DLC), and the classes/objects used to determine what loot gets generated when opening the container.

# Overview

Containers in BL2/TPS have various attachment points defined on the container's 3D model, generally named like `Ammo1`, `Ammo2`, `Gun1`, `Gun2`, `Grenade1`, etc.  The `InteractiveObjectBalanceDefinition` object for each container is where the definitions are which say what items should get attached where.  For instance, the object `GD_Balance_Treasure.ChestGrades.ObjectGrade_DahlEpic` (the gigantic red Dahl chest) has the following named loot configurations:

* TreasureChest_2guns2Pistols
* TreasureChest_4Pistols1Long
* TreasureChest_Launcher
* TreasureChest_Gear
* TreasureChest_Shields
* TreasureChest_GrenadeMods
* TreasureChest_ClassMods
* TreasureChest_2Guns&Gear
* TreasureChest_Eridium

As you'd expect, each of those options has a weight-based probability associated with it in a `Weight` block, which gives you the probability that that pool will be chosen.  Inside each of those loot definitions, there's an `ItemAttachments` object which defines an `ItemPoolDefinition`/`WeaponPoolDefinition` to pull from, and a named attachment point.  For instance, `TreasureChest_2guns2Pistols` sets a couple items from `GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_LongGuns` to get assigned to `Gun1` and `Gun2`, and a couple items from `GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_Pistols` to get assigned to `Pistol5` and `Pistol6`.  (There's also various definitions going to `Ammo1-4` and `Grenade1-4`.)

As with many Borderlands objects, this loot pool definition can either be done via a `DefaultIncludedLootLists` property, which passes off the pool decisions to another object, or with a `DefaultLoot` property defined right there.  *(They can also do a combination of the two, of course.)*  All of the container `InteractiveObjectBalanceDefinition` objects are only loaded when a level is loaded, so those objects cannot be modified via standard `set` commands.  The ones which use `DefaultIncludedLootLists` will often point at a loot pool which **can** be modified via standard `set` commands, though there are exceptions.


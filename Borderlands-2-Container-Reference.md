This page is a reference of the containers found in Borderlands 2 (and associated DLC), and the classes/objects used to determine what loot gets generated when opening the container.

# Overview

Containers in BL2/TPS have various attachment points defined on the container's 3D model, generally named like `Ammo1`, `Ammo2`, `Gun1`, `Gun2`, `Grenade1`, etc.  The `InteractiveObjectBalanceDefinition` object for each container is where the game says what items should get attached where.  For instance, the object `GD_Balance_Treasure.ChestGrades.ObjectGrade_DahlEpic` (the gigantic red Dahl chest) has the following named loot configurations:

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

As with many Borderlands objects, this loot pool definition can either be done via a `DefaultIncludedLootLists` property, which passes off the pool decisions to another object, or with a `DefaultLoot` property defined right there.  *(They can also do a combination of the two, of course.)*

All of the container `InteractiveObjectBalanceDefinition` objects are only loaded when a level is loaded, so those objects cannot be modified via standard `set` commands.  The ones which use `DefaultIncludedLootLists` will often point at a loot pool which **can** be modified via standard `set` commands, though there are exceptions.

# Notes

The probabilities given below should be more-or-less accurate, though I'm still not totally sure about the exact math behind it.

Also, note that some of these pools also have non-100% chances to spawn on each of its defined spawn point.  So some of these which say "`2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_LongGuns`" or whatever may not always spawn two of them, depending on how the RNG feels at the time.

One final note: many of the pools here which are meant to provide shields in the "epic" chests actually have an error in the Shields pool which prevents that pool from ever actually being used.  The specific error is that they include the item `GD_Itempools.BuffDrinkPools.Pool_BuffDrinks_Euphoria`, which cannot be spawned in-game.

# Containers Which Mostly Pull from the Epic Chest Pools

![GD_Balance_Treasure.ChestGrades.ObjectGrade_TreasureChest](https://github.com/apocalyptech/BLCMods/blob/master/wikiresources/containers/epicchestred.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.ChestGrades.ObjectGrade_TreasureChest`

**Actual Loot Pool:** `GD_Itempools.ListDefs.EpicChestRedLoot` *(can change with `set`)*

* **31% chance**: `2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_LongGuns`
* **16% chance**: `4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_Pistols`
* **9% chance**: `1x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_Launchers`
* **8% chance**: `4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Items`
* **8% chance**: *(**NOTE:** There is an error in this pool which prevents it from actually being used)*<br>
  `4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Shields`
* **8% chance**: `4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_GrenadeMods`
* **8% chance**: `4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_ClassMods`
* **5% chance**: `2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_LongGuns`<br>
  `1x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Shields`<br>
  `1x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_GrenadeMods`
* **5% chance**: `2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Artifacts (plus a bunch of Eridium+money)</pre>`


*(**NOTE:** There is an error in this pool which prevents it from actually being used)*<br>

![GD_Balance_Treasure.ChestGrades.ObjectGrade_BanditChest](https://github.com/apocalyptech/BLCMods/blob/master/wikiresources/containers/banditchest.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.ChestGrades.ObjectGrade_BanditChest`

**Actual Loot Pool:** `GD_Itempools.ListDefs.EpicChestBanditLoot` *(can change with `set`)*

* **34% chance**: `2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_LongGuns`
* **17% chance**: `4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_Pistols`
* **10% chance**: `1x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_Launchers`
* **9% chance**: *(**NOTE:** There is an error in this pool which prevents it from actually being used)*<br>
  `4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Shields`
* **9% chance**: `4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_GrenadeMods`
* **9% chance**: `4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_ClassMods`
* **6% chance**: `2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_LongGuns`<br>
  `1x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Shields`<br>
  `1x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_GrenadeMods`
* **6% chance**: `2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Artifacts (plus a bunch of Eridium+money)`

# (some copy+paste bits for during editing)

*(**NOTE:** There is an error in this pool which prevents it from actually being used)*<br>

![](https://github.com/apocalyptech/BLCMods/blob/master/wikiresources/containers/banditchest.png)

**Main Loot Definition Class:** ``

**Actual Loot Pool:** `` *(can change with `set`)*
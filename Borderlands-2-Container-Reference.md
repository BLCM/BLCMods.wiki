This page is a reference of the containers found in Borderlands 2 (and associated DLC), and the classes/objects used to determine what loot gets generated when opening the container.

* [Overview](#overview)
* [Notes](#notes)
* [Containers Which Mostly Pull from the Epic Chest Pools](#containers-which-mostly-pull-from-the-epic-chest-pools)
* [Containers Which Mostly Pull From The Regular Chest Pools](#containers-which-mostly-pull-from-the-regular-chest-pools)
* [Containers With Mostly Custom Pools](#containers-with-mostly-custom-pools)
* [Smaller Custom Containers Which At Least Occasionally Drop Loot](#smaller-custom-containers-which-at-least-occasionally-drop-loot)
* [Containers Using "StandardPileLoot"](#containers-using-standardpileloot)
* [Containers Which Only Drop Ammo/Money/etc (No Gear)](#containers-which-only-drop-ammomoneyetc-no-gear)

**TODO:**
* Itemize the `PopulationDefinition` objects for each of these
* Enumerate the valid attachment slots for each container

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

The probabilities given below should be more-or-less accurate, though I'm still not totally sure about the exact math behind it.  All ammo/health/etc has been ignored here -- this list is only focusing on gear.  There's a few places where non-gear loot pools get mentioned, simply because they're part of the decision chain, but they're definitely not the focus.

Some of these pools also have non-100% chances to spawn on each of its defined spawn point.  So some of these which say "`2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_LongGuns`" or whatever may not always spawn two of them, depending on how the RNG feels at the time.

Many of the pools here which are meant to provide shields in the "epic" chests actually have an error in the Shields pool which prevents that pool from ever actually being used.  The specific error is that they include the item `GD_Itempools.BuffDrinkPools.Pool_BuffDrinks_Euphoria`, which cannot be spawned in-game.

"Trap" chests which can spawn Loot Midgets or Varkids or the like are technically different containers than the non-trap versions, and are specified directly in the level definitions.  If you want to change the possible loot pools for dumpsters, for instance, you'd technically have to do so in all four classes, since they're separate and don't call out to a common pool.

# Containers Which Mostly Pull from the Epic Chest Pools

![GD_Balance_Treasure.ChestGrades.ObjectGrade_TreasureChest](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/epicchestred.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.ChestGrades.ObjectGrade_TreasureChest`

**Actual Loot Pool:** `GD_Itempools.ListDefs.EpicChestRedLoot` *(can change with `set`)*

<table>
<tr><td><b>31%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_LongGuns</tt></td></tr>
<tr><td><b>16%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_Pistols</tt></td></tr>
<tr><td><b>9%</b></td><td><tt>1x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_Launchers</tt></td></tr>
<tr><td><b>8%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Items</tt></td></tr>
<tr><td><b>8%</b></td><td><i>(<b>NOTE:</b> There is an error in this pool which prevents it from actually being used)</i><br>
<tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Shields</tt></td></tr>
<tr><td><b>8%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_GrenadeMods</tt></td></tr>
<tr><td><b>8%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_ClassMods</tt></td></tr>
<tr><td><b>5%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_LongGuns</tt><br>
  <tt>1x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Shields</tt><br>
  <tt>1x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_GrenadeMods</tt></td></tr>
<tr><td><b>5%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Artifacts</tt> (plus a bunch of Eridium+money)</td></tr>
</table>

![GD_Balance_Treasure.ChestGrades.ObjectGrade_BanditChest](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/banditchest.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.ChestGrades.ObjectGrade_BanditChest`

**Actual Loot Pool:** `GD_Itempools.ListDefs.EpicChestBanditLoot` *(can change with `set`)*


<table>
<tr><td><b>34%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_LongGuns</tt></td></tr>
<tr><td><b>17%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_Pistols</tt></td></tr>
<tr><td><b>10%</b></td><td><tt>1x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_Launchers</tt></td></tr>
<tr><td><b>9%</b></td><td><i>(<b>NOTE:</b> There is an error in this pool which prevents it from actually being used)</i><br>
<tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Shields</tt></td></tr>
<tr><td><b>9%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_GrenadeMods</tt></td></tr>
<tr><td><b>9%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_ClassMods</tt></td></tr>
<tr><td><b>6%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_LongGuns</tt><br>
  <tt>1x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Shields</tt><br>
  <tt>1x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_GrenadeMods</tt></td></tr>
<tr><td><b>6%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Artifacts</tt> (plus a bunch of Eridium+money)</td></tr>
</table>

![GD_Balance_Treasure.ChestGrades.ObjectGrade_DahlEpic](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/dahlepic.png)

**Main Loot Definition Classes:** `GD_Balance_Treasure.ChestGrades.ObjectGrade_DahlEpic`  
`GD_Balance_Treasure.ChestGrades.ObjectGrade_DahlEpic_BearerBadNews`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

**Regular Version:**
<table>
<tr><td><b>31%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_LongGuns</tt><br>
  <tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_Pistols</tt></td></tr>
<tr><td><b>16%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_Pistols</tt><br>
  <tt>1x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_LongGuns</tt></td></tr>
<tr><td><b>9%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_Launchers</tt></td></tr>
<tr><td><b>8%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Items</tt></td></tr>
<tr><td><b>8%</b></td><td><i>(<b>NOTE:</b> There is an error in this pool which prevents it from actually being used)</i><br>
<tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Shields</tt></td></tr>
<tr><td><b>8%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_GrenadeMods</tt></td></tr>
<tr><td><b>8%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_ClassMods</tt></td></tr>
<tr><td><b>5%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_LongGuns</tt><br>
  <tt>1x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Shields</tt><br>
  <tt>1x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_GrenadeMods</tt></td></tr>
<tr><td><b>5%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Artifacts</tt> (plus a bunch of Eridium+money)</td></tr>
</table>

**Roland's Chest:**

<table>
<tr><td><b>33%</b></td><td><tt>1x GD_Itempools.WeaponPools.Pool_Weapons_All_04_Rare</tt><br>
  <tt>1x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_LongGuns</tt><br>
  <tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_Pistols</tt></td></tr>
<tr><td><b>16%</b></td><td><tt>1x GD_Itempools.WeaponPools.Pool_Weapons_Pistols_04_Rare</tt><br>
  <tt>3x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_Pistols</tt><br>
  <tt>1x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_LongGuns</tt></td></tr>
<tr><td><b>10%</b></td><td><tt>1x GD_Itempools.WeaponPools.Pool_Weapons_Launchers_04_Rare</tt><br>
  <tt>1x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_Launchers</tt></td></tr>
<tr><td><b>9%</b></td><td><tt>1x GD_Itempools.ShieldPools.Pool_Shields_All_04_Rare</tt><br>
  <tt>3x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Items</tt></td></tr>
<tr><td><b>9%</b></td><td><i>(<b>NOTE:</b> There is an error in this pool which prevents it from actually being used)</i><br>
<tt>1x GD_Itempools.ShieldPools.Pool_Shields_All_04_Rare</tt><br>
  <tt>3x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Shields</tt></td></tr>
<tr><td><b>9%</b></td><td><tt>1x GD_Itempools.GrenadeModPools.Pool_GrenadeMods_04_Rare</tt><br>
  <tt>3x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_GrenadeMods</tt></td></tr>
<tr><td><b>9%</b></td><td><tt>1x GD_Itempools.ClassModPools.Pool_ClassMod_04_Rare</tt><br>
  <tt>3x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_ClassMods</tt></td></tr>
<tr><td><b>5%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_LongGuns</tt><br>
  <tt>1x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Shields</tt><br>
  <tt>1x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_GrenadeMods</tt></td></tr>
</table>

![GD_Lobelia_DahlDigi.LootableGradesUnique.ObjectGrade_DalhEpicCrate_Digi](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/digidahl.png)

**Main Loot Definition Classes:** `GD_Lobelia_DahlDigi.LootableGradesUnique.ObjectGrade_DalhEpicCrate_Digi`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

<table>
<tr><td><b>31%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_LongGuns</tt><br>
  <tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_Pistols</tt></td></tr>
<tr><td><b>16%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_Pistols</tt><br>
  <tt>1x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_LongGuns</tt></td></tr>
<tr><td><b>9%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_Launchers</tt></td></tr>
<tr><td><b>8%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Items</tt></td></tr>
<tr><td><b>8%</b></td><td><i>(<b>NOTE:</b> There is an error in this pool which prevents it from actually being used)</i><br>
<tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Shields</tt></td></tr>
<tr><td><b>8%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_GrenadeMods</tt></td></tr>
<tr><td><b>8%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_ClassMods</tt></td></tr>
<tr><td><b>5%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_LongGuns</tt><br>
  <tt>1x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Shields</tt><br>
  <tt>1x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_GrenadeMods</tt></td></tr>
<tr><td><b>5%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Artifacts</tt> (plus a bunch of Eridium+money)</td></tr>
</table>

![GD_Balance_Treasure.ChestGrades.ObjectGrade_HyperionChest](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/hyperionchest.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.ChestGrades.ObjectGrade_HyperionChest`

**Actual Loot Pool:** `GD_Itempools.ListDefs.EpicChestHyperionLoot` *(can change with `set`)*

<table>
<tr><td><b>36%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_LongGuns</tt></td></tr>
<tr><td><b>18%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_Pistols</tt></td></tr>
<tr><td><b>11%</b></td><td><tt>1x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_Launchers</tt></td></tr>
<tr><td><b>10%</b></td><td><i>(<b>NOTE:</b> There is an error in this pool which prevents it from actually being used)</i><br>
<tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Shields</tt></td></tr>
<tr><td><b>10%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_GrenadeMods</tt></td></tr>
<tr><td><b>10%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_ClassMods</tt></td></tr>
<tr><td><b>6%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Artifacts</tt> (plus a bunch of Eridium+money)</td></tr>
</table>

![GD_Orchid_TreasureChests.InteractiveObjects.ObjectGrade_PirateChest_Epic](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/piratechestepic.png)

**Main Loot Definition Classes:** `GD_Orchid_TreasureChests.InteractiveObjects.ObjectGrade_PirateChest_Epic`
`GD_Nasturtium_Lootables.InteractiveObjects.ObjectGrade_NastChest_Epic`

**Actual Loot Pools:** `GD_Orchid_ItemPools.ListDefs.PirateChestEpicLoot` *(must be hotfixed)*
`GD_Nasturtium_Lootables.ListDefs.NastChestEpicLoot` *(must be hotfixed)*

<table>
<tr><td><b>36%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_LongGuns</tt></td></tr>
<tr><td><b>13%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_Pistols</tt></td></tr>
<tr><td><b>10%</b></td><td><tt>1x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_Launchers</tt></td></tr>
<tr><td><b>8%</b></td><td><tt>3x GD_Itempools.ArtifactPools.Pool_ArtifactsReward</tt></td></tr>
<tr><td><b>9%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Shields</tt></td></tr>
<tr><td><b>9%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_GrenadeMods</tt></td></tr>
<tr><td><b>9%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_ClassMods</tt></td></tr>
<tr><td><b>6%</b></td><td>Eridium, etc.</td></tr>
</table>

![GD_Allium_Lootables.Balance.Balance_LootCar](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/lootcar.png)

**Main Loot Definition Class:** `GD_Allium_Lootables.Balance.Balance_LootCar`

**Actual Loot Pool:** `GD_Allium_Lootables.ListDefs.LootCarLA` *(must be hotfixed)*

<table>
<tr><td><b>100%</b></td><td><tt>2x GD_Allium_Lootables.ListDefs.Pool_EridiumOrCustomization</tt><br>
  <tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_Pistols</tt><br>
  <tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_LongGuns</tt><br>
  <tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_GrenadeMods</tt><br>
  <tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_Launchers</tt><br>
  <tt>6x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Shields</tt><br>
  <tt>8x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_ClassMods</tt><br>
  <tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Artifacts</tt></td></tr>
</table>

# Containers Which Mostly Pull From The Regular Chest Pools

![GD_Balance_Treasure.LootableGrades.ObjectGrade_MetalCrate](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/weaponchestwhite.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_MetalCrate`

**Actual Loot Pool:** `GD_Itempools.ListDefs.WeaponChestWhiteLoot` *(can change with `set`)*

<table>
<tr><td><b>33%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Weapons_LongGuns</tt></td></tr>
<tr><td><b>16%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Weapons_Pistols</tt></td></tr>
<tr><td><b>12%</b></td><td><tt>1x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Weapons_Launchers</tt></td></tr>
<tr><td><b>11%</b></td><td><tt>3x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Shields</tt></td></tr>
<tr><td><b>11%</b></td><td><tt>3x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_GrenadeMods</tt></td></tr>
<tr><td><b>11%</b></td><td><tt>3x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_ClassMods</tt></td></tr>
<tr><td><b>7%</b></td><td><tt>3x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Artifacts</pre></tt></td></tr>
</table>

![GD_Balance_Treasure.ChestGrades.ObjectGrade_DahlWeaponChest](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/dahlweaponchest.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.ChestGrades.ObjectGrade_DahlWeaponChest`

**Actual Loot Pool:** `GD_Itempools.ListDefs.WeaponChestWhiteLoot` *(can change with `set`)*

*(Same as above)*

![GD_Balance_Treasure.ChestGrades.ObjectGrade_HypWeaponChest](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/hypweaponchest.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.ChestGrades.ObjectGrade_HypWeaponChest`

**Actual Loot Pool:** `GD_Itempools.ListDefs.WeaponChestWhiteLoot` *(can change with `set`)*

*(Same as above)*

![GD_Balance_Treasure.ChestGrades.ObjectGrade_BanditWeaponChest](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/banditpotty.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.ChestGrades.ObjectGrade_BanditWeaponChest`

**Actual Loot Pool:** `GD_Itempools.ListDefs.WeaponChestBanditLoot` *(can change with `set`)*

<table>
<tr><td><b>34%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Weapons_LongGuns</tt></td></tr>
<tr><td><b>17%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Weapons_Pistols</tt></td></tr>
<tr><td><b>11%</b></td><td><tt>1x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Weapons_Launchers</tt></td></tr>
<tr><td><b>11%</b></td><td><tt>3x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Shields</tt></td></tr>
<tr><td><b>11%</b></td><td><tt>3x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_GrenadeMods</tt></td></tr>
<tr><td><b>11%</b></td><td><tt>3x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_ClassMods</tt></td></tr>
<tr><td><b>4%</b></td><td><tt>3x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Artifacts</tt></td></tr>
</table>

![GD_Sage_Lootables.Balance.ObjectGrade_TribalChest](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/tribalchest.png)

**Main Loot Definition Class:** `GD_Sage_Lootables.Balance.ObjectGrade_TribalChest`

**Actual Loot Pool:** `GD_Itempools.ListDefs.WeaponChestBanditLoot` *(can change with `set`)*

*(Same as above)*

![GD_Aster_Lootables.Balance.ObjectGrade_MimicChest_NoMimic](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/mimicnomimic.png)

**Main Loot Definition Class:** `GD_Aster_Lootables.Balance.ObjectGrade_MimicChest_NoMimic`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

<table>
<tr><td><b>31%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Weapons_LongGuns</tt><br>
  <tt>2x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Weapons_Pistols</tt></td></tr>
<tr><td><b>16%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Weapons_Pistols</tt></td></tr>
<tr><td><b>9%</b></td><td><tt>1x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Weapons_Launchers</tt></td></tr>
<tr><td><b>8%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Items</tt></td></tr>
<tr><td><b>8%</b></td><td><i>(<b>NOTE:</b> There is an error in this pool which prevents it from actually being used)</i><br>
<tt>4x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Shields</tt></td></tr>
<tr><td><b>8%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_GrenadeMods</tt></td></tr>
<tr><td><b>8%</b></td><td><tt>4x GD_Aster_ItemPools.ClassModPools.Pool_ClassMod_00_Aster</tt></td></tr>
<tr><td><b>5%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Weapons_LongGuns</tt><br>
  <tt>1x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Shields</tt><br>
  <tt>1x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_GrenadeMods</tt></td></tr>
<tr><td><b>5%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Artifacts</tt> (+eridium, cash)</td></tr>
</table>

# Containers With Mostly Custom Pools

![GD_Orchid_TreasureChests.InteractiveObjects.ObjectGrade_PirateChest_EndGame](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/piratechestendgame.png)

**Main Loot Definition Class:** `GD_Orchid_TreasureChests.InteractiveObjects.ObjectGrade_PirateChest_EndGame`

**Actual Loot Pool:** `GD_Orchid_ItemPools.ListDefs.PirateChestEndGameLoot` *(must be hotfixed)*

<table>
<tr><td><b>32%</b></td><td><tt>2x GD_Orchid_ItemPools.EndGame.Pool_PirateChest_EndGame_LongGuns</tt></td></tr>
<tr><td><b>7%</b></td><td><tt>1x GD_Orchid_ItemPools.EndGame.Pool_PirateChest_EndGame_LongGuns</tt><br>
  <tt>2x GD_Orchid_ItemPools.EndGame.Pool_PirateChest_EndGame_Shields</tt></td></tr>
<tr><td><b>7%</b></td><td><tt>1x GD_Orchid_ItemPools.EndGame.Pool_PirateChest_EndGame_LongGuns</tt><br>
  <tt>2x GD_Orchid_ItemPools.EndGame.Pool_PirateChest_EndGame_ClassMods</tt></td></tr>
<tr><td><b>7%</b></td><td><tt>1x GD_Orchid_ItemPools.EndGame.Pool_PirateChest_EndGame_LongGuns</tt><br>
  <tt>2x GD_Orchid_ItemPools.EndGame.Pool_PirateChest_EndGame_GrenadeMods</tt></td></tr>
<tr><td><b>7%</b></td><td><tt>1x GD_Orchid_ItemPools.EndGame.Pool_PirateChest_EndGame_LongGuns</tt><br>
  <tt>2x GD_Itempools.ArtifactPools.Pool_ArtifactsReward</tt></td></tr>
<tr><td><b>6%</b></td><td><tt>2x GD_Orchid_ItemPools.EndGame.Pool_PirateChest_EndGame_Pistols</tt><br>
  <tt>2x GD_Orchid_ItemPools.EndGame.Pool_PirateChest_EndGame_Shields</tt></td></tr>
<tr><td><b>6%</b></td><td><tt>2x GD_Orchid_ItemPools.EndGame.Pool_PirateChest_EndGame_Pistols</tt><br>
  <tt>2x GD_Orchid_ItemPools.EndGame.Pool_PirateChest_EndGame_ClassMods</tt></td></tr>
<tr><td><b>6%</b></td><td><tt>2x GD_Orchid_ItemPools.EndGame.Pool_PirateChest_EndGame_Pistols</tt><br>
  <tt>2x GD_Orchid_ItemPools.EndGame.Pool_PirateChest_EndGame_GrenadeMods</tt></td></tr>
<tr><td><b>6%</b></td><td><tt>2x GD_Orchid_ItemPools.EndGame.Pool_PirateChest_EndGame_Pistols</tt><br>
  <tt>2x GD_Itempools.ArtifactPools.Pool_ArtifactsReward</tt></td></tr>
<tr><td><b>13%</b></td><td><tt>1x GD_Orchid_ItemPools.EndGame.Pool_PirateChest_EndGame_Launchers</tt></td></tr>
</table>

![](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/dicechest.png)

**Main Loot Definition Class:** `GD_Aster_Lootables.Balance.ObjectGrade_DiceChest`

**Actual Loot Pool:** *n/a*

This one pulls from many various pools, based on the die roll.  The most interesting ones are probably:

* `GD_Aster_ItemPools.DiceChestPools.Pool_DiceChest_1_VeryLowRoll_Longs`
* `GD_Aster_ItemPools.DiceChestPools.Pool_DiceChest_2_LowRoll_Longs`
* `GD_Aster_ItemPools.DiceChestPools.Pool_DiceChest_2_LowRoll_Pistols`
* `GD_Aster_ItemPools.DiceChestPools.Pool_DiceChest_3_HighRoll_Longs`
* `GD_Aster_ItemPools.DiceChestPools.Pool_DiceChest_4_VeryHighRoll_Launchers`
* `GD_Aster_ItemPools.DiceChestPools.Pool_DiceChest_4_VeryHighRoll_Longs`
* `GD_Aster_ItemPools.DiceChestPools.Pool_DiceChest_4_VeryHighRoll_Pistols`
* `GD_Aster_ItemPools.DiceChestPools.Pool_DiceChest_5_LegendaryRoll_Longs`

I think that the "VeryHighRoll" pools only trigger on a single 20, and "LegendaryRoll" only triggers on a double-20.

# Smaller Custom Containers Which At Least Occasionally Drop Loot

![GD_Balance_Treasure.LootableGrades.ObjectGrade_StorageLocker](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/storagelocker.png)

**Main Loot Definition Classes:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_StorageLocker`  
`GD_Balance_Treasure.LootableGradesTrap.MidgetBandit.ObjectGrade_StorageLocker_MidgetBandit`  
`GD_Balance_Treasure.LootableGradesTrap.MidgetHyperion.ObjectGrade_StorageLocker_MidgetHyperion`

**Actual Loot Pool:**
* Main Class: `GD_Itempools.ListDefs.StorageLockerLoot` *(can change with `set`)*
* Loot Midget Versions: *(defined directly, must use hotfix on main loot definition class)*

**Main Class:** *(have not actually looked at the loot midget pools)*

<table>
<tr><td><b>83%</b></td><td>Cash+Ammo</td></tr>
<tr><td><b>6%</b></td><td><tt>1x GD_Itempools.LootablePools.Pool_Locker_Items_SMGsAndPistols</tt></td></tr>
<tr><td><b>5%</b></td><td><tt>1x GD_Itempools.ShieldPools.Pool_Shields_All</tt></td></tr>
<tr><td><b>3%</b></td><td><tt>1x GD_Itempools.GrenadeModPools.Pool_GrenadeMods_All</tt></td></tr>
<tr><td><b>2%</b></td><td>Eridium Stick</td></tr>
<tr><td><b>0.41%</b></td><td>Eridium Bar</td></tr>
<tr><td><b>0.41%</b></td><td><tt>1x GD_Itempools.LootablePools.Pool_Locker_Items_SMGsAndPistols</tt><br>
  <tt>1x GD_Itempools.GrenadeModPools.Pool_GrenadeMods_All</tt></td></tr>
</table>

![GD_Balance_Treasure.LootableGrades.ObjectGrade_Cardboard_Box](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/cardboardbox.png)

**Main Loot Definition Classes:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_Cardboard_Box`  
`GD_Balance_Treasure.LootableGradesTrap.MidgetBandit.ObjectGrade_CardboardBox_MidgetBandit`  
`GD_Balance_Treasure.LootableGradesTrap.MidgetHyperion.ObjectGrade_CardboardBox_MidgetHyperion`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

**Main Class:** *(have not actually looked at the loot midget pools)*

**NOTE:** The health drops in this pool become more likely when the player is injured.

<table>
<tr><td><b>83%</b></td><td>(ammo)</td></tr>
<tr><td><b>8%</b></td><td><tt>1x GD_Itempools.WeaponPools.Pool_Weapons_Pistols</tt></td></tr>
<tr><td><b>6%</b></td><td>(health)</td></tr>
<tr><td><b>2%</b></td><td>(eridium stick)</td></tr>
<tr><td><b>0.41%</b></td><td>(eridium bar)</td></tr>
</table>

![GD_Balance_Treasure.LootableGrades.ObjectGrade_Dumpster](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/dumpster.png)

**Main Loot Definition Classes:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_Dumpster`  
`GD_Balance_Treasure.LootableGradesTrap.MidgetBandit.ObjectGrade_Dumpster_MidgetBandit`  
`GD_Balance_Treasure.LootableGradesTrap.BugMorph.ObjectGrade_Dumpster_BugMorph`  
`GD_Balance_Treasure.LootableGradesTrap.MidgetHyperion.ObjectGrade_Dumpster_MidgetHyperion`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

**Main Class:** *(have not actually looked at the loot midget pools)*

<table>
<tr><td><b>50%</b></td><td><tt>1x GD_Itempools.LootablePools.Pool_Dumpster_Guns</tt> (plus ammo/cash)</tr></td>
<tr><td><b>50%</b></td><td><tt>1x GD_Itempools.LootablePools.Pool_Dumpster_Guns</tt> (plus ammo/cash)</tr></td>
</table>

![GD_Balance_Treasure.LootableGrades.ObjectGrade_Bandit_Cooler](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/banditcooler.png)

**Main Loot Definition Classes:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_Bandit_Cooler`
`GD_Balance_Treasure.LootableGradesTrap.MidgetBandit.ObjectGrade_BanditCooler_MidgetBandit`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

<table>
<tr><td><b>32%</b></td><td>(money)</td></tr>
<tr><td><b>26%</b></td><td>(money)</td></tr>
<tr><td><b>26%</b></td><td>(ammo)</td></tr>
<tr><td><b>13%</b></td><td><tt>1x GD_Itempools.WeaponPools.Pool_Weapons_Pistols</tt></td></tr>
<tr><td><b>1%</b></td><td>(rocket ammo)</td></tr>
<tr><td><b>1%</b></td><td>(eridium stick)</td></tr>
<tr><td><b>0.26%</b></td><td>(eridium bar)</td></tr>
</table>

![GD_Balance_Treasure.LootableGrades.ObjectGrade_Safe](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/safe.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_Safe`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

<table>
<tr><td><b>65%</b></td><td>(money)</td></tr>
<tr><td><b>6%</b></td><td><tt>1x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_GrenadeMods</tt></td></tr>
<tr><td><b>6%</b></td><td><tt>1x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Shields</tt><br>
<tt>1x GD_Itempools.ArtifactPools.Pool_ArtifactsAll</tt></td></tr>
<tr><td><b>6%</b></td><td><tt>1x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Weapons_Pistols</tt></td></tr>
<tr><td><b>6%</b></td><td>(eridium stick, money)</td></tr>
<tr><td><b>6%</b></td><td><tt>1x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_GrenadeMods</tt></td></tr>
<tr><td><b>3%</b></td><td>(eridium bar, money)</td></tr>
</table>

![GD_Aster_Lootables.Balance.ObjectGrade_CashChest](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/astercashchest.png)

**Main Loot Definition Class:** `GD_Aster_Lootables.Balance.ObjectGrade_CashChest`

**Actual Loot Pool:** `GD_Aster_ItemPools.ListDefs.CashChestLoot` *(must be hotfixed)*

<table>
<tr><td><b>100%</b></td><td>(cash+ammo)</td></tr>
<tr><td><b>0.05%</b></td><td><tt>1x GD_Aster_ItemPools.ClassModPools.Pool_ClassMod_00_Aster</tt></td></tr>
<tr><td><b>0.05%</b></td><td>(customization)</td></tr>
</table>

![GD_Aster_Lootables.Balance.ObjectGrade_Urn](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/urn.png)

**Main Loot Definition Class:** `GD_Aster_Lootables.Balance.ObjectGrade_Urn`

**Actual Loot Pool:** `GD_Aster_ItemPools.ListDefs.UrnLoot` *(must be hotfixed)*

<table>
<tr><td><b>95%</b></td><td><tt>1x GD_Itempools.Treasure_NestPools.Pool_Nest_Items</tt> (+ammo, health, etc)<br>
Very small chance for <tt>1x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Artifacts</tt></td></tr>
<tr><td><b>5%</b></td><td>(money (including crystals), eridium)</td></tr>
<tr><td><b>0.05%</b></td><td>(crystals (money))</td></tr>
</table>

![GD_Lobelia_CardboardCutout.Balance.ObjectGrade_CardboardCutout](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/jackcutout.png)

*(in Digistruct Peak, not Opportunity)*

**Main Loot Definition Class:** `GD_Lobelia_CardboardCutout.Balance.ObjectGrade_CardboardCutout`

**Actual Loot Pool:** `GD_Lobelia_CardboardCutout.ListDefs.CardboardCutoutLoot` *(must be hotfixed)*

<table>
<tr><td><b>95%</b></td><td><tt>1x GD_Itempools.Treasure_NestPools.Pool_Nest_Items</tt> (+ammo, health, etc)<br>
Very small chance for <tt>1x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Artifacts</tt></td></tr>
<tr><td><b>5%</b></td><td>(money (including crystals), eridium)</td></tr>
<tr><td><b>0.05%</b></td><td>(crystals (money))</td></tr>
</table>

# Containers Using "StandardPileLoot"

![GD_Balance_Treasure.LootableGrades.ObjectGrade_Propane](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/propane.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_Propane`

**Actual Loot Pool:** `GD_Itempools.ListDefs.StandardPileLoot` *(can change with `set`)*

<table>     
<tr><td><b>100%</b></td><td><tt>1x GD_Itempools.Treasure_NestPools.Pool_Nest_Items</tt> (plus health, ammo, skins)</td></tr>
</table>

![GD_Balance_Treasure.LootableGrades.ObjectGrade_BanditGasTank](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/banditgastank.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_BanditGasTank`

**Actual Loot Pool:** `GD_Itempools.ListDefs.StandardPileLoot` *(twice!)* *(can change with `set`)*

*(Same as above)*

![GD_Balance_Treasure.LootableGrades.ObjectGrade_BullyMongPile](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/piles.png)

**Main Loot Definition Classes:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_BullyMongPile`  
`GD_Balance_Treasure.LootableGrades.ObjectGrade_JunkPile`  
`GD_Balance_Treasure.LootableGrades.ObjectGrade_SkagPile`  
`GD_Balance_Treasure.LootableGrades.ObjectGrade_SpiderantPile`  
`GD_Balance_Treasure.LootableGrades.ObjectGrade_StalkerPile`  
`GD_Balance_Treasure.LootableGrades.ObjectGrade_StalkerPileCeiling`  
`GD_Balance_Treasure.LootableGrades.ObjectGrade_StalkerPilePillar`  
`GD_Aster_Lootables.Balance.ObjectGrade_SpiderCocoon`

**Actual Loot Pool:** `GD_Itempools.ListDefs.StandardPileLoot` *(can change with `set`)*

*(Same as above)*

![GD_Balance_Treasure.LootableGrades.ObjectGrade_BugMorphPile](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/varkid.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_BugMorphPile`

**HOWEVER:** Unlike all the other standard Piles, the link to the loot drop happens in a `BehaviorProviderDefinition` object, via: `GD_Balance_Treasure.InteractiveObjects.InteractiveObj_BugMorphPile:BehaviorProviderDefinition_13.Behavior_SpawnItems_25`

**Actual Loot Pool:** `GD_Itempools.ListDefs.StandardPileLoot` *(can change with `set`)*

*(Same as above)*

![GD_Balance_Treasure.LootableGrades.ObjectGrade_BullyMongPile_AlwaysHealth](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/bullymong.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_BullyMongPile_AlwaysHealth`

**Actual Loot Pool:** `GD_Itempools.ListDefs.StandardPileLoot_AlwaysHealth` *(can change with `set`)*

*(This pool looks like it's actually no different from the non-`AlwaysHealth` pile pool...)*

<table>     
<tr><td><b>100%</b></td><td><tt>1x GD_Itempools.Treasure_NestPools.Pool_Nest_Items</tt> (plus health, ammo, skins)</td></tr>
</table>

![GD_FrozenNPC.LootableGrades.ObjectGrade_FrozenNPC_1](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/frozennpc.png)

**Main Loot Definition Class:** `GD_FrozenNPC.LootableGrades.ObjectGrade_FrozenNPC_1`

**Actual Loot Pools:** `GD_Itempools.ListDefs.StandardPileLoot` *(can change with `set`)*  
*(also defines a small cash drop directly, which would have to be hotfixed)*

*(Same as above)*

# Containers Which Only Drop Ammo/Money/etc (No Gear)

I hadn't bothered to actually grab the drop pools from these, since I'm personally only interested in gear drops.

![GD_Balance_Treasure.LootableGrades.ObjectGrade_DahlAmmo](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/dahlammo.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_DahlAmmo`

**Actual Loot Pool:** `GD_Itempools.ListDefs.AmmoCrateLoot` *(can change with `set`)*

![GD_Balance_Treasure.LootableGrades.ObjectGrade_MilitaryCrate](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/militarycrate.png)

**Main Loot Definition Classes:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_MilitaryCrate`  
`GD_Balance_Treasure.LootableGradesTrap.MidgetBandit.ObjectGrade_MilitaryCrate_MidgetBandit`  
`GD_Balance_Treasure.LootableGradesTrap.MidgetHyperion.ObjectGrade_MilitaryCrate_MidgetHyperion`  
`GD_Balance_Treasure.LootableGradesUnique.ObjectGrade_MilitaryCrate_Bagman` *(only in The Holy Spirits)*

**Actual Loot Pools:** `GD_Itempools.ListDefs.AmmoCrateLoot` *(can change with `set`)*  
*("Bagman" crate specified directly and must be hotfixed)*

![GD_Aster_Lootables.Balance.ObjectGrade_AmmoChest](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/asterammochest.png)

**Main Loot Definition Class:** `GD_Aster_Lootables.Balance.ObjectGrade_AmmoChest`

**Actual Loot Pool:** `GD_Itempools.ListDefs.AmmoCrateLoot` *(can change with `set`)*

![GD_Balance_Treasure.LootableGrades.ObjectGrade_HyperionAmmo](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/hyperionammo.png)

**Main Loot Definition Classes:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_HyperionAmmo`  
`GD_Balance_Treasure.LootableGradesTrap.MidgetHyperion.ObjectGrade_HyperionAmmo_MidgetHyperion`

**Actual Loot Pool:** `GD_Itempools.ListDefs.AmmoCrateLoot_Hyp` *(can change with `set`)*

![GD_Balance_Treasure.LootableGrades.ObjectGrade_Bandit_Ammo](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/banditammo.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_Bandit_Ammo`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

![GD_Balance_Treasure.LootableGrades.ObjectGrade_Mailbox](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/mailbox.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_Mailbox`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

![GD_Balance_Treasure.LootableGrades.ObjectGrade_MailboxBandit](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/mailboxbandit.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_MailboxBandit`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

![GD_Balance_Treasure.LootableGrades.ObjectGrade_StrongBox](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/strongbox.png)

**Main Loot Definition Classes:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_StrongBox`
`GD_Balance_Treasure.LootableGrades.ObjectGrade_StrongBox_CashOnly`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

![GD_Balance_Treasure.LootableGrades.ObjectGrade_LaundryMachine](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/laundrymachine.png)

**Main Loot Definition Classes:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_LaundryMachine`  
`GD_Balance_Treasure.LootableGradesTrap.MidgetBandit.ObjectGrade_LaundryMachine_MidgetBandit`  
`GD_Balance_Treasure.LootableGradesTrap.MidgetHyperion.ObjectGrade_LaundryMachine_MidgetHyperion`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

![GD_Balance_Treasure.LootableGrades.ObjectGrade_Cashbox](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/cashbox.png)

**Main Loot Definition Classes:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_Cashbox`
`GD_Balance_Treasure.LootableGrades.ObjectGrade_Cashbox_CashOnly`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

![GD_Balance_Treasure.LootableGrades.ObjectGrade_Toilet](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/toilet.png)

**Main Loot Definition Classes:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_Toilet`  
`GD_Balance_Treasure.LootableGradesTrap.MidgetBandit.ObjectGrade_Toilet_MidgetBandit`  
`GD_Balance_Treasure.LootableGradesTrap.MidgetHyperion.ObjectGrade_Toilet_MidgetHyperion`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

![GD_Balance_Treasure.LootableGrades.ObjectGrade_MiniFridge](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/minifridge.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_MiniFridge`

**Actual Loot Pools:** `GD_Itempools.ListDefs.HealthODDSLootables` *(can change with `set`)*  
*(also has some loot specified directly, which would have to be hotfixed)*

![GD_Balance_Treasure.LootableGrades.ObjectGrade_DahlSmallBox](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/dahlsmallbox.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_DahlSmallBox`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

![GD_Balance_Treasure.LootableGrades.ObjectGrade_DahlCooler](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/dahlcooler.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_DahlCooler`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

![GD_Balance_Treasure.LootableGrades.ObjectGrade_HyperionMinibox](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/hyperionminibox.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_HyperionMinibox`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

![GD_Balance_Treasure.LootableGrades.ObjectGrade_HyperionSmallbox](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/hyperionsmallbox.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_HyperionSmallbox`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

![GD_Orchid_TreasureChests.InteractiveObjects.ObjectGrade_PirateChest_Ammo](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/piratechestammo.png)

**Main Loot Definition Classes:** `GD_Orchid_TreasureChests.InteractiveObjects.ObjectGrade_PirateChest_Ammo`
`GD_Nasturtium_Lootables.InteractiveObjects.ObjectGrade_NastChest_Ammo`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

![GD_Sage_Lootables.Balance.ObjectGrade_TribalHyperionBox](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/sagehypweaponchest.png)

**Main Loot Definition Class:** `GD_Sage_Lootables.Balance.ObjectGrade_TribalHyperionBox`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

![GD_Allium_Lootables.Balance.Balance_Stove](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/stove.png)

**Main Loot Definition Class:** `GD_Allium_Lootables.Balance.Balance_Stove`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

![GD_Allium_Lootables.Balance.Balance_Xmas_Present](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/present.png)

**Main Loot Definition Class:** `GD_Allium_Lootables.Balance.Balance_Xmas_Present`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

![GD_Flax_Lootables.Balance.Balance_JackOLantern](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/jackolantern.png)

**Main Loot Definition Classes:** `GD_Flax_Lootables.Balance.Balance_JackOLantern`
`GD_Flax_Lootables.Balance.Balance_JackOLantern_PumplingSpawn`

**NOTE:** The actual drops are defined inside these BPDs, though:
* `GD_Flax_Lootables.IOs.IO_JackOLantern:BehaviorProviderDefinition_1.Behavior_SpawnItems_0`  
* `GD_Flax_Lootables.IOs.IO_JackOLantern:BehaviorProviderDefinition_1.Behavior_SpawnItems_1`

**Actual Loot Pool:** *(real definition is in BPD; direct definition is present, but not used.  Must be hotfixed)*

![GD_Nasturtium_Lootables.Balance.Balance_Balloons](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/balloons.png)

**Main Loot Definition Class:** `GD_Nasturtium_Lootables.Balance.Balance_Balloons`

**NOTE:** The actual drops are defined inside these BPDs, though:
* `GD_Nasturtium_Lootables.IOs.IO_Balloons:BehaviorProviderDefinition_1.Behavior_SpawnItems_7`

**Actual Loot Pool:** *(real definition is in BPD; direct definition is present, but not used.  Must be hotfixed)*

![GD_Nasturtium_Lootables.Balance.Balance_EasterEgg1?](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containers/egg.png)

**Main Loot Definition Classes:** `GD_Nasturtium_Lootables.Balance.Balance_EasterEgg1`  
`GD_Nasturtium_Lootables.Balance.Balance_EasterEgg2`  
`GD_Nasturtium_Lootables.Balance.Balance_EasterEgg3`

**NOTE:** The actual drops are defined inside these BPDs, though:
* `GD_Nasturtium_Lootables.IOs.IO_EasterEgg1:BehaviorProviderDefinition_1.Behavior_SpawnItems_24`
* `GD_Nasturtium_Lootables.IOs.IO_EasterEgg2:BehaviorProviderDefinition_1.Behavior_SpawnItems_28`
* `GD_Nasturtium_Lootables.IOs.IO_EasterEgg3:BehaviorProviderDefinition_1.Behavior_SpawnItems_32`

**Actual Loot Pool:** *(real definition is in BPD; direct definition is present, but not used.  Must be hotfixed)*

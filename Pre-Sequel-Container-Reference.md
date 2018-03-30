This page is a reference of the containers found in Borderlands: The Pre-Sequel (and associated DLC), and the classes/objects used to determine what loot gets generated when opening the container.

* [Overview](#overview)
* [Notes](#notes)
* [Containers Which Mostly Pull from the Epic Chest Pools](#containers-which-mostly-pull-from-the-epic-chest-pools)
* [Containers Which Mostly Pull From The Regular Chest Pools](#containers-which-mostly-pull-from-the-regular-chest-pools)
* [Hybrid Chests](#hybrid-chests)
* [Smaller Custom Containers Which At Least Occasionally Drop Loot](#smaller-custom-containers-which-at-least-occasionally-drop-loot)
* [Containers Using "StandardPileLoot"](#containers-using-standardpileloot)
* [Containers Which Only Drop Ammo/Money/etc (No Gear)](#containers-which-only-drop-ammomoneyetc-no-gear)
* [Other Special Containers](#other-special-containers)

**TODO:**
* Itemize the `PopulationDefinition` objects for each of these
* Enumerate the valid attachment slots for each container

# Overview

Containers in BL2/TPS have various attachment points defined on the container's 3D model, generally named like `Ammo1`, `Ammo2`, `Gun1`, `Gun2`, `Grenade1`, etc.  The `InteractiveObjectBalanceDefinition` object for each container is where the game says what items should get attached where.  For instance, the object `GD_Balance_Treasure.ChestGrades.ObjectGrade_DahlEpic` (the gigantic blue Dahl chest) has the following named loot configurations:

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

Any mention of `MoonItems` in the pools means Oz Kits.

# Containers Which Mostly Pull from the Epic Chest Pools

![GD_Balance_Treasure.ChestGrades.ObjectGrade_DahlEpic](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/dahlepic.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.ChestGrades.ObjectGrade_DahlEpic`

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
<tr><td><b>5%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_MoonItems</tt><br>
<tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_Pistols</tt></td></tr>
</table>

![GD_Balance_Treasure.ChestGrades.ObjectGrade_TreasureChest](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/treasurechest.png)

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
<tr><td><b>5%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_MoonItems</tt></td></tr>
</table>

![GD_Balance_Treasure.ChestGrades.ObjectGrade_8bitTreasureChest](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/8bittreasure.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.ChestGrades.ObjectGrade_8bitTreasureChest`

**Actual Loot Pool:** `GD_Itempools.ListDefs.EpicChestRedLoot` *(can change with `set`)*

*(Same as above)*

![GD_Ma_Balance_Treasure.ChestGrades.ObjectGrade_TreasureChest_Glitched](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/ma_treasurechest_glitch.png)

**Main Loot Definition Class:** `GD_Ma_Balance_Treasure.ChestGrades.ObjectGrade_TreasureChest_Glitched`

**Actual Loot Pool:** `GD_Ma_ItemPools.ListDefs.EpicChestRedLoot_Marigold` *(can change with `set`)*

<table>
<tr><td><b>31%</b></td><td><tt>2x GD_Ma_ItemPools.Treasure_ChestPools.Pool_EpicChest_Weapons_LongGuns_Epic_Marigold</tt></td></tr>
<tr><td><b>16%</b></td><td><tt>4x GD_Ma_ItemPools.Treasure_ChestPools.Pool_EpicChest_Weapons_Pistols_Epic_Marigold</tt></td></tr>
<tr><td><b>9%</b></td><td><tt>1x GD_Ma_ItemPools.Treasure_ChestPools.Pool_EpicChest_Weapons_Launchers_Epic_Marigold</tt></td></tr>
<tr><td><b>8%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Items</tt></td></tr>
<tr><td><b>8%</b></td><td><i>(<b>NOTE:</b> There is an error in this pool which prevents it from actually being used)</i><br>
<tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Shields</tt></td></tr>
<tr><td><b>8%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_GrenadeMods</tt></td></tr>
<tr><td><b>8%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_ClassMods</tt></td></tr>
<tr><td><b>5%</b></td><td><tt>2x GD_Ma_ItemPools.Treasure_ChestPools.Pool_EpicChest_Weapons_LongGuns_Epic_Marigold</tt><br>
<tt>1x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Shields</tt><br>
<tt>1x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_GrenadeMods</tt></td></tr>
<tr><td><b>5%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_MoonItems</tt></td></tr>
</table>

![GD_Balance_Treasure.ChestGrades.ObjectGrade_TreasureChest_Moonstone](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/moonstone.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.ChestGrades.ObjectGrade_TreasureChest_Moonstone`

**Actual Loot Pool:** `GD_Itempools.ListDefs.EpicChestMoonstoneLoot` *(can change with `set`)*

<table>
<tr><td><b>24%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChestMoonstone_Weapons_LongGuns</tt></td></tr>
<tr><td><b>24%</b></td><td><tt>4x GD_Itempools.WeaponPools.Pool_Weapons_Pistols_Moonstone</tt></td></tr>
<tr><td><b>14%</b></td><td><tt>1x GD_Itempools.WeaponPools.Pool_Weapons_Launchers_Moonstone</tt></td></tr>
<tr><td><b>10%</b></td><td><tt>4x GD_Itempools.ShieldPools.Pool_Shields_All_Moonstone</tt></td></tr>
<tr><td><b>10%</b></td><td><tt>4x GD_Itempools.GrenadeModPools.Pool_GrenadeMods_All_Moonstone</tt></td></tr>
<tr><td><b>10%</b></td><td><tt>4x GD_Itempools.ClassModPools.Pool_ClassMod_All_Moonstone</tt></td></tr>
<tr><td><b>10%</b></td><td><tt>2x GD_Itempools.MoonItemPools.Pool_MoonItem_All_Moonstone</tt></td></tr>
</table>

![GD_Balance_Treasure.ChestGrades.ObjectGrade_HyperionChest](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/hyperionchest.png)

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
<tr><td><b>6%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_MoonItems</tt></td></tr>
</table>

![GD_Ma_Balance_Treasure.ChestGrades.ObjectGrade_HyperionChest_Glitched](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/ma_hyperionchest_glitch.png)

**Main Loot Definition Class:** `GD_Ma_Balance_Treasure.ChestGrades.ObjectGrade_HyperionChest_Glitched`

**Actual Loot Pool:** `GD_Ma_ItemPools.ListDefs.EpicChestHyperionLoot_Marigold` *(can change with `set`)*

<table>
<tr><td><b>36%</b></td><td><tt>2x GD_Ma_ItemPools.Treasure_ChestPools.Pool_EpicChest_Weapons_LongGuns_Marigold</tt></td></tr>
<tr><td><b>18%</b></td><td><tt>4x GD_Ma_ItemPools.Treasure_ChestPools.Pool_EpicChest_Weapons_Pistols_Marigold</tt></td></tr>
<tr><td><b>11%</b></td><td><tt>1x GD_Ma_ItemPools.Treasure_ChestPools.Pool_EpicChest_Weapons_Launchers_Marigold</tt></td></tr>
<tr><td><b>10%</b></td><td><i>(<b>NOTE:</b> There is an error in this pool which prevents it from actually being used)</i><br>
<tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Shields</tt></td></tr>
<tr><td><b>10%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_GrenadeMods</tt></td></tr>
<tr><td><b>10%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_ClassMods</tt></td></tr>
<tr><td><b>6%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_MoonItems</tt></td></tr>
</table>

![GD_Meteorites.Balance.ObjectGrade_Meteorite_LootPile_Chest](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/meteoritechest.png)

**Main Loot Definition Class:** `GD_Meteorites.Balance.ObjectGrade_Meteorite_LootPile_Chest`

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
<tr><td><b>5%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_MoonItems</tt><br>
<tt>2x GD_Itempools.Treasure_ChestPools.Pool_EpicChest_Weapons_Pistols</tt></td></tr>
</table>

# Containers Which Mostly Pull From The Regular Chest Pools

![GD_Balance_Treasure.ChestGrades.ObjectGrade_BanditWeaponChest](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/banditweapon.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.ChestGrades.ObjectGrade_BanditWeaponChest`

**Actual Loot Pool:** `GD_Itempools.ListDefs.WeaponChestBanditLoot` *(can change with `set`)*

<table>
<tr><td><b>33%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Weapons_LongGuns</tt></td></tr>
<tr><td><b>17%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Weapons_Pistols</tt></td></tr>
<tr><td><b>12%</b></td><td><tt>1x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Weapons_Launchers</tt></td></tr>
<tr><td><b>11%</b></td><td><tt>3x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Shields</tt></td></tr>
<tr><td><b>11%</b></td><td><tt>3x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_GrenadeMods</tt></td></tr>
<tr><td><b>11%</b></td><td><tt>3x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_ClassMods</tt></td></tr>
<tr><td><b>4%</b></td><td><tt>3x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_MoonItems</tt></td></tr>
</table>

![GD_Balance_Treasure.ChestGrades.ObjectGrade_DahlWeaponChest](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/dahlweapon.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.ChestGrades.ObjectGrade_DahlWeaponChest`

**Actual Loot Pool:** `GD_Itempools.ListDefs.WeaponChestWhiteLoot` *(can change with `set`)*

<table>
<tr><td><b>33%</b></td><td><tt>2x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Weapons_LongGuns</tt></td></tr>
<tr><td><b>16%</b></td><td><tt>4x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Weapons_Pistols</tt></td></tr>
<tr><td><b>12%</b></td><td><tt>1x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Weapons_Launchers</tt></td></tr>
<tr><td><b>11%</b></td><td><tt>3x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Shields</tt></td></tr>
<tr><td><b>11%</b></td><td><tt>3x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_GrenadeMods</tt></td></tr>
<tr><td><b>11%</b></td><td><tt>3x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_ClassMods</tt></td></tr>
<tr><td><b>7%</b></td><td><tt>3x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_MoonItems</tt></td></tr>
</table>

![GD_Balance_Treasure.LootableGrades.ObjectGrade_MetalCrate](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/metalcrate.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_MetalCrate`

**Actual Loot Pool:** `GD_Itempools.ListDefs.WeaponChestWhiteLoot` *(can change with `set`)*

*(Same as above)*

![GD_Balance_Treasure.ChestGrades.ObjectGrade_8bitDahlWeaponChest](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/8bitdahlweapon.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.ChestGrades.ObjectGrade_8bitDahlWeaponChest`

**Actual Loot Pool:** `GD_Itempools.ListDefs.WeaponChestWhiteLoot` *(can change with `set`)*

*(Same as above)*

![GD_Balance_Treasure.ChestGrades.ObjectGrade_HypWeaponChest](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/hypweaponchest.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.ChestGrades.ObjectGrade_HypWeaponChest`

**Actual Loot Pool:** `GD_Itempools.ListDefs.WeaponChestWhiteLoot` *(can change with `set`)*

*(Same as above)*

![GD_Ma_Balance_Treasure.ChestGrades.ObjectGrade_HypWeaponChest_Marigold](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/ma_hypweaponchest.png)

**Main Loot Definition Class:** `GD_Ma_Balance_Treasure.ChestGrades.ObjectGrade_HypWeaponChest_Marigold`

**Actual Loot Pool:** `GD_Itempools.ListDefs.WeaponChestWhiteLoot` *(can change with `set`)*

*(Same as above)*

# Hybrid Chests

![GD_Ma_Balance_Treasure.ChestGrades.ObjectGrade_HypWeaponChest_Glitched](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/ma_hypweaponchest_glitch.png)

**Main Loot Definition Class:** `GD_Ma_Balance_Treasure.ChestGrades.ObjectGrade_HypWeaponChest_Glitched`

**Actual Loot Pool:** `GD_Ma_ItemPools.ListDefs.WeaponChestWhiteLoot_Marigold` *(can change with `set`)*

<table>
<tr><td><b>33%</b></td><td><tt>2x GD_Ma_ItemPools.Treasure_ChestPools.Pool_EpicChest_Weapons_LongGuns_Epic_Marigold</tt></td></tr>
<tr><td><b>16%</b></td><td><tt>4x GD_Ma_ItemPools.Treasure_ChestPools.Pool_EpicChest_Weapons_Pistols_Epic_Marigold</tt></td></tr>
<tr><td><b>12%</b></td><td><tt>1x GD_Ma_ItemPools.Treasure_ChestPools.Pool_EpicChest_Weapons_Launchers_Epic_Marigold</tt></td></tr>
<tr><td><b>11%</b></td><td><tt>3x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Shields</tt></td></tr>
<tr><td><b>11%</b></td><td><tt>3x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_GrenadeMods</tt></td></tr>
<tr><td><b>11%</b></td><td><tt>3x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_ClassMods</tt></td></tr>
<tr><td><b>7%</b></td><td><tt>3x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_MoonItems</tt></td></tr>
</table>

![GD_Ma_Balance_Treasure.LootableGrades.ObjectGrade_MetalCrate_Marigold](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/ma_metalcrate.png)

**Main Loot Definition Class:** `GD_Ma_Balance_Treasure.LootableGrades.ObjectGrade_MetalCrate_Marigold`

**Actual Loot Pool:** `GD_Ma_ItemPools.ListDefs.WeaponChestWhiteLoot_Marigold` *(can change with `set`)*

*(Same as above)*

![GD_Ma_Balance_Treasure.LootableGrades.ObjectGrade_MetalCrate_Glitched](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/ma_metalcrate_glitch.png)

**Main Loot Definition Class:** `GD_Ma_Balance_Treasure.LootableGrades.ObjectGrade_MetalCrate_Glitched`

**Actual Loot Pool:** `GD_Ma_ItemPools.ListDefs.WeaponChestWhiteLoot_Marigold` *(can change with `set`)*

*(Same as above)*

![GD_Ma_Balance_Treasure.ChestGrades.ObjectGrade_DahlWeaponChest_Marigold](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/ma_dahlweapon.png)

**Main Loot Definition Class:** `GD_Ma_Balance_Treasure.ChestGrades.ObjectGrade_DahlWeaponChest_Marigold`

**Actual Loot Pool:** `GD_Ma_ItemPools.ListDefs.WeaponChestWhiteLoot_Marigold` *(can change with `set`)*

*(Same as above)*

![GD_Ma_Balance_Treasure.ChestGrades.ObjectGrade_DahlWeaponChest_Glitched](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/ma_dahlweapon_glitch.png)

**Main Loot Definition Class:** `GD_Ma_Balance_Treasure.ChestGrades.ObjectGrade_DahlWeaponChest_Glitched`

**Actual Loot Pool:** `GD_Ma_ItemPools.ListDefs.WeaponChestWhiteLoot_Marigold` *(can change with `set`)*

*(Same as above)*

# Smaller Custom Containers Which At Least Occasionally Drop Loot

![GD_Balance_Treasure.LootableGrades.ObjectGrade_StorageLocker](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/lockers.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_StorageLocker`

**Actual Loot Pool:** `GD_Itempools.ListDefs.StorageLockerLoot` *(can change with `set`)*

<table>
<tr><td><b>85%</b></td><td>(money)</td></tr>
<tr><td><b>6%</b></td><td><tt>1x GD_Itempools.LootablePools.Pool_Locker_Items_SMGsAndPistols</tt></td></tr>
<tr><td><b>5%</b></td><td><tt>1x GD_Itempools.ShieldPools.Pool_Shields_All</tt></td></tr>
<tr><td><b>2%</b></td><td>(moonstone)</td></tr>
<tr><td><b>0.43%</b></td><td>(moonstone)</td></tr>
<tr><td><b>0.43%</b></td><td><tt>1x GD_Itempools.LootablePools.Pool_Locker_Items_SMGsAndPistols</tt><br>
<tt>1x GD_Itempools.GrenadeModPools.Pool_GrenadeMods_All</tt></td></tr>
</table>

![GD_Balance_Treasure.LootableGrades.ObjectGrade_Dumpster](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/dumpster.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_Dumpster`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

**NOTE:** The *actual* chances for loot drops in here is a bit small, even though technicaly all its loot configurations could spawn a gun.

<table>
<tr><td><b>50%</b></td><td><tt>1x GD_Itempools.LootablePools.Pool_Dumpster_Guns</tt></td></tr>
<tr><td><b>50%</b></td><td><tt>1x GD_Itempools.LootablePools.Pool_Dumpster_Guns</tt></td></tr>
</table>

![GD_Ma_Balance_Treasure.LootableGrades.ObjectGrade_Dumpster_Marigold](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/ma_dumpster.png)

**Main Loot Definition Class:** `GD_Ma_Balance_Treasure.LootableGrades.ObjectGrade_Dumpster_Marigold`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

**NOTE:** The *actual* chances for loot drops in here is a bit small, even though technicaly all its loot configurations could spawn a gun.

<table>
<tr><td><b>50%</b></td><td><tt>1x GD_Itempools.LootablePools.Pool_Dumpster_Guns</tt></td></tr>
<tr><td><b>50%</b></td><td><tt>1x GD_Itempools.LootablePools.Pool_Dumpster_Guns</tt></td></tr>
</table>

![GD_Balance_Treasure.LootableGrades.ObjectGrade_Cardboard_Box](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/cardboardbox.png)

**Main Loot Definition Classes:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_Cardboard_Box`
`GD_Co_EasterEggs.LootableGrades.ObjectGrade_WhatsInTheBox`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

**NOTE:** The health drops in this pool become more likely when the player is injured.

<table>
<tr><td><b>83%</b></td><td>(ammo)</td></tr>
<tr><td><b>8%</b></td><td><tt>1x GD_Itempools.WeaponPools.Pool_Weapons_Pistols</tt></td></tr>
<tr><td><b>6%</b></td><td>(health)</td></tr>
<tr><td><b>2%</b></td><td>(moonstone)</td></tr>
<tr><td><b>0.41%</b></td><td>(moonstone)</td></tr>
</table>

![GD_Balance_Treasure.LootableGrades.ObjectGrade_Safe](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/safe.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_Safe`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

<table>
<tr><td><b>65%</b></td><td>(money)</td></tr>
<tr><td><b>6%</b></td><td><tt>1x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_GrenadeMods</tt></td></tr>
<tr><td><b>6%</b></td><td><tt>1x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Shields</tt><br>
<tt>1x GD_Itempools.MoonItemPools.Pool_MoonItem_All</tt></td></tr>
<tr><td><b>6%</b></td><td><tt>1x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_Weapons_Pistols</tt><br>
<tt>2x GD_Itempools.AmmoAndResourcePools.Pool_Ammo_Repeater</tt></td></tr>
<tr><td><b>6%</b></td><td>(money, moonstone)</td></tr>
<tr><td><b>6%</b></td><td><tt>1x GD_Itempools.Treasure_ChestPools.Pool_WeaponChest_GrenadeMods</tt></td></tr>
<tr><td><b>3%</b></td><td>(money, moonstone)</td></tr>
</table>

![GD_Balance_Treasure.LootableGrades.ObjectGrade_Bandit_Cooler](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/banditcooler.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_Bandit_Cooler`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

<table>
<tr><td><b>32%</b></td><td>(money)</td></tr>
<tr><td><b>26%</b></td><td>(money)</td></tr>
<tr><td><b>26%</b></td><td>(ammo)</td></tr>
<tr><td><b>13%</b></td><td><tt>1x GD_Itempools.WeaponPools.Pool_Weapons_Pistols</tt></td></tr>
<tr><td><b>1%</b></td><td>(ammo)</td></tr>
<tr><td><b>1%</b></td><td>(moonstone)</td></tr>
<tr><td><b>0.26%</b></td><td>(moonstone)</td></tr>
</table>

![GD_Balance_Treasure.LootableGrades.ObjectGrade_LaundryMachine](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/laundry.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_LaundryMachine`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

<table>
<tr><td><b>93%</b></td><td>(ammo)</td></tr>
<tr><td><b>5%</b></td><td>(moonstone)</td></tr>
<tr><td><b>0.93%</b></td><td><tt>1x GD_Itempools.MoonItemPools.Pool_MoonItem_All</tt></td></tr>
<tr><td><b>0.93%</b></td><td>(moonstone)</td></tr>
</table>

# Containers Using "StandardPileLoot"

![GD_Balance_Treasure.LootableGrades.ObjectGrade_TorkPile](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/piles.png)

**Main Loot Definition Classes:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_TorkPile`
`GD_Balance_Treasure.LootableGrades.ObjectGrade_JunkPile`
`GD_Balance_Treasure.LootableGrades.ObjectGrade_KragPile_Lava`
`GD_Balance_Treasure.LootableGrades.ObjectGrade_KragPile_Methane`
`GD_Balance_Treasure.LootableGrades.ObjectGrade_ShuggurathPile`
`GD_Balance_Treasure.LootableGrades.ObjectGrade_StalkerPile`
`GD_Balance_Treasure.LootableGrades.ObjectGrade_StalkerPileCeiling`

**Actual Loot Pool:** `GD_Itempools.ListDefs.StandardPileLoot` *(can change with `set`)*

<table>
<tr><td><b>100%</b></td><td><tt>1x GD_Itempools.Treasure_NestPools.Pool_Nest_Items</tt></td></tr>
</table>

![GD_Balance_Treasure.LootableGrades.ObjectGrade_Propane](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/propane.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_Propane`

**Actual Loot Pool:** `GD_Itempools.ListDefs.StandardPileLoot` *(can change with `set`)*

*(Same as above)*

# Containers Which Only Drop Ammo/Money/etc (No Gear)

![GD_Balance_Treasure.LootableGrades.ObjectGrade_DahlAmmo](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/dahlammo.png)

**Main Loot Definition Classes:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_DahlAmmo`  
`GD_EridianSlaughterData.LootableGrades.ObjectGrade_DahlAmmoPet`  

**Actual Loot Pools:** `GD_Itempools.ListDefs.AmmoCrateLoot` *(can change with `set`)*  
`GD_EridianSlaughterData.ListDefs.AmmoCrateLootPet` *(must use hotfix)*  

No loot, will contain: ammo

![GD_Balance_Treasure.LootableGrades.ObjectGrade_8bitDahlAmmo](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/8bitdahlammo.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_8bitDahlAmmo`

**Actual Loot Pool:** `GD_Itempools.ListDefs.AmmoCrateLoot` *(can change with `set`)*

*(Same as above)*

![GD_Balance_Treasure.LootableGrades.ObjectGrade_MilitaryCrate](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/militarycrate.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_MilitaryCrate`

**Actual Loot Pool:** `GD_Itempools.ListDefs.AmmoCrateLoot` *(can change with `set`)*

*(Same as above)*

![GD_Balance_Treasure.LootableGrades.ObjectGrade_HyperionAmmo](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/hyperionammo.png)

**Main Loot Definition Classes:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_HyperionAmmo`
`GD_Balance_Treasure.LootableGradesUnique.ObjectGrade_HyperionAmmo_AlwaysHealth`

**Actual Loot Pools:** `GD_Itempools.ListDefs.AmmoCrateLoot_Hyp` *(can change with `set`)*
`GD_Itempools.ListDefs.AmmoCrateLoot_Hyp_AlwaysHealth` *(can change with `set`)*

`GD_Balance_Treasure.LootableGrades.ObjectGrade_HyperionAmmo`:

No loot, will contain: ammo, health

`GD_Balance_Treasure.LootableGradesUnique.ObjectGrade_HyperionAmmo_AlwaysHealth`:

No loot, will contain: ammo, health

![GD_Ma_Balance_Treasure.LootableGrades.ObjectGrade_HyperionAmmo_Marigold](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/ma_hyperionammo.png)

**Main Loot Definition Class:** `GD_Ma_Balance_Treasure.LootableGrades.ObjectGrade_HyperionAmmo_Marigold`

**Actual Loot Pool:** `GD_Itempools.ListDefs.AmmoCrateLoot_Hyp` *(can change with `set`)*

*(Same as above)*

![GD_Ma_Balance_Treasure.LootableGradesUnique.ObjectGrade_Ma_HyperionAmmo_Digi_LtdHealth](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/ma_hyperionammo_digi.png)

**Main Loot Definition Class:** `GD_Ma_Balance_Treasure.LootableGradesUnique.ObjectGrade_Ma_HyperionAmmo_Digi_LtdHealth`

**Actual Loot Pool:** `GD_Itempools.ListDefs.AmmoCrateLoot_Hyp_LtdHealth` *(can change with `set`)*

No loot, will contain: ammo, health

![GD_Balance_Treasure.LootableGrades.ObjectGrade_Bandit_Ammo](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/banditammo.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_Bandit_Ammo`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

No loot, will contain: ammo

![GD_Ma_Balance_Treasure.LootableGrades.ObjectGrade_Bandit_Ammo_Marigold](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/ma_banditammo.png)

**Main Loot Definition Class:** `GD_Ma_Balance_Treasure.LootableGrades.ObjectGrade_Bandit_Ammo_Marigold`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

No loot, will contain: ammo

![GD_Balance_Treasure.LootableGrades.ObjectGrade_DahlCooler](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/dahlcooler.png)

**Main Loot Definition Classes:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_DahlCooler`
`GD_Balance_Treasure.LootableGrades.ObjectGrade_DahlCoolerO2`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

**NOTE:** The health drops in this pool become more likely when the player is injured.

No loot, will contain: health, money, moonstone

![GD_Balance_Treasure.LootableGrades.ObjectGrade_StrongBox](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/strongbox.png)

**Main Loot Definition Classes:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_StrongBox`
`GD_Balance_Treasure.LootableGrades.ObjectGrade_StrongBox_Isaiah`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

No loot, will contain: money, moonstone

![GD_Ma_Balance_Treasure.LootableGrades.ObjectGrade_StrongBox_CashOnly_Marigold](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/ma_strongbox_cash.png)

**Main Loot Definition Class:** `GD_Ma_Balance_Treasure.LootableGrades.ObjectGrade_StrongBox_CashOnly_Marigold`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

No loot, will contain: money

![GD_Meteorites.Balance.ObjectGrade_Meteorite_LootPile_Small](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/meteoritesmall.png)

**Main Loot Definition Class:** `GD_Meteorites.Balance.ObjectGrade_Meteorite_LootPile_Small`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

No loot, will contain: money

![GD_Meteorites.Balance.ObjectGrade_Meteorite_LootPile_Large](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/meteoritelarge.png)

**Main Loot Definition Class:** `GD_Meteorites.Balance.ObjectGrade_Meteorite_LootPile_Large`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

No loot, will contain: money, moonstone

![GD_Balance_Treasure.LootableGrades.ObjectGrade_MiniFridge](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/minifridge.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_MiniFridge`

**Actual Loot Pool:** *(hybrid - some data defined directly, others via `GD_Itempools.ListDefs.HealthODDSLootables`)*

**NOTE:** The health drops in this pool become more likely when the player is injured.

No loot, will contain: ammo, health, moonstone

![GD_Balance_Treasure.LootableGrades.ObjectGrade_Cashbox](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/cashbox.png)

**Main Loot Definition Classes:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_Cashbox`
`GD_Balance_Treasure.LootableGrades.ObjectGrade_Cashbox_CashOnly`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

No loot, will contain: money, moonstone

![GD_Balance_Treasure.LootableGrades.ObjectGrade_DahlSmallBox](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/dahlsmallbox.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_DahlSmallBox`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

**NOTE:** The health drops in this pool become more likely when the player is injured.

No loot, will contain: ammo, health, money, moonstone

![GD_Balance_Treasure.LootableGrades.ObjectGrade_HyperionSmallbox](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/hyperionsmallbox.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_HyperionSmallbox`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

**NOTE:** The health drops in this pool become more likely when the player is injured.

No loot, will contain: ammo, health, money, moonstone

![GD_Ma_Balance_Treasure.LootableGrades.ObjectGrade_HyperionSmallbox_Marigold](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/ma_hyperionsmallbox.png)

**Main Loot Definition Class:** `GD_Ma_Balance_Treasure.LootableGrades.ObjectGrade_HyperionSmallbox_Marigold`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

**NOTE:** The health drops in this pool become more likely when the player is injured.

No loot, will contain: ammo, health, money, moonstone

![GD_Balance_Treasure.LootableGrades.ObjectGrade_HyperionMinibox](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/hyperionminibox.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_HyperionMinibox`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

**NOTE:** The health drops in this pool become more likely when the player is injured.

No loot, will contain: health, money, moonstone

![GD_Ma_Balance_Treasure.LootableGrades.ObjectGrade_HyperionMinibox_Marigold](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/ma_hyperionminibox.png)

**Main Loot Definition Class:** `GD_Ma_Balance_Treasure.LootableGrades.ObjectGrade_HyperionMinibox_Marigold`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

**NOTE:** The health drops in this pool become more likely when the player is injured.

No loot, will contain: health, money, moonstone

![GD_Balance_Treasure.LootableGrades.ObjectGrade_Mailbox](https://github.com/BLCM/BLCMods/blob/master/wikiresources/containerstps/mailbox.png)

**Main Loot Definition Class:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_Mailbox`

**Actual Loot Pool:** *(defined directly, must use hotfix on main loot definition class)*

No loot, will contain: ammo, moonstone

# Other Special Containers

Various maps have some special or mission-specific containers.  This isn't necessarily an exhaustive list, but:

**Cluster Overlook:** `GD_Ma_Population_Treasure.TreasureChestsUnique.Balance_HiddenStash_02` - Gives the Heartfull Splodger.

**Crisis Scar:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_Toilet` - The only toilet in the game!  Found in a jail cell near RedBelly's arena.  This isn't actually accessible without a noclip cheat, or map editing, though.

**Hall of Heroism:** `gd_co_hot_head_data.InteractiveObjects.InteractiveObj_HypWeaponChest_Custom`

**Motherlessboard:** `GD_Ma_Population_Treasure.TreasureChestsUnique.Balance_HiddenStash_03` - Gives the M0RQ shield.

**Nexus:** `GD_Ma_Side_SpywareData.Population.Balance_SpywareChest`  
`GD_Ma_Chapter02_Data.ChestGrades.ObjectGrade_HypWeaponChest_FileSearch_Glitched`

**Pity's Fall:** `GD_Balance_Treasure.ChestGradesUnique.Balance_Chest_ZarpedonsStash`

**Research and Development:** `GD_Co_Side_RocketSurgeryData.ChestGrades.ObjectGrade_HypWeaponChest_Ice`  
`GD_Co_Side_PickingUp_Data.ChestGrades.ObjectGrade_HypWeaponChest_Laser`

**Subconscious:** `GD_Ma_Population_Treasure.TreasureChestsUnique.Balance_HiddenStash_01` - Gives the Cutie Killer, at the ene of The Sum of Some Fears

**Triton Flats:** `GD_Balance_Treasure.LootableGrades.ObjectGrade_MilitaryCrate_OzKitsOnly`
*(For Borderlands 2 Skinpool Info: [[Custom Skin and Head Pool Registry]])*

One challenge with modding Borderlands 2/TPS is that we cannot add any new objects to the game -- only edit existing ones.  One problem with this is if you're trying to add custom drops to an enemy which didn't previously have a custom drop pool.

Fortunately, the way Gearbox set up the item pools for Skins/Heads, many of those item pools are superfluous and can be re-used.  This is what Apocalyptech's [[TPS Skinpool Reassignments mod|https://github.com/BLCM/BLCMods/tree/master/Pre%20Sequel%20Mods/Apocalyptech/TPS%20Skinpool%20Reassignments]] does for TPS (and what a section of UCP does for BL2).  It "flattens" out the drop pool structure for skins/heads to free up 624 individual pools, which can then be used by any mod.

It turns out that this process is not entirely without side-effects, despite being theoretically consequence-free.  Borderlands changes some values in the main "rewards" loot pools dynamically, and putting more than one item into one of these freed skin/headpools will cause those "rewards" pools to be altered.  For reward pools used for mission rewards or challenge rewards, this can result in the user receiving the wrong-class skin, and for reward pools used in drops, it can mean that some characters' skins/heads won't drop at all.  So far we've found no way around this, but given that many people don't care too much about skin/head drops, it's considered an acceptable tradeoff.

To know what skin/head rewards you'll be affecting, see the [[Pre-Sequel Skinpool Usage]] page, and for details on the dynamic changes by Borderlands which causes these problems, see [[Issues with Skinpools and Ingame Rewards]].

This page is intended to serve as a registry for which mods are using which loot pool - if two mods try to use the same pool, they'll be in conflict, and only one of the mods would be running correctly.  So, the thought is that any mod using one of these freed pools would make a note of it here.

**Note:** It's possible that under some circumstances, DLC skinpools *(Quince/Doppelganger and crocus/Baroness)* could result in instability when hotfixed in certain ways.  They should be fine to use for most purposes, but if you're involving hotfixes, it may be best to stick with `MainGame` pools.  One particular crash case has been documented [[here|https://github.com/BLCM/BLCMods/tree/master/Pre%20Sequel%20Mods/Apocalyptech/graveyard/TPS%20Skinpool%20Crash]].

# How To Choose What Pool To Use

There are some [[Issues with Skinpools and Ingame Rewards]] which make it a bit less than straightforward which skinpools you might want to use for modding purposes.  Basically, using these pools can screw up the master "Reward" pools they usually belong to, which can interfere with skin/head drops in the main game.

### If You're Only Putting A Single Item In The Pool

Skinpools with a single item in them is the one case where they do *not* screw up the Reward pools, so in this case you can choose basically any of the pools below without fear of screwing up any skin/head drops.  In fact, in this case you might *want* to choose pools which would otherwise cause problems with challenge/mission rewards (marked with a **(C)** or **(M)**, respectively), because that way mods which need to put more than one item in a pool would have more choices which don't affect challenge/mission rewards.  (BL2's UCP 4.1 does this, for all of its single-item pools.)  Please *don't* use pools marked with a *(+)* if you're only putting a single item in the pool, because those are more important for mods which need more than one item.

### If You're Putting More Than One Item In The Pool

In this case, you're going to end up screwing up one of the Rewards pools, no matter what.  In this case, it's best to avoid pools which are related to challenge/mission rewards (marked with a **(C)** or **(M)**, respectively), since those problems are more noticeable to the player.  There are also a handful of pools which are marked with a *(+)*, which are the absolute most safe to use -- their Reward pools are never actually mentioned in-game, so it doesn't matter if they get screwed up.  Feel free to use those, especially if you're working on a sort of "foundation" mod like UCP, but please leave at least a few of those free for UCP to expand into in the future, should it want to.

# The Loot Pools

This is detailed in the "How To Choose What Pool To Use" section above, but in summary:

Pool Name | Used In
--- | ---
`GD_CustomItemPools_MainGame.Enforcer.BanditCommon` | 
`GD_CustomItemPools_MainGame.Enforcer.BanditEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.BanditUncommon` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.Black` **(M)** | 
`GD_CustomItemPools_MainGame.Enforcer.BlueBold` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.BlueBoldAccent` **(M)** | 
`GD_CustomItemPools_MainGame.Enforcer.BlueNinja` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.BluePale` **(M)** | 
`GD_CustomItemPools_MainGame.Enforcer.BluePattern` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.Borderlands1Skin` *(+)* | 
`GD_CustomItemPools_MainGame.Enforcer.CyanBold` | 
`GD_CustomItemPools_MainGame.Enforcer.CyanBoldAccent` | 
`GD_CustomItemPools_MainGame.Enforcer.CyanNinja` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.CyanPale` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.CyanPattern` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.DahlCommon` | 
`GD_CustomItemPools_MainGame.Enforcer.DahlEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.DahlUncommon` | 
`GD_CustomItemPools_MainGame.Enforcer.DigitalEdSkins` *(+)* | 
`GD_CustomItemPools_MainGame.Enforcer.Gearbox` *(+)* | 
`GD_CustomItemPools_MainGame.Enforcer.Gray` *(+)* | 
`GD_CustomItemPools_MainGame.Enforcer.GreenBold` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.GreenBoldAccent` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.GreenNinja` | 
`GD_CustomItemPools_MainGame.Enforcer.GreenPale` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.GreenPattern` **(M)** | 
`GD_CustomItemPools_MainGame.Enforcer.Head003` **(M)** | 
`GD_CustomItemPools_MainGame.Enforcer.Head004` **(M)** | 
`GD_CustomItemPools_MainGame.Enforcer.Head005` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.Head006` | 
`GD_CustomItemPools_MainGame.Enforcer.Head007` | 
`GD_CustomItemPools_MainGame.Enforcer.Head008` | 
`GD_CustomItemPools_MainGame.Enforcer.Head009` | 
`GD_CustomItemPools_MainGame.Enforcer.Head011` | 
`GD_CustomItemPools_MainGame.Enforcer.Head012` | 
`GD_CustomItemPools_MainGame.Enforcer.HyperionCommon` | 
`GD_CustomItemPools_MainGame.Enforcer.HyperionEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.HyperionUncommon` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.JakobsCommon` | 
`GD_CustomItemPools_MainGame.Enforcer.JakobsEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.JakobsUncommon` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.MaliwanCommon` | 
`GD_CustomItemPools_MainGame.Enforcer.MaliwanEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.MaliwanUncommon` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.OrangeBold` | 
`GD_CustomItemPools_MainGame.Enforcer.OrangeBoldAccent` | 
`GD_CustomItemPools_MainGame.Enforcer.OrangeNinja` | 
`GD_CustomItemPools_MainGame.Enforcer.OrangePale` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.OrangePattern` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.PinkBold` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.PinkNinja` | 
`GD_CustomItemPools_MainGame.Enforcer.PinkPale` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.PinkPandoracorn` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.PurpleBold` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.PurpleDark` **(M)** | 
`GD_CustomItemPools_MainGame.Enforcer.PurpleNinja` | 
`GD_CustomItemPools_MainGame.Enforcer.PurplePale` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.RedBold` | 
`GD_CustomItemPools_MainGame.Enforcer.RedBoldAccent` | 
`GD_CustomItemPools_MainGame.Enforcer.RedNinja` | 
`GD_CustomItemPools_MainGame.Enforcer.RedPale` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.RedPattern` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.SnickitSkin` **(M)** | 
`GD_CustomItemPools_MainGame.Enforcer.TedioreCommon` | 
`GD_CustomItemPools_MainGame.Enforcer.TedioreEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.TedioreUncommon` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.TorgueCommon` | 
`GD_CustomItemPools_MainGame.Enforcer.TorgueEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.TorgueUncommon` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.VladofCommon` | 
`GD_CustomItemPools_MainGame.Enforcer.VladofEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.VladofUncommon` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.White` | 
`GD_CustomItemPools_MainGame.Enforcer.YellowBold` | 
`GD_CustomItemPools_MainGame.Enforcer.YellowBoldAccent` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.YellowNinja` | 
`GD_CustomItemPools_MainGame.Enforcer.YellowPale` **(C)** | 
`GD_CustomItemPools_MainGame.Enforcer.YellowPattern` **(M)** | 
`GD_CustomItemPools_MainGame.Gladiator.BanditCommon` | 
`GD_CustomItemPools_MainGame.Gladiator.BanditEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.BanditUncommon` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.Black` **(M)** | 
`GD_CustomItemPools_MainGame.Gladiator.BlueBold` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.BlueBoldAccent` **(M)** | 
`GD_CustomItemPools_MainGame.Gladiator.BlueNinja` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.BluePale` **(M)** | 
`GD_CustomItemPools_MainGame.Gladiator.BluePattern` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.Borderlands1Skin` *(+)* | 
`GD_CustomItemPools_MainGame.Gladiator.CyanBold` | 
`GD_CustomItemPools_MainGame.Gladiator.CyanBoldAccent` | 
`GD_CustomItemPools_MainGame.Gladiator.CyanNinja` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.CyanPale` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.CyanPattern` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.DahlCommon` | 
`GD_CustomItemPools_MainGame.Gladiator.DahlEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.DahlUncommon` | 
`GD_CustomItemPools_MainGame.Gladiator.DigitalEdSkins` *(+)* | 
`GD_CustomItemPools_MainGame.Gladiator.Gearbox` *(+)* | 
`GD_CustomItemPools_MainGame.Gladiator.Gray` *(+)* | 
`GD_CustomItemPools_MainGame.Gladiator.GreenBold` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.GreenBoldAccent` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.GreenNinja` | 
`GD_CustomItemPools_MainGame.Gladiator.GreenPale` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.GreenPattern` **(M)** | 
`GD_CustomItemPools_MainGame.Gladiator.Head003` **(M)** | 
`GD_CustomItemPools_MainGame.Gladiator.Head004` **(M)** | 
`GD_CustomItemPools_MainGame.Gladiator.Head005` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.Head006` | 
`GD_CustomItemPools_MainGame.Gladiator.Head007` | 
`GD_CustomItemPools_MainGame.Gladiator.Head008` | 
`GD_CustomItemPools_MainGame.Gladiator.Head009` | 
`GD_CustomItemPools_MainGame.Gladiator.Head011` | 
`GD_CustomItemPools_MainGame.Gladiator.Head012` | 
`GD_CustomItemPools_MainGame.Gladiator.HyperionCommon` | 
`GD_CustomItemPools_MainGame.Gladiator.HyperionEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.HyperionUncommon` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.JakobsCommon` | 
`GD_CustomItemPools_MainGame.Gladiator.JakobsEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.JakobsUncommon` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.MaliwanCommon` | 
`GD_CustomItemPools_MainGame.Gladiator.MaliwanEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.MaliwanUncommon` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.OrangeBold` | 
`GD_CustomItemPools_MainGame.Gladiator.OrangeBoldAccent` | 
`GD_CustomItemPools_MainGame.Gladiator.OrangeNinja` | 
`GD_CustomItemPools_MainGame.Gladiator.OrangePale` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.OrangePattern` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.PinkBold` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.PinkNinja` | 
`GD_CustomItemPools_MainGame.Gladiator.PinkPale` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.PinkPandoracorn` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.PurpleBold` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.PurpleDark` **(M)** | 
`GD_CustomItemPools_MainGame.Gladiator.PurpleNinja` | 
`GD_CustomItemPools_MainGame.Gladiator.PurplePale` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.RedBold` | 
`GD_CustomItemPools_MainGame.Gladiator.RedBoldAccent` | 
`GD_CustomItemPools_MainGame.Gladiator.RedNinja` | 
`GD_CustomItemPools_MainGame.Gladiator.RedPale` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.RedPattern` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.SnickitSkin` **(M)** | 
`GD_CustomItemPools_MainGame.Gladiator.TedioreCommon` | 
`GD_CustomItemPools_MainGame.Gladiator.TedioreEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.TedioreUncommon` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.TorgueCommon` | 
`GD_CustomItemPools_MainGame.Gladiator.TorgueEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.TorgueUncommon` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.VladofCommon` | 
`GD_CustomItemPools_MainGame.Gladiator.VladofEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.VladofUncommon` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.White` | 
`GD_CustomItemPools_MainGame.Gladiator.YellowBold` | 
`GD_CustomItemPools_MainGame.Gladiator.YellowBoldAccent` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.YellowNinja` | 
`GD_CustomItemPools_MainGame.Gladiator.YellowPale` **(C)** | 
`GD_CustomItemPools_MainGame.Gladiator.YellowPattern` **(M)** | 
`GD_CustomItemPools_MainGame.Lawbringer.BanditCommon` | 
`GD_CustomItemPools_MainGame.Lawbringer.BanditEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.BanditUncommon` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.Black` **(M)** | 
`GD_CustomItemPools_MainGame.Lawbringer.BlueBold` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.BlueBoldAccent` **(M)** | 
`GD_CustomItemPools_MainGame.Lawbringer.BlueNinja` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.BluePale` **(M)** | 
`GD_CustomItemPools_MainGame.Lawbringer.BluePattern` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.Borderlands1Skin` *(+)* | 
`GD_CustomItemPools_MainGame.Lawbringer.CyanBold` | 
`GD_CustomItemPools_MainGame.Lawbringer.CyanBoldAccent` | 
`GD_CustomItemPools_MainGame.Lawbringer.CyanNinja` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.CyanPale` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.CyanPattern` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.DahlCommon` | 
`GD_CustomItemPools_MainGame.Lawbringer.DahlEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.DahlUncommon` | 
`GD_CustomItemPools_MainGame.Lawbringer.DigitalEdSkins` *(+)* | 
`GD_CustomItemPools_MainGame.Lawbringer.Gearbox` *(+)* | 
`GD_CustomItemPools_MainGame.Lawbringer.Gray` *(+)* | 
`GD_CustomItemPools_MainGame.Lawbringer.GreenBold` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.GreenBoldAccent` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.GreenNinja` | 
`GD_CustomItemPools_MainGame.Lawbringer.GreenPale` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.GreenPattern` **(M)** | 
`GD_CustomItemPools_MainGame.Lawbringer.Head003` **(M)** | 
`GD_CustomItemPools_MainGame.Lawbringer.Head004` **(M)** | 
`GD_CustomItemPools_MainGame.Lawbringer.Head005` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.Head006` | 
`GD_CustomItemPools_MainGame.Lawbringer.Head007` | 
`GD_CustomItemPools_MainGame.Lawbringer.Head008` | 
`GD_CustomItemPools_MainGame.Lawbringer.Head009` | 
`GD_CustomItemPools_MainGame.Lawbringer.Head011` | 
`GD_CustomItemPools_MainGame.Lawbringer.Head012` | 
`GD_CustomItemPools_MainGame.Lawbringer.HyperionCommon` | 
`GD_CustomItemPools_MainGame.Lawbringer.HyperionEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.HyperionUncommon` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.JakobsCommon` | 
`GD_CustomItemPools_MainGame.Lawbringer.JakobsEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.JakobsUncommon` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.MaliwanCommon` | 
`GD_CustomItemPools_MainGame.Lawbringer.MaliwanEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.MaliwanUncommon` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.OrangeBold` | 
`GD_CustomItemPools_MainGame.Lawbringer.OrangeBoldAccent` | 
`GD_CustomItemPools_MainGame.Lawbringer.OrangeNinja` | 
`GD_CustomItemPools_MainGame.Lawbringer.OrangePale` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.OrangePattern` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.PinkBold` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.PinkNinja` | 
`GD_CustomItemPools_MainGame.Lawbringer.PinkPale` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.PinkPandoracorn` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.PurpleBold` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.PurpleDark` **(M)** | 
`GD_CustomItemPools_MainGame.Lawbringer.PurpleNinja` | 
`GD_CustomItemPools_MainGame.Lawbringer.PurplePale` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.RedBold` | 
`GD_CustomItemPools_MainGame.Lawbringer.RedBoldAccent` | 
`GD_CustomItemPools_MainGame.Lawbringer.RedNinja` | 
`GD_CustomItemPools_MainGame.Lawbringer.RedPale` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.RedPattern` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.SnickitSkin` **(M)** | 
`GD_CustomItemPools_MainGame.Lawbringer.TedioreCommon` | 
`GD_CustomItemPools_MainGame.Lawbringer.TedioreEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.TedioreUncommon` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.TorgueCommon` | 
`GD_CustomItemPools_MainGame.Lawbringer.TorgueEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.TorgueUncommon` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.VladofCommon` | 
`GD_CustomItemPools_MainGame.Lawbringer.VladofEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.VladofUncommon` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.White` | 
`GD_CustomItemPools_MainGame.Lawbringer.YellowBold` | 
`GD_CustomItemPools_MainGame.Lawbringer.YellowBoldAccent` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.YellowNinja` | 
`GD_CustomItemPools_MainGame.Lawbringer.YellowPale` **(C)** | 
`GD_CustomItemPools_MainGame.Lawbringer.YellowPattern` **(M)** | 
`GD_CustomItemPools_MainGame.Prototype.BanditCommon` | 
`GD_CustomItemPools_MainGame.Prototype.BanditEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.BanditUncommon` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.Black` **(M)** | 
`GD_CustomItemPools_MainGame.Prototype.BlueBold` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.BlueBoldAccent` **(M)** | 
`GD_CustomItemPools_MainGame.Prototype.BlueNinja` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.BluePale` **(M)** | 
`GD_CustomItemPools_MainGame.Prototype.BluePattern` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.Borderlands1Skin` *(+)* | 
`GD_CustomItemPools_MainGame.Prototype.CyanBold` | 
`GD_CustomItemPools_MainGame.Prototype.CyanBoldAccent` | 
`GD_CustomItemPools_MainGame.Prototype.CyanNinja` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.CyanPale` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.CyanPattern` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.DahlCommon` | 
`GD_CustomItemPools_MainGame.Prototype.DahlEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.DahlUncommon` | 
`GD_CustomItemPools_MainGame.Prototype.DigitalEdSkins` *(+)* | 
`GD_CustomItemPools_MainGame.Prototype.Gearbox` *(+)* | 
`GD_CustomItemPools_MainGame.Prototype.Gray` *(+)* | 
`GD_CustomItemPools_MainGame.Prototype.GreenBold` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.GreenBoldAccent` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.GreenNinja` | 
`GD_CustomItemPools_MainGame.Prototype.GreenPale` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.GreenPattern` **(M)** | 
`GD_CustomItemPools_MainGame.Prototype.Head003` **(M)** | 
`GD_CustomItemPools_MainGame.Prototype.Head004` **(M)** | 
`GD_CustomItemPools_MainGame.Prototype.Head005` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.Head006` | 
`GD_CustomItemPools_MainGame.Prototype.Head007` | 
`GD_CustomItemPools_MainGame.Prototype.Head008` | 
`GD_CustomItemPools_MainGame.Prototype.Head009` | 
`GD_CustomItemPools_MainGame.Prototype.Head011` | 
`GD_CustomItemPools_MainGame.Prototype.Head012` | 
`GD_CustomItemPools_MainGame.Prototype.HyperionCommon` | 
`GD_CustomItemPools_MainGame.Prototype.HyperionEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.HyperionUncommon` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.JakobsCommon` | 
`GD_CustomItemPools_MainGame.Prototype.JakobsEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.JakobsUncommon` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.MaliwanCommon` | 
`GD_CustomItemPools_MainGame.Prototype.MaliwanEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.MaliwanUncommon` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.OrangeBold` | 
`GD_CustomItemPools_MainGame.Prototype.OrangeBoldAccent` | 
`GD_CustomItemPools_MainGame.Prototype.OrangeNinja` | 
`GD_CustomItemPools_MainGame.Prototype.OrangePale` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.OrangePattern` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.PinkBold` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.PinkNinja` | 
`GD_CustomItemPools_MainGame.Prototype.PinkPale` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.PinkPandoracorn` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.PurpleBold` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.PurpleDark` **(M)** | 
`GD_CustomItemPools_MainGame.Prototype.PurpleNinja` | 
`GD_CustomItemPools_MainGame.Prototype.PurplePale` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.RedBold` | 
`GD_CustomItemPools_MainGame.Prototype.RedBoldAccent` | 
`GD_CustomItemPools_MainGame.Prototype.RedNinja` | 
`GD_CustomItemPools_MainGame.Prototype.RedPale` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.RedPattern` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.SnickitSkin` **(M)** | 
`GD_CustomItemPools_MainGame.Prototype.TedioreCommon` | 
`GD_CustomItemPools_MainGame.Prototype.TedioreEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.TedioreUncommon` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.TorgueCommon` | 
`GD_CustomItemPools_MainGame.Prototype.TorgueEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.TorgueUncommon` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.VladofCommon` | 
`GD_CustomItemPools_MainGame.Prototype.VladofEpic` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.VladofUncommon` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.White` | 
`GD_CustomItemPools_MainGame.Prototype.YellowBold` | 
`GD_CustomItemPools_MainGame.Prototype.YellowBoldAccent` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.YellowNinja` | 
`GD_CustomItemPools_MainGame.Prototype.YellowPale` **(C)** | 
`GD_CustomItemPools_MainGame.Prototype.YellowPattern` **(M)** | 
`GD_CustomItemPools_Marigold.Baroness.CypressHead01` *(+)* | 
`GD_CustomItemPools_Marigold.Baroness.CypressSkin01` *(+)* | 
`GD_CustomItemPools_Marigold.Baroness.MarigoldHead01` | 
`GD_CustomItemPools_Marigold.Baroness.MarigoldHead02` **(M)** | 
`GD_CustomItemPools_Marigold.Baroness.MarigoldHead07` *(+)* | 
`GD_CustomItemPools_Marigold.Baroness.MarigoldHead08` *(+)* | 
`GD_CustomItemPools_Marigold.Baroness.MarigoldHeadBoss` *(+)* | 
`GD_CustomItemPools_Marigold.Baroness.MarigoldSkin03` | 
`GD_CustomItemPools_Marigold.Baroness.MarigoldSkin04` **(C)** | 
`GD_CustomItemPools_Marigold.Baroness.MarigoldSkin05` **(C)** | 
`GD_CustomItemPools_Marigold.Baroness.MarigoldSkin06` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Baroness.MarigoldSkin07` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Baroness.MarigoldSkin08` **(M)** | 
`GD_CustomItemPools_Marigold.Baroness.MarigoldSkin09` | 
`GD_CustomItemPools_Marigold.Baroness.MarigoldSkin11` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Baroness.MarigoldSkin12` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Baroness.MarigoldSkin13` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Baroness.MarigoldSkin14` *(+)* | 
`GD_CustomItemPools_Marigold.Baroness.MarigoldSkin15` *(+)* | 
`GD_CustomItemPools_Marigold.Baroness.MarigoldSkin16` *(+)* | 
`GD_CustomItemPools_Marigold.Doppel.CypressHead01` *(+)* | 
`GD_CustomItemPools_Marigold.Doppel.CypressSkin01` *(+)* | 
`GD_CustomItemPools_Marigold.Doppel.MarigoldHead01` | 
`GD_CustomItemPools_Marigold.Doppel.MarigoldHead02` **(M)** | 
`GD_CustomItemPools_Marigold.Doppel.MarigoldHead07` *(+)* | 
`GD_CustomItemPools_Marigold.Doppel.MarigoldHead08` *(+)* | 
`GD_CustomItemPools_Marigold.Doppel.MarigoldHeadBoss` *(+)* | 
`GD_CustomItemPools_Marigold.Doppel.MarigoldSkin03` | 
`GD_CustomItemPools_Marigold.Doppel.MarigoldSkin04` **(C)** | 
`GD_CustomItemPools_Marigold.Doppel.MarigoldSkin05` **(C)** | 
`GD_CustomItemPools_Marigold.Doppel.MarigoldSkin06` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Doppel.MarigoldSkin07` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Doppel.MarigoldSkin08` **(M)** | 
`GD_CustomItemPools_Marigold.Doppel.MarigoldSkin09` | 
`GD_CustomItemPools_Marigold.Doppel.MarigoldSkin11` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Doppel.MarigoldSkin12` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Doppel.MarigoldSkin13` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Doppel.MarigoldSkin14` *(+)* | 
`GD_CustomItemPools_Marigold.Doppel.MarigoldSkin15` *(+)* | 
`GD_CustomItemPools_Marigold.Doppel.MarigoldSkin16` *(+)* | 
`GD_CustomItemPools_Marigold.Enforcer.CypressHead01` *(+)* | 
`GD_CustomItemPools_Marigold.Enforcer.CypressSkin01` *(+)* | 
`GD_CustomItemPools_Marigold.Enforcer.MarigoldHead01` | 
`GD_CustomItemPools_Marigold.Enforcer.MarigoldHead02` **(M)** | 
`GD_CustomItemPools_Marigold.Enforcer.MarigoldHead07` *(+)* | 
`GD_CustomItemPools_Marigold.Enforcer.MarigoldHead08` *(+)* | 
`GD_CustomItemPools_Marigold.Enforcer.MarigoldHeadBoss` *(+)* | 
`GD_CustomItemPools_Marigold.Enforcer.MarigoldSkin03` | 
`GD_CustomItemPools_Marigold.Enforcer.MarigoldSkin04` **(C)** | 
`GD_CustomItemPools_Marigold.Enforcer.MarigoldSkin05` **(C)** | 
`GD_CustomItemPools_Marigold.Enforcer.MarigoldSkin06` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Enforcer.MarigoldSkin07` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Enforcer.MarigoldSkin08` **(M)** | 
`GD_CustomItemPools_Marigold.Enforcer.MarigoldSkin09` | 
`GD_CustomItemPools_Marigold.Enforcer.MarigoldSkin11` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Enforcer.MarigoldSkin12` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Enforcer.MarigoldSkin13` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Enforcer.MarigoldSkin14` *(+)* | 
`GD_CustomItemPools_Marigold.Enforcer.MarigoldSkin15` *(+)* | 
`GD_CustomItemPools_Marigold.Enforcer.MarigoldSkin16` *(+)* | 
`GD_CustomItemPools_Marigold.Gladiator.CypressHead01` *(+)* | 
`GD_CustomItemPools_Marigold.Gladiator.CypressSkin01` *(+)* | 
`GD_CustomItemPools_Marigold.Gladiator.MarigoldHead01` | 
`GD_CustomItemPools_Marigold.Gladiator.MarigoldHead02` **(M)** | 
`GD_CustomItemPools_Marigold.Gladiator.MarigoldHead07` *(+)* | 
`GD_CustomItemPools_Marigold.Gladiator.MarigoldHead08` *(+)* | 
`GD_CustomItemPools_Marigold.Gladiator.MarigoldHeadBoss` *(+)* | 
`GD_CustomItemPools_Marigold.Gladiator.MarigoldSkin03` | 
`GD_CustomItemPools_Marigold.Gladiator.MarigoldSkin04` **(C)** | 
`GD_CustomItemPools_Marigold.Gladiator.MarigoldSkin05` **(C)** | 
`GD_CustomItemPools_Marigold.Gladiator.MarigoldSkin06` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Gladiator.MarigoldSkin07` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Gladiator.MarigoldSkin08` **(M)** | 
`GD_CustomItemPools_Marigold.Gladiator.MarigoldSkin09` | 
`GD_CustomItemPools_Marigold.Gladiator.MarigoldSkin11` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Gladiator.MarigoldSkin12` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Gladiator.MarigoldSkin13` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Gladiator.MarigoldSkin14` *(+)* | 
`GD_CustomItemPools_Marigold.Gladiator.MarigoldSkin15` *(+)* | 
`GD_CustomItemPools_Marigold.Gladiator.MarigoldSkin16` *(+)* | 
`GD_CustomItemPools_Marigold.Lawbringer.CypressHead01` *(+)* | 
`GD_CustomItemPools_Marigold.Lawbringer.CypressSkin01` *(+)* | 
`GD_CustomItemPools_Marigold.Lawbringer.MarigoldHead01` | 
`GD_CustomItemPools_Marigold.Lawbringer.MarigoldHead02` **(M)** | 
`GD_CustomItemPools_Marigold.Lawbringer.MarigoldHead07` *(+)* | 
`GD_CustomItemPools_Marigold.Lawbringer.MarigoldHead08` *(+)* | 
`GD_CustomItemPools_Marigold.Lawbringer.MarigoldHeadBoss` *(+)* | 
`GD_CustomItemPools_Marigold.Lawbringer.MarigoldSkin03` | 
`GD_CustomItemPools_Marigold.Lawbringer.MarigoldSkin04` **(C)** | 
`GD_CustomItemPools_Marigold.Lawbringer.MarigoldSkin05` **(C)** | 
`GD_CustomItemPools_Marigold.Lawbringer.MarigoldSkin06` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Lawbringer.MarigoldSkin07` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Lawbringer.MarigoldSkin08` **(M)** | 
`GD_CustomItemPools_Marigold.Lawbringer.MarigoldSkin09` | 
`GD_CustomItemPools_Marigold.Lawbringer.MarigoldSkin11` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Lawbringer.MarigoldSkin12` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Lawbringer.MarigoldSkin13` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Lawbringer.MarigoldSkin14` *(+)* | 
`GD_CustomItemPools_Marigold.Lawbringer.MarigoldSkin15` *(+)* | 
`GD_CustomItemPools_Marigold.Lawbringer.MarigoldSkin16` *(+)* | 
`GD_CustomItemPools_Marigold.Prototype.CypressHead01` *(+)* | 
`GD_CustomItemPools_Marigold.Prototype.CypressSkin01` *(+)* | 
`GD_CustomItemPools_Marigold.Prototype.MarigoldHead01` | 
`GD_CustomItemPools_Marigold.Prototype.MarigoldHead02` **(M)** | 
`GD_CustomItemPools_Marigold.Prototype.MarigoldHead07` *(+)* | 
`GD_CustomItemPools_Marigold.Prototype.MarigoldHead08` *(+)* | 
`GD_CustomItemPools_Marigold.Prototype.MarigoldHeadBoss` *(+)* | 
`GD_CustomItemPools_Marigold.Prototype.MarigoldSkin03` | 
`GD_CustomItemPools_Marigold.Prototype.MarigoldSkin04` **(C)** | 
`GD_CustomItemPools_Marigold.Prototype.MarigoldSkin05` **(C)** | 
`GD_CustomItemPools_Marigold.Prototype.MarigoldSkin06` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Prototype.MarigoldSkin07` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Prototype.MarigoldSkin08` **(M)** | 
`GD_CustomItemPools_Marigold.Prototype.MarigoldSkin09` | 
`GD_CustomItemPools_Marigold.Prototype.MarigoldSkin11` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Prototype.MarigoldSkin12` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Prototype.MarigoldSkin13` *(+)* | Apocalyptech's Cold Dead Hands
`GD_CustomItemPools_Marigold.Prototype.MarigoldSkin14` *(+)* | 
`GD_CustomItemPools_Marigold.Prototype.MarigoldSkin15` *(+)* | 
`GD_CustomItemPools_Marigold.Prototype.MarigoldSkin16` *(+)* | 
`GD_CustomItemPools_Quince.Doppel.BanditCommon` | 
`GD_CustomItemPools_Quince.Doppel.BanditEpic` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.BanditUncommon` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.Black` **(M)** | 
`GD_CustomItemPools_Quince.Doppel.BlueBold` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.BlueBoldAccent` **(M)** | 
`GD_CustomItemPools_Quince.Doppel.BlueNinja` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.BluePale` **(M)** | 
`GD_CustomItemPools_Quince.Doppel.BluePattern` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.Borderlands1Skin` *(+)* | 
`GD_CustomItemPools_Quince.Doppel.CyanBold` | 
`GD_CustomItemPools_Quince.Doppel.CyanBoldAccent` | 
`GD_CustomItemPools_Quince.Doppel.CyanNinja` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.CyanPale` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.CyanPattern` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.DahlCommon` | 
`GD_CustomItemPools_Quince.Doppel.DahlEpic` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.DahlUncommon` | 
`GD_CustomItemPools_Quince.Doppel.DigitalEdSkins` *(+)* | 
`GD_CustomItemPools_Quince.Doppel.Gearbox` *(+)* | 
`GD_CustomItemPools_Quince.Doppel.Gray` *(+)* | 
`GD_CustomItemPools_Quince.Doppel.GreenBold` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.GreenBoldAccent` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.GreenNinja` | 
`GD_CustomItemPools_Quince.Doppel.GreenPale` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.GreenPattern` **(M)** | 
`GD_CustomItemPools_Quince.Doppel.Head003` **(M)** | 
`GD_CustomItemPools_Quince.Doppel.Head004` **(M)** | 
`GD_CustomItemPools_Quince.Doppel.Head005` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.Head006` | 
`GD_CustomItemPools_Quince.Doppel.Head007` | 
`GD_CustomItemPools_Quince.Doppel.Head008` | 
`GD_CustomItemPools_Quince.Doppel.Head009` | 
`GD_CustomItemPools_Quince.Doppel.Head011` | 
`GD_CustomItemPools_Quince.Doppel.Head012` | 
`GD_CustomItemPools_Quince.Doppel.HyperionCommon` | 
`GD_CustomItemPools_Quince.Doppel.HyperionEpic` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.HyperionUncommon` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.JakobsCommon` | 
`GD_CustomItemPools_Quince.Doppel.JakobsEpic` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.JakobsUncommon` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.MaliwanCommon` | 
`GD_CustomItemPools_Quince.Doppel.MaliwanEpic` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.MaliwanUncommon` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.OrangeBold` | 
`GD_CustomItemPools_Quince.Doppel.OrangeBoldAccent` | 
`GD_CustomItemPools_Quince.Doppel.OrangeNinja` | 
`GD_CustomItemPools_Quince.Doppel.OrangePale` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.OrangePattern` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.PinkBold` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.PinkNinja` | 
`GD_CustomItemPools_Quince.Doppel.PinkPale` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.PinkPandoracorn` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.PurpleBold` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.PurpleDark` **(M)** | 
`GD_CustomItemPools_Quince.Doppel.PurpleNinja` | 
`GD_CustomItemPools_Quince.Doppel.PurplePale` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.RedBold` | 
`GD_CustomItemPools_Quince.Doppel.RedBoldAccent` | 
`GD_CustomItemPools_Quince.Doppel.RedNinja` | 
`GD_CustomItemPools_Quince.Doppel.RedPale` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.RedPattern` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.SnickitSkin` **(M)** | 
`GD_CustomItemPools_Quince.Doppel.TedioreCommon` | 
`GD_CustomItemPools_Quince.Doppel.TedioreEpic` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.TedioreUncommon` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.TorgueCommon` | 
`GD_CustomItemPools_Quince.Doppel.TorgueEpic` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.TorgueUncommon` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.VladofCommon` | 
`GD_CustomItemPools_Quince.Doppel.VladofEpic` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.VladofUncommon` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.White` | 
`GD_CustomItemPools_Quince.Doppel.YellowBold` | 
`GD_CustomItemPools_Quince.Doppel.YellowBoldAccent` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.YellowNinja` | 
`GD_CustomItemPools_Quince.Doppel.YellowPale` **(C)** | 
`GD_CustomItemPools_Quince.Doppel.YellowPattern` **(M)** | 
`GD_CustomItemPools_crocus.Baroness.BanditCommon` | 
`GD_CustomItemPools_crocus.Baroness.BanditEpic` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.BanditUncommon` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.Black` **(M)** | 
`GD_CustomItemPools_crocus.Baroness.BloodyHarvest` *(+)* | 
`GD_CustomItemPools_crocus.Baroness.BlueBold` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.BlueBoldAccent` **(M)** | 
`GD_CustomItemPools_crocus.Baroness.BlueNinja` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.BluePale` **(M)** | 
`GD_CustomItemPools_crocus.Baroness.BluePattern` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.Borderlands1Skin` *(+)* | 
`GD_CustomItemPools_crocus.Baroness.CyanBold` | 
`GD_CustomItemPools_crocus.Baroness.CyanBoldAccent` | 
`GD_CustomItemPools_crocus.Baroness.CyanNinja` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.CyanPale` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.CyanPattern` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.DahlCommon` | 
`GD_CustomItemPools_crocus.Baroness.DahlEpic` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.DahlUncommon` | 
`GD_CustomItemPools_crocus.Baroness.DigitalEdSkins` *(+)* | 
`GD_CustomItemPools_crocus.Baroness.Gearbox` *(+)* | 
`GD_CustomItemPools_crocus.Baroness.Gray` *(+)* | 
`GD_CustomItemPools_crocus.Baroness.GreenBold` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.GreenBoldAccent` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.GreenNinja` | 
`GD_CustomItemPools_crocus.Baroness.GreenPale` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.GreenPattern` **(M)** | 
`GD_CustomItemPools_crocus.Baroness.Head003` **(M)** | 
`GD_CustomItemPools_crocus.Baroness.Head004` **(M)** | 
`GD_CustomItemPools_crocus.Baroness.Head005` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.Head006` | 
`GD_CustomItemPools_crocus.Baroness.Head007` | 
`GD_CustomItemPools_crocus.Baroness.Head008` | 
`GD_CustomItemPools_crocus.Baroness.Head009` | 
`GD_CustomItemPools_crocus.Baroness.Head011` | 
`GD_CustomItemPools_crocus.Baroness.Head012` | 
`GD_CustomItemPools_crocus.Baroness.HyperionCommon` | 
`GD_CustomItemPools_crocus.Baroness.HyperionEpic` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.HyperionUncommon` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.JakobsCommon` | 
`GD_CustomItemPools_crocus.Baroness.JakobsEpic` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.JakobsUncommon` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.MaliwanCommon` | 
`GD_CustomItemPools_crocus.Baroness.MaliwanEpic` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.MaliwanUncommon` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.ManufacturerUnity` *(+)* | 
`GD_CustomItemPools_crocus.Baroness.MercenaryDay` *(+)* | 
`GD_CustomItemPools_crocus.Baroness.OrangeBold` | 
`GD_CustomItemPools_crocus.Baroness.OrangeBoldAccent` | 
`GD_CustomItemPools_crocus.Baroness.OrangeNinja` | 
`GD_CustomItemPools_crocus.Baroness.OrangePale` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.OrangePattern` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.Pandoracorn` *(+)* | 
`GD_CustomItemPools_crocus.Baroness.PetuniaHeads` **(M)** | 
`GD_CustomItemPools_crocus.Baroness.PetuniaSkins` **(M)** | 
`GD_CustomItemPools_crocus.Baroness.PinkBold` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.PinkNinja` | 
`GD_CustomItemPools_crocus.Baroness.PinkPale` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.PinkPandoracorn` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.PurpleBold` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.PurpleDark` **(M)** | 
`GD_CustomItemPools_crocus.Baroness.PurpleNinja` | 
`GD_CustomItemPools_crocus.Baroness.PurplePale` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.RedBold` | 
`GD_CustomItemPools_crocus.Baroness.RedBoldAccent` | 
`GD_CustomItemPools_crocus.Baroness.RedNinja` | 
`GD_CustomItemPools_crocus.Baroness.RedPale` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.RedPattern` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.SnickitSkin` **(M)** | 
`GD_CustomItemPools_crocus.Baroness.TedioreCommon` | 
`GD_CustomItemPools_crocus.Baroness.TedioreEpic` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.TedioreUncommon` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.TorgueCommon` | 
`GD_CustomItemPools_crocus.Baroness.TorgueEpic` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.TorgueUncommon` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.VladofCommon` | 
`GD_CustomItemPools_crocus.Baroness.VladofEpic` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.VladofUncommon` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.White` | 
`GD_CustomItemPools_crocus.Baroness.YellowBold` | 
`GD_CustomItemPools_crocus.Baroness.YellowBoldAccent` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.YellowNinja` | 
`GD_CustomItemPools_crocus.Baroness.YellowPale` **(C)** | 
`GD_CustomItemPools_crocus.Baroness.YellowPattern` **(M)** | 
`GD_CustomItemPools_crocus.Doppel.BloodyHarvest` *(+)* | 
`GD_CustomItemPools_crocus.Doppel.ManufacturerUnity` *(+)* | 
`GD_CustomItemPools_crocus.Doppel.MercenaryDay` *(+)* | 
`GD_CustomItemPools_crocus.Doppel.Pandoracorn` *(+)* | 
`GD_CustomItemPools_crocus.Enforcer.BloodyHarvest` *(+)* | 
`GD_CustomItemPools_crocus.Enforcer.ManufacturerUnity` *(+)* | 
`GD_CustomItemPools_crocus.Enforcer.MercenaryDay` *(+)* | 
`GD_CustomItemPools_crocus.Enforcer.Pandoracorn` *(+)* | 
`GD_CustomItemPools_crocus.Gladiator.BloodyHarvest` *(+)* | 
`GD_CustomItemPools_crocus.Gladiator.ManufacturerUnity` *(+)* | 
`GD_CustomItemPools_crocus.Gladiator.MercenaryDay` *(+)* | 
`GD_CustomItemPools_crocus.Gladiator.Pandoracorn` *(+)* | 
`GD_CustomItemPools_crocus.Lawbringer.BloodyHarvest` *(+)* | 
`GD_CustomItemPools_crocus.Lawbringer.ManufacturerUnity` *(+)* | 
`GD_CustomItemPools_crocus.Lawbringer.MercenaryDay` *(+)* | 
`GD_CustomItemPools_crocus.Lawbringer.Pandoracorn` *(+)* | 
`GD_CustomItemPools_crocus.Prototype.BloodyHarvest` *(+)* | 
`GD_CustomItemPools_crocus.Prototype.ManufacturerUnity` *(+)* | 
`GD_CustomItemPools_crocus.Prototype.MercenaryDay` *(+)* | 
`GD_CustomItemPools_crocus.Prototype.Pandoracorn` *(+)* | 
`GD_CustomItemPools_petunia.Doppel.PetuniaHeads` **(M)** | 
`GD_CustomItemPools_petunia.Doppel.PetuniaSkins` **(M)** | 
`GD_CustomItemPools_petunia.Enforcer.PetuniaHeads` **(M)** | 
`GD_CustomItemPools_petunia.Enforcer.PetuniaSkins` **(M)** | 
`GD_CustomItemPools_petunia.Gladiator.PetuniaHeads` **(M)** | 
`GD_CustomItemPools_petunia.Gladiator.PetuniaSkins` **(M)** | 
`GD_CustomItemPools_petunia.Lawbringer.PetuniaHeads` **(M)** | 
`GD_CustomItemPools_petunia.Lawbringer.PetuniaSkins` **(M)** | 
`GD_CustomItemPools_petunia.Prototype.PetuniaHeads` **(M)** | 
`GD_CustomItemPools_petunia.Prototype.PetuniaSkins` **(M)** | 

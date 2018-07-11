See also: [[Custom SkinCOM/SkinGrenade/SkinRelic/SkinShield Registry|Custom SkinCOM Registry]]

*(For Borderlands: The Pre-Sequel Skinpool Info: [[TPS Custom Skin and Head Pool Registry]])*

One challenge with modding Borderlands 2/TPS is that we cannot add any new objects to the game -- only edit existing ones.  One problem with this is if you're trying to add custom drops to an enemy which didn't previously have a custom drop pool.

Fortunately, the way Gearbox set up the item pools for Skins/Heads, many of those item pools are superfluous and can be re-used.  This is what the UCP section `Loot Pool & Drop Changes -> Skinpool Fixes (Don't uncheck this)` does.  It "flattens" out the drop pool structure for skins/heads to free up 610 individual pools, which can then be used by any mod.

It turns out that this process is not entirely without side-effects, despite being theoretically consequence-free.  Borderlands changes some values in the main "rewards" loot pools dynamically, and putting moer than one item into one of these freed skin/headpools will cause those "rewards" pools to be altered.  For reward pools used for mission rewards or challenge rewards, this can result in the user receiving the wrong-class skin, and for reward pools used in drops, it can mean that some characters' skins/heads won't drop at all.  So far we've found no way around this, but given that many people don't care too much about skin/head drops, it's considered an acceptable tradeoff.

To know what skin/head rewards you'll be affecting, see the [[Borderlands 2 Skinpool Usage]] page, and for details on the dynamic changes by Borderlands which causes these problems, see [[Issues with Skinpools and Ingame Rewards]].

This page is intended to serve as a registry for which mods are using which loot pool - if two mods try to use the same pool, they'll be in conflict, and only one of the mods would be running correctly.  So, the thought is that any mod using one of these freed pools would make a note of it here.

The large modpacks/standalone mods FFYLands 2 and BL2Reborn aren't catalogued here, since it doesn't really make sense to do so.

# How To Choose What Pool To Use

There are some [[Issues with Skinpools and Ingame Rewards]] which make it a bit less than straightforward which skinpools you might want to use for modding purposes.  Basically, using these pools can screw up the master "Reward" pools they usually belong to, which can interfere with skin/head drops in the main game.

### If You're Only Putting A Single Item In The Pool

Skinpools with a single item in them is the one case where they do *not* screw up the Reward pools, so in this case you can choose basically any of the pools below without fear of screwing up any skin/head drops.  In fact, in this case you might *want* to choose pools which would otherwise cause problems with challenge/mission rewards (marked with a **(C)** or **(M)**, respectively), because that way mods which need to put more than one item in a pool would have more choices which don't affect challenge/mission rewards.  (UCP 4.1 does this, for all of its single-item pools.)  Please *don't* use pools marked with a *(+)* if you're only putting a single item in the pool, because those are more important for mods which need more than one item.

### If You're Putting More Than One Item In The Pool

In this case, you're going to end up screwing up one of the Rewards pools, no matter what.  In this case, it's best to avoid pools which are related to challenge/mission rewards (marked with a **(C)** or **(M)**, respectively), since those problems are more noticeable to the player.  There are also a handful of pools which are marked with a *(+)*, which are the absolute most safe to use -- their Reward pools are never actually mentioned in-game, so it doesn't matter if they get screwed up.  Feel free to use those, especially if you're working on a sort of "foundation" mod like UCP, but please leave at least a few of those free for UCP to expand into in the future, should it want to.

# The Loot Pools

This is detailed in the "How To Choose What Pool To Use" section above, but in summary:

* Putting two or more items into a pool marked with a **(C)** will interfere with the proper dispersal of skins/heads as challenge rewards
* Putting two or more items into pools marked with **(M)** will interfere with the proper dispersal of skins/heads as mission rewards.
* Pools marked with a *(+)* are completely safe to have two or more items without screwing up skin/head drops in the game.
* Putting two or more items into any of the other pools will interfere with various skin/head drops from enemies.  See [[Borderlands 2 Skinpool Usage]] for details.

Pool Name | Used In
--- | ---
`GD_CustomItemPools_allium.Assassin.AlliumTGHeads` **(M)** | Aaron0000's Slayer of Crawmerax COM
`GD_CustomItemPools_allium.Assassin.AlliumTGSkins` | Aaron0000's Slayer of Seraphs COM
`GD_CustomItemPools_allium.Assassin.AlliumXmasHeads` **(M)** | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_allium.Assassin.AlliumXmasSkins` | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_allium.Mechro.AlliumTGHeads` **(M)** | 
`GD_CustomItemPools_allium.Mechro.AlliumTGSkins` | Apocalyptech's Cold Dead Hands 1.0 / Stalkers Use Shields
`GD_CustomItemPools_allium.Mechro.AlliumXmasHeads` **(M)** | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_allium.Mechro.AlliumXmasSkins` | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_allium.Mercenary.AlliumTGHeads` **(M)** |
`GD_CustomItemPools_allium.Mercenary.AlliumTGSkins` | Apocalyptech's Cold Dead Hands 1.0 / Stalkers Use Shields
`GD_CustomItemPools_allium.Mercenary.AlliumXmasHeads` **(M)** | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_allium.Mercenary.AlliumXmasSkins` | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_allium.Psycho.AlliumTGHeads` **(M)** |
`GD_CustomItemPools_allium.Psycho.AlliumTGSkins` | Apocalyptech's Cold Dead Hands 1.0 / Stalkers Use Shields
`GD_CustomItemPools_allium.Psycho.AlliumXmasHeads` **(M)** | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_allium.Psycho.AlliumXmasSkins` | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_allium.Siren.AlliumTGHeads` **(M)** |
`GD_CustomItemPools_allium.Siren.AlliumTGSkins` |
`GD_CustomItemPools_allium.Siren.AlliumXmasHeads` **(M)** | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_allium.Siren.AlliumXmasSkins` | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_allium.Soldier.AlliumTGHeads` **(M)** |
`GD_CustomItemPools_allium.Soldier.AlliumTGSkins` |
`GD_CustomItemPools_allium.Soldier.AlliumXmasHeads` **(M)** | Apocalyptech's Cold Dead Hands 1.0 / Stalkers Use Shields
`GD_CustomItemPools_allium.Soldier.AlliumXmasSkins` | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_Aster.Assassin.AsterHead` *(+)* | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_Aster.Assassin.AsterSkin` *(+)* | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_Aster.Mechro.AsterHead` *(+)* | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_Aster.Mechro.AsterSkin` *(+)* | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_Aster.Mercenary.AsterHead` *(+)* | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_Aster.Mercenary.AsterSkin` *(+)* | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_Aster.Psycho.AsterHead` *(+)* | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_Aster.Psycho.AsterSkin` *(+)* |
`GD_CustomItemPools_Aster.Siren.AsterHead` *(+)* | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_Aster.Siren.AsterSkin` *(+)* |
`GD_CustomItemPools_Aster.Soldier.AsterHead` *(+)* | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_Aster.Soldier.AsterSkin` *(+)* |
`GD_CustomItemPools_Flax.Assassin.FlaxPumpkinHeads` **(M)** |
`GD_CustomItemPools_Flax.Assassin.FlaxSkins` *(+)* |
`GD_CustomItemPools_Flax.Mechro.FlaxPumpkinHeads` **(M)** |
`GD_CustomItemPools_Flax.Mechro.FlaxSkins` *(+)* |
`GD_CustomItemPools_Flax.Mercenary.FlaxPumpkinHeads` **(M)** |
`GD_CustomItemPools_Flax.Mercenary.FlaxSkins` *(+)* |
`GD_CustomItemPools_Flax.Psycho.FlaxPumpkinHeads` **(M)** |
`GD_CustomItemPools_Flax.Psycho.FlaxSkins` *(+)* |
`GD_CustomItemPools_Flax.Siren.FlaxPumpkinHeads` **(M)** |
`GD_CustomItemPools_Flax.Siren.FlaxSkins` *(+)* |
`GD_CustomItemPools_Flax.Soldier.FlaxPumpkinHeads` **(M)** |
`GD_CustomItemPools_Flax.Soldier.FlaxSkins` *(+)* |
`GD_CustomItemPools_Iris.Assassin.IrisHeads` |
`GD_CustomItemPools_Iris.Mechro.IrisHeads` |
`GD_CustomItemPools_Iris.Mercenary.IrisHeads` |
`GD_CustomItemPools_Iris.Siren.IrisHeads` |
`GD_CustomItemPools_Iris.Soldier.IrisHeads` |
`GD_CustomItemPools_Lilac.Psycho.BanditCommon` | Hemaxhu's Better Quests
`GD_CustomItemPools_Lilac.Psycho.BanditEpic` **(C)** |
`GD_CustomItemPools_Lilac.Psycho.BanditUncommon` **(C)** | Hemaxhu's Better Quests
`GD_CustomItemPools_Lilac.Psycho.Black` | Hemaxhu's Better Quests
`GD_CustomItemPools_Lilac.Psycho.BlueBold` **(C)** | Hemaxhu's Better Quests
`GD_CustomItemPools_Lilac.Psycho.BlueBoldAccent` **(C)** | Hemaxhu's Better Quests
`GD_CustomItemPools_Lilac.Psycho.BlueNinja` |
`GD_CustomItemPools_Lilac.Psycho.BluePale` **(C)** |
`GD_CustomItemPools_Lilac.Psycho.BluePattern` **(C)** |
`GD_CustomItemPools_Lilac.Psycho.CyanBold` **(C)** |
`GD_CustomItemPools_Lilac.Psycho.CyanBoldAccent` |
`GD_CustomItemPools_Lilac.Psycho.CyanNinja` |
`GD_CustomItemPools_Lilac.Psycho.CyanPale` **(M)** |
`GD_CustomItemPools_Lilac.Psycho.CyanPattern` |
`GD_CustomItemPools_Lilac.Psycho.DahlCommon` | Hemaxhu's Better Quests
`GD_CustomItemPools_Lilac.Psycho.DahlEpic` **(C)** |
`GD_CustomItemPools_Lilac.Psycho.DahlUncommon` |
`GD_CustomItemPools_Lilac.Psycho.Gearbox` *(+)* | AngrierPat's Deputy Badge
`GD_CustomItemPools_Lilac.Psycho.Gray` **(C)** |
`GD_CustomItemPools_Lilac.Psycho.GreenBold` **(C)** |
`GD_CustomItemPools_Lilac.Psycho.GreenBoldAccent` **(C)** |
`GD_CustomItemPools_Lilac.Psycho.GreenNinja` |
`GD_CustomItemPools_Lilac.Psycho.GreenPale` **(C)** |
`GD_CustomItemPools_Lilac.Psycho.GreenPattern` **(M)** |
`GD_CustomItemPools_Lilac.Psycho.Handsome` |
`GD_CustomItemPools_Lilac.Psycho.Head1` **(C)** |
`GD_CustomItemPools_Lilac.Psycho.Head10` |
`GD_CustomItemPools_Lilac.Psycho.Head2` |
`GD_CustomItemPools_Lilac.Psycho.Head3` |
`GD_CustomItemPools_Lilac.Psycho.Head4` |
`GD_CustomItemPools_Lilac.Psycho.Head5` |
`GD_CustomItemPools_Lilac.Psycho.Head6` **(M)** |
`GD_CustomItemPools_Lilac.Psycho.Head7` **(M)** |
`GD_CustomItemPools_Lilac.Psycho.Head8` |
`GD_CustomItemPools_Lilac.Psycho.Head9` **(M)** |
`GD_CustomItemPools_Lilac.Psycho.HyperionCommon` |
`GD_CustomItemPools_Lilac.Psycho.HyperionEpic` **(C)** |
`GD_CustomItemPools_Lilac.Psycho.HyperionUncommon` **(C)** |
`GD_CustomItemPools_Lilac.Psycho.IrisHeads` |
`GD_CustomItemPools_Lilac.Psycho.JakobsCommon` |
`GD_CustomItemPools_Lilac.Psycho.JakobsEpic` **(C)** |
`GD_CustomItemPools_Lilac.Psycho.JakobsUncommon` **(M)** |
`GD_CustomItemPools_Lilac.Psycho.MaliwanCommon` |
`GD_CustomItemPools_Lilac.Psycho.MaliwanEpic` **(C)** |
`GD_CustomItemPools_Lilac.Psycho.MaliwanUncommon` **(C)** |
`GD_CustomItemPools_Lilac.Psycho.MinecraftHeads` |
`GD_CustomItemPools_Lilac.Psycho.MinecraftSkins` | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_Lilac.Psycho.OrangeBold` **(C)** |
`GD_CustomItemPools_Lilac.Psycho.OrangeBoldAccent` **(C)** |
`GD_CustomItemPools_Lilac.Psycho.OrangeNinja` |
`GD_CustomItemPools_Lilac.Psycho.OrangePale` **(C)** |
`GD_CustomItemPools_Lilac.Psycho.OrangePattern` |
`GD_CustomItemPools_Lilac.Psycho.OrchidHeads` **(M)** |
`GD_CustomItemPools_Lilac.Psycho.PinkBold` |
`GD_CustomItemPools_Lilac.Psycho.PinkNinja` |
`GD_CustomItemPools_Lilac.Psycho.PinkPale` |
`GD_CustomItemPools_Lilac.Psycho.PinkPandoracorn` **(C)** |
`GD_CustomItemPools_Lilac.Psycho.PurpleBold` **(C)** |
`GD_CustomItemPools_Lilac.Psycho.PurpleDark` | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_Lilac.Psycho.PurpleNinja` **(M)** |
`GD_CustomItemPools_Lilac.Psycho.PurplePale` **(M)** |
`GD_CustomItemPools_Lilac.Psycho.RedBold` **(C)** |
`GD_CustomItemPools_Lilac.Psycho.RedBoldAccent` **(C)** |
`GD_CustomItemPools_Lilac.Psycho.RedNinja` | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_Lilac.Psycho.RedPale` **(C)** |
`GD_CustomItemPools_Lilac.Psycho.RedPattern` | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_Lilac.Psycho.SageHead` **(M)** |
`GD_CustomItemPools_Lilac.Psycho.SageSkin` **(M)** |
`GD_CustomItemPools_Lilac.Psycho.TedioreCommon` |
`GD_CustomItemPools_Lilac.Psycho.TedioreEpic` **(C)** |
`GD_CustomItemPools_Lilac.Psycho.TedioreUncommon` |
`GD_CustomItemPools_Lilac.Psycho.TorgueCommon` | Hemaxhu's Better Quests
`GD_CustomItemPools_Lilac.Psycho.TorgueEpic` **(C)** | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_Lilac.Psycho.TorgueUncommon` **(C)** | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_Lilac.Psycho.VladofCommon` |
`GD_CustomItemPools_Lilac.Psycho.VladofEpic` **(C)** | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_Lilac.Psycho.VladofUncommon` | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_Lilac.Psycho.White` | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_Lilac.Psycho.YellowBold` **(C)** |
`GD_CustomItemPools_Lilac.Psycho.YellowBoldAccent` **(M)** |
`GD_CustomItemPools_Lilac.Psycho.YellowNinja` |
`GD_CustomItemPools_Lilac.Psycho.YellowPale` **(C)** |
`GD_CustomItemPools_Lilac.Psycho.YellowPattern` |
`GD_CustomItemPools_Lobelia.Assassin.LobeliaHead` **(M)** |
`GD_CustomItemPools_Lobelia.Assassin.LobeliaSkin` **(M)** |
`GD_CustomItemPools_Lobelia.Mechro.LobeliaHead` **(M)** |
`GD_CustomItemPools_Lobelia.Mechro.LobeliaSkin` **(M)** |
`GD_CustomItemPools_Lobelia.Mercenary.LobeliaHead` **(M)** |
`GD_CustomItemPools_Lobelia.Mercenary.LobeliaSkin` **(M)** |
`GD_CustomItemPools_Lobelia.Psycho.LobeliaHead` **(M)** |
`GD_CustomItemPools_Lobelia.Psycho.LobeliaSkin` **(M)** |
`GD_CustomItemPools_Lobelia.Siren.LobeliaHead` **(M)** |
`GD_CustomItemPools_Lobelia.Siren.LobeliaSkin` **(M)** |
`GD_CustomItemPools_Lobelia.Soldier.LobeliaHead` **(M)** |
`GD_CustomItemPools_Lobelia.Soldier.LobeliaSkin` **(M)** |
`GD_CustomItemPools_MainGame.Assassin.BanditCommon` | UCP 4.0 (Add Heart Breaker to Blue)
`GD_CustomItemPools_MainGame.Assassin.BanditEpic` **(C)** | UCP (Add Love Thumper, etc, to Henry #1)
`GD_CustomItemPools_MainGame.Assassin.BanditUncommon` **(C)** | UCP (Add Torgue Legendaries, etc, to Piston)
`GD_CustomItemPools_MainGame.Assassin.Black` | UCP 4.0 (Add Shredifier to Bonehead)
`GD_CustomItemPools_MainGame.Assassin.BlueBold` **(C)** | UCP 4.0 (Add Sham to DJ Tanner)
`GD_CustomItemPools_MainGame.Assassin.BlueBoldAccent` **(C)** | UCP (Add Skyrocket to Boom Bewm)
`GD_CustomItemPools_MainGame.Assassin.BlueNinja` | UCP 4.0 (Add Sloth to Drunk Threshers)
`GD_CustomItemPools_MainGame.Assassin.BluePale` **(C)** | UCP 4.0 (Add Hive to Roscoe)
`GD_CustomItemPools_MainGame.Assassin.BluePattern` **(C)** | UCP 4.1 (Add Bitch to Sinkhole)
`GD_CustomItemPools_MainGame.Assassin.Borderlands1Head` *(+)* | UCP 4.1 (Add Twister to Dexiduous)
`GD_CustomItemPools_MainGame.Assassin.Borderlands1Skin` *(+)* | UCP 4.1 (Make Dragons Drop 4 Gemstone Guns)
`GD_CustomItemPools_MainGame.Assassin.CyanBold` **(C)** | UCP (Add Kitten, etc, to Motor Momma)
`GD_CustomItemPools_MainGame.Assassin.CyanBoldAccent` | UCP 4.0 (Add Rapier to Grendel)
`GD_CustomItemPools_MainGame.Assassin.CyanNinja` | UCP 4.0 (Add Scorpio to Fiona)
`GD_CustomItemPools_MainGame.Assassin.CyanPale` **(M)** | UCP (Add Landscaper to Sigmand)
`GD_CustomItemPools_MainGame.Assassin.CyanPattern` | UCP 4.0 (Add Veritas to Ikaroa)
`GD_CustomItemPools_MainGame.Assassin.DahlCommon` | UCP 4.0 (Add Aequitas to Moby)
`GD_CustomItemPools_MainGame.Assassin.DahlEpic` **(C)** | UCP 4.0 (Add Chulainn to Fire Crak'n)
`GD_CustomItemPools_MainGame.Assassin.DahlUncommon` | UCP 4.0 (Add Triquetra to Rue)
`GD_CustomItemPools_MainGame.Assassin.DigitalEdHeads` *(+)* | UCP 4.0 (Add Stomper to Dribbles), UCP 4.1 (Add Thunderball Fists, etc, to Flay)
`GD_CustomItemPools_MainGame.Assassin.DigitalEdSkins` *(+)* | UCP 4.0 (Add Lucrative Opporunity to Max), UCP 4.1 (Add Tidal Wave, etc, to Digi Saturn)
`GD_CustomItemPools_MainGame.Assassin.Gearbox` *(+)* | UCP 4.0 (Add CHOPPER to Der Monstrositat)
`GD_CustomItemPools_MainGame.Assassin.Gray` **(C)** | UCP (Add Evil Smasher to Mortar)
`GD_CustomItemPools_MainGame.Assassin.GreenBold` **(C)** | UCP 4.0 (Add Evil Smasher to Moretus)
`GD_CustomItemPools_MainGame.Assassin.GreenBoldAccent` **(C)** | UCP 4.0 (Add Bonus Package, etc, to Strip)
`GD_CustomItemPools_MainGame.Assassin.GreenNinja` | UCP 4.0 (Add Bitch, etc, to Rose)
`GD_CustomItemPools_MainGame.Assassin.GreenPale` **(C)** | UCP 4.0 (Add Orc to Warlord Slog)
`GD_CustomItemPools_MainGame.Assassin.GreenPattern` **(M)** | UCP (Add Volcano to Geary)
`GD_CustomItemPools_MainGame.Assassin.Handsome` |
`GD_CustomItemPools_MainGame.Assassin.Head1` **(C)** | UCP 4.0 (Add Buffalo to Dukino's Mom)
`GD_CustomItemPools_MainGame.Assassin.Head10` | UCP 4.0 (Add Buffalo to Digi Dukino's Mom)
`GD_CustomItemPools_MainGame.Assassin.Head2` | UCP 4.0 (Add Trespasser to Son of Mothrakk)
`GD_CustomItemPools_MainGame.Assassin.Head3` | UCP 4.0 (Add Pitchfork, etc, to Prospector Zeke #1)
`GD_CustomItemPools_MainGame.Assassin.Head4` | UCP 4.0 (Add Roaster to Smash-Head)
`GD_CustomItemPools_MainGame.Assassin.Head5` | UCP 4.0 (Add Bunny to Mister Boney Pants Guy)
`GD_CustomItemPools_MainGame.Assassin.Head6` **(M)** | UCP (Add Jolly Roger to Deckhand)
`GD_CustomItemPools_MainGame.Assassin.Head7` **(M)** | UCP (Add Octo to Old Slappy)
`GD_CustomItemPools_MainGame.Assassin.Head8` | UCP 4.0 (Add Orphan Maker to Tinkles)
`GD_CustomItemPools_MainGame.Assassin.Head9` **(M)** | UCP (Add RokSalt to Flinter)
`GD_CustomItemPools_MainGame.Assassin.HyperionCommon` | UCP 4.0 (Add Tidal Wave, etc, to Saturn)
`GD_CustomItemPools_MainGame.Assassin.HyperionEpic` **(C)** | UCP 4.0 (Add Tidal Wave, etc, to Digi Saturn)
`GD_CustomItemPools_MainGame.Assassin.HyperionUncommon` **(C)** | UCP 4.0 (Add SWORDSPLOSION!!! to Unmotivated Golem)
`GD_CustomItemPools_MainGame.Assassin.JakobsCommon` | UCP 4.0 (Add Sledge's Shotgun to BLNG Loader)
`GD_CustomItemPools_MainGame.Assassin.JakobsEpic` **(C)** | UCP 4.0 (Add Thunderball Fists, etc, to Flay)
`GD_CustomItemPools_MainGame.Assassin.JakobsUncommon` **(M)** | UCP (Add Bad Touch to P3RV-E)
`GD_CustomItemPools_MainGame.Assassin.MaliwanCommon` | UCP 4.0 (Add Bane to Mad Dog)
`GD_CustomItemPools_MainGame.Assassin.MaliwanEpic` **(C)** | UCP 4.0 (Add Crit to Arguk the Butcher)
`GD_CustomItemPools_MainGame.Assassin.MaliwanUncommon` **(C)** | UCP 4.0 (Add HellFire, etc, to Fuse)
`GD_CustomItemPools_MainGame.Assassin.MinecraftHeads` |
`GD_CustomItemPools_MainGame.Assassin.MinecraftSkins` | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_MainGame.Assassin.OrangeBold` **(C)** | UCP 4.0 (Add Nasty Surprise, etc, to Axel)
`GD_CustomItemPools_MainGame.Assassin.OrangeBoldAccent` **(C)** | UCP 4.0 (Add Captain Blades Midnight Star, etc, to H3RL-E)
`GD_CustomItemPools_MainGame.Assassin.OrangeNinja` | UCP 4.0 (Add Deputy's Badge, etc, to Garret)
`GD_CustomItemPools_MainGame.Assassin.OrangePale` **(C)** | UCP 4.0 (Add Love Thumper, etc, to Henry #2)
`GD_CustomItemPools_MainGame.Assassin.OrangePattern` | UCP 4.0 (Add Flame of the Firehawk, etc, to Cynder)
`GD_CustomItemPools_MainGame.Assassin.PinkBold` | UCP 4.0 (Add Fire Bee to Sully the Blacksmith)
`GD_CustomItemPools_MainGame.Assassin.PinkNinja` | UCP 4.0 (Add Moxxis Endowment to Mobley)
`GD_CustomItemPools_MainGame.Assassin.PinkPale` | UCP 4.0 (Add Moxxis Endowment to Gettle)
`GD_CustomItemPools_MainGame.Assassin.PinkPandoracorn` **(C)** | UCP 4.0 (Add Sheriffs Badge, etc, to Annie)
`GD_CustomItemPools_MainGame.Assassin.PurpleBold` **(C)** | UCP 4.0 (Add Teapot to Madame Von Bartlesby)
`GD_CustomItemPools_MainGame.Assassin.PurpleDark` | UCP 4.0 (Add Twister to Dexiduous), Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_MainGame.Assassin.PurpleNinja` **(M)** | UCP 4.0 (Make Dragons Drop 4 Gemstone Guns), UCP 4.1 (Add Evil Smasher to Moretus)
`GD_CustomItemPools_MainGame.Assassin.PurplePale` **(M)** | UCP 4.0 (Add Deputy's Badge, etc, to Deputy Winger), UCP 4.1 (Add Trespasser to Son of Mothrakk)
`GD_CustomItemPools_MainGame.Assassin.RedBold` **(C)** | UCP 4.0 (Add Emperor to the Skeleton Kings)
`GD_CustomItemPools_MainGame.Assassin.RedBoldAccent` **(C)** | UCP 4.0 (Add Fibber to Mimics)
`GD_CustomItemPools_MainGame.Assassin.RedNinja` | UCP 4.0 (Add Sand Hawk to Benny the Booster), Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_MainGame.Assassin.RedPale` **(C)** | UCP 4.0 (Add Pimpernel to Toothless Terry)
`GD_CustomItemPools_MainGame.Assassin.RedPattern` | UCP 4.0 (Add Rubi to Colin Zaford), Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_MainGame.Assassin.TedioreCommon` | UCP 4.0 (Add Kiss of Death to Bridget Hodunk)
`GD_CustomItemPools_MainGame.Assassin.TedioreEpic` **(C)** | UCP 4.0 (Buff Pot O' Gold)
`GD_CustomItemPools_MainGame.Assassin.TedioreUncommon` | 
`GD_CustomItemPools_MainGame.Assassin.TorgueCommon` | UCP 4.0 (Add Pitchfork, etc, to Prospector Zeke #2)
`GD_CustomItemPools_MainGame.Assassin.TorgueEpic` **(C)** | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_MainGame.Assassin.TorgueUncommon` **(C)** | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_MainGame.Assassin.VladofCommon` | 
`GD_CustomItemPools_MainGame.Assassin.VladofEpic` **(C)** | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_MainGame.Assassin.VladofUncommon` | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_MainGame.Assassin.White` | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_MainGame.Assassin.YellowBold` **(C)** | UCP 4.1 (Add Shredifier to Bone Head 3.0)
`GD_CustomItemPools_MainGame.Assassin.YellowBoldAccent` **(M)** |
`GD_CustomItemPools_MainGame.Assassin.YellowNinja` | 
`GD_CustomItemPools_MainGame.Assassin.YellowPale` **(C)** |
`GD_CustomItemPools_MainGame.Assassin.YellowPattern` | UCP 4.0 (Add Deliverance to Bad Maw)
`GD_CustomItemPools_MainGame.Mercenary.BanditCommon` | Hemaxhu's More Chests on Pandora / Better Roland's Chest 2.0
`GD_CustomItemPools_MainGame.Mercenary.BanditEpic` **(C)** | UCP 4.1 (Add Orphan Maker to Tinkles)
`GD_CustomItemPools_MainGame.Mercenary.BanditUncommon` **(C)** | Hemaxhu's More Chests on Pandora / Better Roland's Chest 2.0
`GD_CustomItemPools_MainGame.Mercenary.Black` | Hemaxhu's More Chests on Pandora / Better Roland's Chest 2.0
`GD_CustomItemPools_MainGame.Mercenary.BlueBold` **(C)** | Hemaxhu's More Chests on Pandora / Better Roland's Chest 2.0
`GD_CustomItemPools_MainGame.Mercenary.BlueBoldAccent` **(C)** | UCP 4.1 (Add Moxxis Endowment to Mobley)
`GD_CustomItemPools_MainGame.Mercenary.BlueNinja` |
`GD_CustomItemPools_MainGame.Mercenary.BluePale` **(C)** | Hemaxhu's More Chests on Pandora / Better Roland's Chest 2.0
`GD_CustomItemPools_MainGame.Mercenary.BluePattern` **(C)** | UCP 4.1 (Add Captain Blade's Otto Idol to Lieutenant Hoffman)
`GD_CustomItemPools_MainGame.Mercenary.Borderlands1Head` *(+)* | UCP 4.1 (Add Bonus Package, etc, to Strip)
`GD_CustomItemPools_MainGame.Mercenary.Borderlands1Skin` *(+)* | UCP 4.1 (Add Deputy's Badge, etc, to Deputy Winger)
`GD_CustomItemPools_MainGame.Mercenary.CyanBold` **(C)** | UCP 4.1 (Add Fibber to Mimics)
`GD_CustomItemPools_MainGame.Mercenary.CyanBoldAccent` |
`GD_CustomItemPools_MainGame.Mercenary.CyanNinja` |
`GD_CustomItemPools_MainGame.Mercenary.CyanPale` **(M)** | UCP 4.1 (Add Rubi to Colin Zaford)
`GD_CustomItemPools_MainGame.Mercenary.CyanPattern` | Hemaxhu's More Chests on Pandora / Better Roland's Chest 2.0
`GD_CustomItemPools_MainGame.Mercenary.DahlCommon` | Hemaxhu's More Chests on Pandora / Better Roland's Chest 2.0
`GD_CustomItemPools_MainGame.Mercenary.DahlEpic` **(C)** |
`GD_CustomItemPools_MainGame.Mercenary.DahlUncommon` |
`GD_CustomItemPools_MainGame.Mercenary.DigitalEdHeads` *(+)* | UCP 4.1 (Add HellFire, etc, to Fuse)
`GD_CustomItemPools_MainGame.Mercenary.DigitalEdSkins` *(+)* | UCP 4.1 (Add Deputy's Badge, etc, to Garret)
`GD_CustomItemPools_MainGame.Mercenary.Gearbox` *(+)* |
`GD_CustomItemPools_MainGame.Mercenary.Gray` **(C)** | UCP 4.1 (Add Emperor to the Skeleton Kings)
`GD_CustomItemPools_MainGame.Mercenary.GreenBold` **(C)** |
`GD_CustomItemPools_MainGame.Mercenary.GreenBoldAccent` **(C)** |
`GD_CustomItemPools_MainGame.Mercenary.GreenNinja` |
`GD_CustomItemPools_MainGame.Mercenary.GreenPale` **(C)** |
`GD_CustomItemPools_MainGame.Mercenary.GreenPattern` **(M)** | UCP 4.1 (Add Heart Breaker to Blue)
`GD_CustomItemPools_MainGame.Mercenary.Handsome` |
`GD_CustomItemPools_MainGame.Mercenary.Head1` **(C)** |
`GD_CustomItemPools_MainGame.Mercenary.Head10` |
`GD_CustomItemPools_MainGame.Mercenary.Head2` |
`GD_CustomItemPools_MainGame.Mercenary.Head3` |
`GD_CustomItemPools_MainGame.Mercenary.Head4` |
`GD_CustomItemPools_MainGame.Mercenary.Head5` |
`GD_CustomItemPools_MainGame.Mercenary.Head6` **(M)** | UCP 4.1 (Add Fire Bee to Sully the Blacksmith)
`GD_CustomItemPools_MainGame.Mercenary.Head7` **(M)** | UCP 4.1 (Add Rapier to Grendel)
`GD_CustomItemPools_MainGame.Mercenary.Head8` |
`GD_CustomItemPools_MainGame.Mercenary.Head9` **(M)** | UCP 4.1 (Add Aequitas to Moby)
`GD_CustomItemPools_MainGame.Mercenary.HyperionCommon` |
`GD_CustomItemPools_MainGame.Mercenary.HyperionEpic` **(C)** |
`GD_CustomItemPools_MainGame.Mercenary.HyperionUncommon` **(C)** |
`GD_CustomItemPools_MainGame.Mercenary.JakobsCommon` |
`GD_CustomItemPools_MainGame.Mercenary.JakobsEpic` **(C)** |
`GD_CustomItemPools_MainGame.Mercenary.JakobsUncommon` **(M)** | UCP 4.1 (Add Stomper to Dribbles)
`GD_CustomItemPools_MainGame.Mercenary.MaliwanCommon` |
`GD_CustomItemPools_MainGame.Mercenary.MaliwanEpic` **(C)** |
`GD_CustomItemPools_MainGame.Mercenary.MaliwanUncommon` **(C)** | UCP 4.0 (Add Bitch to Sinkhole)
`GD_CustomItemPools_MainGame.Mercenary.MinecraftHeads` |
`GD_CustomItemPools_MainGame.Mercenary.MinecraftSkins` | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_MainGame.Mercenary.OrangeBold` **(C)** |
`GD_CustomItemPools_MainGame.Mercenary.OrangeBoldAccent` **(C)** |
`GD_CustomItemPools_MainGame.Mercenary.OrangeNinja` |
`GD_CustomItemPools_MainGame.Mercenary.OrangePale` **(C)** |
`GD_CustomItemPools_MainGame.Mercenary.OrangePattern` |
`GD_CustomItemPools_MainGame.Mercenary.PinkBold` |
`GD_CustomItemPools_MainGame.Mercenary.PinkNinja` |
`GD_CustomItemPools_MainGame.Mercenary.PinkPale` |
`GD_CustomItemPools_MainGame.Mercenary.PinkPandoracorn` **(C)** |
`GD_CustomItemPools_MainGame.Mercenary.PurpleBold` **(C)** |
`GD_CustomItemPools_MainGame.Mercenary.PurpleDark` | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_MainGame.Mercenary.PurpleNinja` **(M)** | UCP 4.1 (Add Orc to Warlord Slog)
`GD_CustomItemPools_MainGame.Mercenary.PurplePale` **(M)** | UCP 4.1 (Add Pitchfork, etc to Prospector Zeke)
`GD_CustomItemPools_MainGame.Mercenary.RedBold` **(C)** |
`GD_CustomItemPools_MainGame.Mercenary.RedBoldAccent` **(C)** |
`GD_CustomItemPools_MainGame.Mercenary.RedNinja` | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_MainGame.Mercenary.RedPale` **(C)** |
`GD_CustomItemPools_MainGame.Mercenary.RedPattern` | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_MainGame.Mercenary.TedioreCommon` |
`GD_CustomItemPools_MainGame.Mercenary.TedioreEpic` **(C)** |
`GD_CustomItemPools_MainGame.Mercenary.TedioreUncommon` |
`GD_CustomItemPools_MainGame.Mercenary.TorgueCommon` |
`GD_CustomItemPools_MainGame.Mercenary.TorgueEpic` **(C)** | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_MainGame.Mercenary.TorgueUncommon` **(C)** | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_MainGame.Mercenary.VladofCommon` |
`GD_CustomItemPools_MainGame.Mercenary.VladofEpic` **(C)** | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_MainGame.Mercenary.VladofUncommon` | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_MainGame.Mercenary.White` | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_MainGame.Mercenary.YellowBold` **(C)** | UCP 4.1 (Add Bane to Mad Dog)
`GD_CustomItemPools_MainGame.Mercenary.YellowBoldAccent` **(M)** |
`GD_CustomItemPools_MainGame.Mercenary.YellowNinja` |
`GD_CustomItemPools_MainGame.Mercenary.YellowPale` **(C)** |
`GD_CustomItemPools_MainGame.Mercenary.YellowPattern` |
`GD_CustomItemPools_MainGame.Siren.BanditCommon` |
`GD_CustomItemPools_MainGame.Siren.BanditEpic` **(C)** | UCP 4.1 (Add SWORDSPLOSION!!! to Unmotivated Golem)
`GD_CustomItemPools_MainGame.Siren.BanditUncommon` **(C)** | UCP 4.1 (Add Crit to Arguk the Butcher)
`GD_CustomItemPools_MainGame.Siren.Black` |
`GD_CustomItemPools_MainGame.Siren.BlueBold` **(C)** |
`GD_CustomItemPools_MainGame.Siren.BlueBoldAccent` **(C)** | UCP 4.1 (Add Moxxis Endowment to Gettle)
`GD_CustomItemPools_MainGame.Siren.BlueNinja` |
`GD_CustomItemPools_MainGame.Siren.BluePale` **(C)** |
`GD_CustomItemPools_MainGame.Siren.BluePattern` **(C)** | UCP 4.1 (Add Dahlminator to Thermitage)
`GD_CustomItemPools_MainGame.Siren.Borderlands1Head` *(+)* | UCP 4.1 (Add Bitch, etc, to Rose)
`GD_CustomItemPools_MainGame.Siren.Borderlands1Skin` *(+)* | UCP 4.1 (Buff Pot O' Gold)
`GD_CustomItemPools_MainGame.Siren.CyanBold` **(C)** | UCP 4.1 (Add Pimpernel to Toothless Terry)
`GD_CustomItemPools_MainGame.Siren.CyanBoldAccent` |
`GD_CustomItemPools_MainGame.Siren.CyanNinja` |
`GD_CustomItemPools_MainGame.Siren.CyanPale` **(M)** | UCP 4.1 (Add Captain Blade's Midnight Star to Lieutenant White)
`GD_CustomItemPools_MainGame.Siren.CyanPattern` |
`GD_CustomItemPools_MainGame.Siren.DahlCommon` |
`GD_CustomItemPools_MainGame.Siren.DahlEpic` **(C)** |
`GD_CustomItemPools_MainGame.Siren.DahlUncommon` |
`GD_CustomItemPools_MainGame.Siren.DigitalEdHeads` *(+)* | UCP 4.1 (Add Nasty Surprise, etc, to Axel)
`GD_CustomItemPools_MainGame.Siren.DigitalEdSkins` *(+)* | UCP 4.1 (Add Flame of the Firehawk, etc, to Cynder)
`GD_CustomItemPools_MainGame.Siren.Gearbox` *(+)* | AngrierPat's Fire Bee
`GD_CustomItemPools_MainGame.Siren.Gray` **(C)** | UCP 4.1 (Add Pitchfork, etc to Prospector Zeke)
`GD_CustomItemPools_MainGame.Siren.GreenBold` **(C)** |
`GD_CustomItemPools_MainGame.Siren.GreenBoldAccent` **(C)** |
`GD_CustomItemPools_MainGame.Siren.GreenNinja` |
`GD_CustomItemPools_MainGame.Siren.GreenPale` **(C)** |
`GD_CustomItemPools_MainGame.Siren.GreenPattern` **(M)** | UCP 4.1 (Add Shredifier to Bone Head 2.0)
`GD_CustomItemPools_MainGame.Siren.Handsome` |
`GD_CustomItemPools_MainGame.Siren.Head1` **(C)** |
`GD_CustomItemPools_MainGame.Siren.Head10` |
`GD_CustomItemPools_MainGame.Siren.Head2` |
`GD_CustomItemPools_MainGame.Siren.Head3` |
`GD_CustomItemPools_MainGame.Siren.Head4` |
`GD_CustomItemPools_MainGame.Siren.Head5` |
`GD_CustomItemPools_MainGame.Siren.Head6` **(M)** | UCP 4.1 (Add Hive to Roscoe)
`GD_CustomItemPools_MainGame.Siren.Head7` **(M)** | UCP 4.1 (Add Scorpio to Fiona)
`GD_CustomItemPools_MainGame.Siren.Head8` |
`GD_CustomItemPools_MainGame.Siren.Head9` **(M)** | UCP 4.1 (Add Chulainn to Fire Crak'n)
`GD_CustomItemPools_MainGame.Siren.HyperionCommon` |
`GD_CustomItemPools_MainGame.Siren.HyperionEpic` **(C)** |
`GD_CustomItemPools_MainGame.Siren.HyperionUncommon` **(C)** |
`GD_CustomItemPools_MainGame.Siren.JakobsCommon` |
`GD_CustomItemPools_MainGame.Siren.JakobsEpic` **(C)** |
`GD_CustomItemPools_MainGame.Siren.JakobsUncommon` **(M)** | UCP 4.1 (Add Lucrative Opporunity to Max)
`GD_CustomItemPools_MainGame.Siren.MaliwanCommon` |
`GD_CustomItemPools_MainGame.Siren.MaliwanEpic` **(C)** |
`GD_CustomItemPools_MainGame.Siren.MaliwanUncommon` **(C)** |
`GD_CustomItemPools_MainGame.Siren.MinecraftHeads` |
`GD_CustomItemPools_MainGame.Siren.MinecraftSkins` | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_MainGame.Siren.OrangeBold` **(C)** |
`GD_CustomItemPools_MainGame.Siren.OrangeBoldAccent` **(C)** |
`GD_CustomItemPools_MainGame.Siren.OrangeNinja` |
`GD_CustomItemPools_MainGame.Siren.OrangePale` **(C)** |
`GD_CustomItemPools_MainGame.Siren.OrangePattern` |
`GD_CustomItemPools_MainGame.Siren.PinkBold` |
`GD_CustomItemPools_MainGame.Siren.PinkNinja` |
`GD_CustomItemPools_MainGame.Siren.PinkPale` |
`GD_CustomItemPools_MainGame.Siren.PinkPandoracorn` **(C)** |
`GD_CustomItemPools_MainGame.Siren.PurpleBold` **(C)** |
`GD_CustomItemPools_MainGame.Siren.PurpleDark` | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_MainGame.Siren.PurpleNinja` **(M)** | UCP 4.1 (Add Buffalo to Dukino's Mom)
`GD_CustomItemPools_MainGame.Siren.PurplePale` **(M)** | UCP 4.1 (Add Roaster to Smash-Head)
`GD_CustomItemPools_MainGame.Siren.RedBold` **(C)** |
`GD_CustomItemPools_MainGame.Siren.RedBoldAccent` **(C)** |
`GD_CustomItemPools_MainGame.Siren.RedNinja` | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_MainGame.Siren.RedPale` **(C)** |
`GD_CustomItemPools_MainGame.Siren.RedPattern` | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_MainGame.Siren.TedioreCommon` |
`GD_CustomItemPools_MainGame.Siren.TedioreEpic` **(C)** |
`GD_CustomItemPools_MainGame.Siren.TedioreUncommon` |
`GD_CustomItemPools_MainGame.Siren.TorgueCommon` |
`GD_CustomItemPools_MainGame.Siren.TorgueEpic` **(C)** | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_MainGame.Siren.TorgueUncommon` **(C)** | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_MainGame.Siren.VladofCommon` |
`GD_CustomItemPools_MainGame.Siren.VladofEpic` **(C)** | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_MainGame.Siren.VladofUncommon` | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_MainGame.Siren.White` | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_MainGame.Siren.YellowBold` **(C)** |
`GD_CustomItemPools_MainGame.Siren.YellowBoldAccent` **(M)** |
`GD_CustomItemPools_MainGame.Siren.YellowNinja` |
`GD_CustomItemPools_MainGame.Siren.YellowPale` **(C)** |
`GD_CustomItemPools_MainGame.Siren.YellowPattern` |
`GD_CustomItemPools_MainGame.Soldier.BanditCommon` |
`GD_CustomItemPools_MainGame.Soldier.BanditEpic` **(C)** | UCP 4.1 (Add Sledge's Shotgun to BLNG Loader)
`GD_CustomItemPools_MainGame.Soldier.BanditUncommon` **(C)** | UCP 4.1 (Add Love Thumper, etc to Henry)
`GD_CustomItemPools_MainGame.Soldier.Black` |
`GD_CustomItemPools_MainGame.Soldier.BlueBold` **(C)** |
`GD_CustomItemPools_MainGame.Soldier.BlueBoldAccent` **(C)** | UCP 4.1 (Add Teapot to Madame Von Bartlesby)
`GD_CustomItemPools_MainGame.Soldier.BlueNinja` |
`GD_CustomItemPools_MainGame.Soldier.BluePale` **(C)** |
`GD_CustomItemPools_MainGame.Soldier.BluePattern` **(C)** | UCP 4.1 (Add Sledge's Shotgun to Muscles)
`GD_CustomItemPools_MainGame.Soldier.Borderlands1Head` *(+)* | UCP 4.1 (Add Tidal Wave, etc, to Saturn)
`GD_CustomItemPools_MainGame.Soldier.Borderlands1Skin` *(+)* | UCP 4.1 (Add Deliverance to Bad Maw)
`GD_CustomItemPools_MainGame.Soldier.CyanBold` **(C)** | UCP 4.1 (Add Kiss of Death to Bridget Hodunk)
`GD_CustomItemPools_MainGame.Soldier.CyanBoldAccent` |
`GD_CustomItemPools_MainGame.Soldier.CyanNinja` |
`GD_CustomItemPools_MainGame.Soldier.CyanPale` **(M)** | UCP 4.1 (Add Sand Hawk to Benny the Booster)
`GD_CustomItemPools_MainGame.Soldier.CyanPattern` |
`GD_CustomItemPools_MainGame.Soldier.DahlCommon` |
`GD_CustomItemPools_MainGame.Soldier.DahlEpic` **(C)** |
`GD_CustomItemPools_MainGame.Soldier.DahlUncommon` |
`GD_CustomItemPools_MainGame.Soldier.DigitalEdHeads` *(+)* | UCP 4.1 (Add Captain Blades Midnight Star, etc, to H3RL-E)
`GD_CustomItemPools_MainGame.Soldier.DigitalEdSkins` *(+)* | UCP 4.1 (Add Sheriffs Badge, etc, to Annie)
`GD_CustomItemPools_MainGame.Soldier.Gearbox` *(+)* |
`GD_CustomItemPools_MainGame.Soldier.Gray` **(C)** | UCP 4.1 (Add Afterburner to Shirtless Man)
`GD_CustomItemPools_MainGame.Soldier.GreenBold` **(C)** |
`GD_CustomItemPools_MainGame.Soldier.GreenBoldAccent` **(C)** |
`GD_CustomItemPools_MainGame.Soldier.GreenNinja` |
`GD_CustomItemPools_MainGame.Soldier.GreenPale` **(C)** |
`GD_CustomItemPools_MainGame.Soldier.GreenPattern` **(M)** | UCP 4.1 (Add Sham to DJ Tanner)
`GD_CustomItemPools_MainGame.Soldier.Handsome` |
`GD_CustomItemPools_MainGame.Soldier.Head1` **(C)** |
`GD_CustomItemPools_MainGame.Soldier.Head10` |
`GD_CustomItemPools_MainGame.Soldier.Head2` |
`GD_CustomItemPools_MainGame.Soldier.Head3` |
`GD_CustomItemPools_MainGame.Soldier.Head4` |
`GD_CustomItemPools_MainGame.Soldier.Head5` |
`GD_CustomItemPools_MainGame.Soldier.Head6` **(M)** | UCP 4.1 (Add Sloth to Drunk Threshers)
`GD_CustomItemPools_MainGame.Soldier.Head7` **(M)** | UCP 4.1 (Add Veritas to Ikaroa)
`GD_CustomItemPools_MainGame.Soldier.Head8` |
`GD_CustomItemPools_MainGame.Soldier.Head9` **(M)** | UCP 4.1 (Add Triquetra to Rue)
`GD_CustomItemPools_MainGame.Soldier.HyperionCommon` |
`GD_CustomItemPools_MainGame.Soldier.HyperionEpic` **(C)** |
`GD_CustomItemPools_MainGame.Soldier.HyperionUncommon` **(C)** |
`GD_CustomItemPools_MainGame.Soldier.JakobsCommon` |
`GD_CustomItemPools_MainGame.Soldier.JakobsEpic` **(C)** |
`GD_CustomItemPools_MainGame.Soldier.JakobsUncommon` **(M)** | UCP 4.1 (Add CHOPPER to Der Monstrositat)
`GD_CustomItemPools_MainGame.Soldier.MaliwanCommon` |
`GD_CustomItemPools_MainGame.Soldier.MaliwanEpic` **(C)** |
`GD_CustomItemPools_MainGame.Soldier.MaliwanUncommon` **(C)** |
`GD_CustomItemPools_MainGame.Soldier.MinecraftHeads` |
`GD_CustomItemPools_MainGame.Soldier.MinecraftSkins` | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_MainGame.Soldier.OrangeBold` **(C)** |
`GD_CustomItemPools_MainGame.Soldier.OrangeBoldAccent` **(C)** |
`GD_CustomItemPools_MainGame.Soldier.OrangeNinja` |
`GD_CustomItemPools_MainGame.Soldier.OrangePale` **(C)** |
`GD_CustomItemPools_MainGame.Soldier.OrangePattern` |
`GD_CustomItemPools_MainGame.Soldier.PinkBold` |
`GD_CustomItemPools_MainGame.Soldier.PinkNinja` |
`GD_CustomItemPools_MainGame.Soldier.PinkPale` |
`GD_CustomItemPools_MainGame.Soldier.PinkPandoracorn` **(C)** |
`GD_CustomItemPools_MainGame.Soldier.PurpleBold` **(C)** |
`GD_CustomItemPools_MainGame.Soldier.PurpleDark` | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_MainGame.Soldier.PurpleNinja` **(M)** | UCP 4.1 (Add Buffalo to Digi Dukino's Mom)
`GD_CustomItemPools_MainGame.Soldier.PurplePale` **(M)** | UCP 4.1 (Add Bunny to Mister Boney Pants Guy)
`GD_CustomItemPools_MainGame.Soldier.RedBold` **(C)** |
`GD_CustomItemPools_MainGame.Soldier.RedBoldAccent` **(C)** |
`GD_CustomItemPools_MainGame.Soldier.RedNinja` | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_MainGame.Soldier.RedPale` **(C)** |
`GD_CustomItemPools_MainGame.Soldier.RedPattern` | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_MainGame.Soldier.TedioreCommon` |
`GD_CustomItemPools_MainGame.Soldier.TedioreEpic` **(C)** |
`GD_CustomItemPools_MainGame.Soldier.TedioreUncommon` |
`GD_CustomItemPools_MainGame.Soldier.TorgueCommon` |
`GD_CustomItemPools_MainGame.Soldier.TorgueEpic` **(C)** | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_MainGame.Soldier.TorgueUncommon` **(C)** | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_MainGame.Soldier.VladofCommon` |
`GD_CustomItemPools_MainGame.Soldier.VladofEpic` **(C)** | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_MainGame.Soldier.VladofUncommon` | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_MainGame.Soldier.White` | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_MainGame.Soldier.YellowBold` **(C)** | 
`GD_CustomItemPools_MainGame.Soldier.YellowBoldAccent` **(M)** | Hemaxhu's Better Quests
`GD_CustomItemPools_MainGame.Soldier.YellowNinja` | Hemaxhu's Better Quests
`GD_CustomItemPools_MainGame.Soldier.YellowPale` **(C)** | Hemaxhu's Better Quests
`GD_CustomItemPools_MainGame.Soldier.YellowPattern` | Hemaxhu's Better Quests
`GD_CustomItemPools_nasturtium.Assassin.NasturtiumEasterHeads` **(M)** |
`GD_CustomItemPools_nasturtium.Assassin.NasturtiumEasterSkins` |
`GD_CustomItemPools_nasturtium.Assassin.NasturtiumVdayHeads` **(M)** |
`GD_CustomItemPools_nasturtium.Assassin.NasturtiumVdaySkins` |
`GD_CustomItemPools_nasturtium.Mechro.NasturtiumEasterHeads` **(M)** |
`GD_CustomItemPools_nasturtium.Mechro.NasturtiumEasterSkins` |
`GD_CustomItemPools_nasturtium.Mechro.NasturtiumVdayHeads` **(M)** |
`GD_CustomItemPools_nasturtium.Mechro.NasturtiumVdaySkins` |
`GD_CustomItemPools_nasturtium.Mercenary.NasturtiumEasterHeads` **(M)** |
`GD_CustomItemPools_nasturtium.Mercenary.NasturtiumEasterSkins` |
`GD_CustomItemPools_nasturtium.Mercenary.NasturtiumVdayHeads` **(M)** |
`GD_CustomItemPools_nasturtium.Mercenary.NasturtiumVdaySkins` |
`GD_CustomItemPools_nasturtium.Psycho.NasturtiumEasterHeads` **(M)** |
`GD_CustomItemPools_nasturtium.Psycho.NasturtiumEasterSkins` |
`GD_CustomItemPools_nasturtium.Psycho.NasturtiumVdayHeads` **(M)** |
`GD_CustomItemPools_nasturtium.Psycho.NasturtiumVdaySkins` |
`GD_CustomItemPools_nasturtium.Siren.NasturtiumEasterHeads` **(M)** |
`GD_CustomItemPools_nasturtium.Siren.NasturtiumEasterSkins` |
`GD_CustomItemPools_nasturtium.Siren.NasturtiumVdayHeads` **(M)** |
`GD_CustomItemPools_nasturtium.Siren.NasturtiumVdaySkins` |
`GD_CustomItemPools_nasturtium.Soldier.NasturtiumEasterHeads` **(M)** |
`GD_CustomItemPools_nasturtium.Soldier.NasturtiumEasterSkins` |
`GD_CustomItemPools_nasturtium.Soldier.NasturtiumVdayHeads` **(M)** |
`GD_CustomItemPools_nasturtium.Soldier.NasturtiumVdaySkins` |
`GD_CustomItemPools_Orchid.Assassin.OrchidHeads` **(M)** |
`GD_CustomItemPools_Orchid.Mechro.OrchidHeads` **(M)** |
`GD_CustomItemPools_Orchid.Mercenary.OrchidHeads` **(M)** |
`GD_CustomItemPools_Orchid.Siren.OrchidHeads` **(M)** |
`GD_CustomItemPools_Orchid.Soldier.OrchidHeads` **(M)** |
`GD_CustomItemPools_Peony.Assassin.PeonyHeads` *(+)* |
`GD_CustomItemPools_Peony.Assassin.PeonySkins` *(+)* |
`GD_CustomItemPools_Peony.Mechro.PeonyHeads` *(+)* |
`GD_CustomItemPools_Peony.Mechro.PeonySkins` *(+)* |
`GD_CustomItemPools_Peony.Mercenary.PeonyHeads` *(+)* |
`GD_CustomItemPools_Peony.Mercenary.PeonySkins` *(+)* |
`GD_CustomItemPools_Peony.Psycho.PeonyHeads` *(+)* |
`GD_CustomItemPools_Peony.Psycho.PeonySkins` *(+)* |
`GD_CustomItemPools_Peony.Siren.PeonyHeads` *(+)* |
`GD_CustomItemPools_Peony.Siren.PeonySkins` *(+)* |
`GD_CustomItemPools_Peony.Soldier.PeonyHeads` *(+)* |
`GD_CustomItemPools_Peony.Soldier.PeonySkins` *(+)* |
`GD_CustomItemPools_Sage.Assassin.SageHead` **(M)** |
`GD_CustomItemPools_Sage.Assassin.SageSkin` **(M)** |
`GD_CustomItemPools_Sage.Mechro.SageHead` **(M)** |
`GD_CustomItemPools_Sage.Mechro.SageSkin` **(M)** |
`GD_CustomItemPools_Sage.Mercenary.SageHead` **(M)** |
`GD_CustomItemPools_Sage.Mercenary.SageSkin` **(M)** |
`GD_CustomItemPools_Sage.Siren.SageHead` **(M)** |
`GD_CustomItemPools_Sage.Siren.SageSkin` **(M)** |
`GD_CustomItemPools_Sage.Soldier.SageHead` **(M)** |
`GD_CustomItemPools_Sage.Soldier.SageSkin` **(M)** |
`GD_CustomItemPools_tulip.Mechro.BanditCommon` |
`GD_CustomItemPools_tulip.Mechro.BanditEpic` **(C)** |
`GD_CustomItemPools_tulip.Mechro.BanditUncommon` **(C)** |
`GD_CustomItemPools_tulip.Mechro.Black` |
`GD_CustomItemPools_tulip.Mechro.BlueBold` **(C)** |
`GD_CustomItemPools_tulip.Mechro.BlueBoldAccent` **(C)** |
`GD_CustomItemPools_tulip.Mechro.BlueNinja` |
`GD_CustomItemPools_tulip.Mechro.BluePale` **(C)** |
`GD_CustomItemPools_tulip.Mechro.BluePattern` **(C)** |
`GD_CustomItemPools_tulip.Mechro.CyanBold` **(C)** |
`GD_CustomItemPools_tulip.Mechro.CyanBoldAccent` |
`GD_CustomItemPools_tulip.Mechro.CyanNinja` |
`GD_CustomItemPools_tulip.Mechro.CyanPale` **(M)** |
`GD_CustomItemPools_tulip.Mechro.CyanPattern` |
`GD_CustomItemPools_tulip.Mechro.DahlCommon` |
`GD_CustomItemPools_tulip.Mechro.DahlEpic` **(C)** | Hemaxhu's Better Quests
`GD_CustomItemPools_tulip.Mechro.DahlUncommon` |
`GD_CustomItemPools_tulip.Mechro.Gearbox` *(+)* | AngrierPat's Pandemic Bullyrott
`GD_CustomItemPools_tulip.Mechro.Gray` **(C)** |
`GD_CustomItemPools_tulip.Mechro.GreenBold` **(C)** |
`GD_CustomItemPools_tulip.Mechro.GreenBoldAccent` **(C)** |
`GD_CustomItemPools_tulip.Mechro.GreenNinja` |
`GD_CustomItemPools_tulip.Mechro.GreenPale` **(C)** |
`GD_CustomItemPools_tulip.Mechro.GreenPattern` **(M)** |
`GD_CustomItemPools_tulip.Mechro.Handsome` |
`GD_CustomItemPools_tulip.Mechro.Head1` **(C)** |
`GD_CustomItemPools_tulip.Mechro.Head2` |
`GD_CustomItemPools_tulip.Mechro.Head3` |
`GD_CustomItemPools_tulip.Mechro.Head4` |
`GD_CustomItemPools_tulip.Mechro.Head5` |
`GD_CustomItemPools_tulip.Mechro.Head6` **(M)** |
`GD_CustomItemPools_tulip.Mechro.Head7` **(M)** |
`GD_CustomItemPools_tulip.Mechro.Head8` |
`GD_CustomItemPools_tulip.Mechro.Head9` **(M)** |
`GD_CustomItemPools_tulip.Mechro.HyperionCommon` |
`GD_CustomItemPools_tulip.Mechro.HyperionEpic` **(C)** |
`GD_CustomItemPools_tulip.Mechro.HyperionUncommon` **(C)** |
`GD_CustomItemPools_tulip.Mechro.JakobsCommon` |
`GD_CustomItemPools_tulip.Mechro.JakobsEpic` **(C)** |
`GD_CustomItemPools_tulip.Mechro.JakobsUncommon` **(M)** |
`GD_CustomItemPools_tulip.Mechro.MaliwanCommon` |
`GD_CustomItemPools_tulip.Mechro.MaliwanEpic` **(C)** |
`GD_CustomItemPools_tulip.Mechro.MaliwanUncommon` **(C)** |
`GD_CustomItemPools_tulip.Mechro.MinecraftHeads` |
`GD_CustomItemPools_tulip.Mechro.MinecraftSkins` | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_tulip.Mechro.OrangeBold` **(C)** |
`GD_CustomItemPools_tulip.Mechro.OrangeBoldAccent` **(C)** |
`GD_CustomItemPools_tulip.Mechro.OrangeNinja` |
`GD_CustomItemPools_tulip.Mechro.OrangePale` **(C)** |
`GD_CustomItemPools_tulip.Mechro.OrangePattern` |
`GD_CustomItemPools_tulip.Mechro.PinkBold` |
`GD_CustomItemPools_tulip.Mechro.PinkNinja` |
`GD_CustomItemPools_tulip.Mechro.PinkPale` |
`GD_CustomItemPools_tulip.Mechro.PinkPandoracorn` **(C)** |
`GD_CustomItemPools_tulip.Mechro.PurpleBold` **(C)** |
`GD_CustomItemPools_tulip.Mechro.PurpleDark` | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_tulip.Mechro.PurpleNinja` **(M)** |
`GD_CustomItemPools_tulip.Mechro.PurplePale` **(M)** |
`GD_CustomItemPools_tulip.Mechro.RedBold` **(C)** |
`GD_CustomItemPools_tulip.Mechro.RedBoldAccent` **(C)** |
`GD_CustomItemPools_tulip.Mechro.RedNinja` | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_tulip.Mechro.RedPale` **(C)** |
`GD_CustomItemPools_tulip.Mechro.RedPattern` | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_tulip.Mechro.TedioreCommon` |
`GD_CustomItemPools_tulip.Mechro.TedioreEpic` **(C)** |
`GD_CustomItemPools_tulip.Mechro.TedioreUncommon` |
`GD_CustomItemPools_tulip.Mechro.TorgueCommon` |
`GD_CustomItemPools_tulip.Mechro.TorgueEpic` **(C)** | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_tulip.Mechro.TorgueUncommon` **(C)** | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_tulip.Mechro.VladofCommon` |
`GD_CustomItemPools_tulip.Mechro.VladofEpic` **(C)** | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_tulip.Mechro.VladofUncommon` | Apocalyptech's Cold Dead Hands 1.0
`GD_CustomItemPools_tulip.Mechro.White` | Apocalyptech's Cold Dead Hands 1.1+
`GD_CustomItemPools_tulip.Mechro.YellowBold` **(C)** |
`GD_CustomItemPools_tulip.Mechro.YellowBoldAccent` **(M)** |
`GD_CustomItemPools_tulip.Mechro.YellowNinja` |
`GD_CustomItemPools_tulip.Mechro.YellowPale` **(C)** |
`GD_CustomItemPools_tulip.Mechro.YellowPattern` |
`GD_ItemPools_Shop.WeaponPools. Shoppool_FeaturedItem_WeaponMachine_Skins` |

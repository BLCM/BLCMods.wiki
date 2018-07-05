It turns out there's some strange interactions which go on between the stock Borderlands 2/TPS Ingame Rewards (where, for instance, you are awarded a skin for killing N enemies with an Assault Rifle, or some mission rewards), and the UCP "Skinpool Fixes" section which reassigns skin and head pools for use by mods.  This actually extends to more generic skin/head drops by enemies in the game, as well.  This page attempts to detail the situation for anyone who might be curious what happens.

Note that the examples in here are all from Borderlands 2, but The Pre-Sequel has the exact same problem.

* [Reward Pools, and How UCP Tweaks Them](#reward-pools-and-how-ucp-tweaks-them)
* [The problem with Challenge Rewards](#the-problem-with-challenge-rewards)
  * [Example](#example)
* [What To Do About It](#what-to-do-about-it)
* [Affected Reward Pools](#affected-reward-pools)
* [Skinpools To Avoid in BL2](#skinpools-to-avoid-in-bl2)

# Reward Pools, and How UCP Tweaks Them

Basically, Borderlands has a "Rewards" pool for each flavor of skin/head, which contains a `BalancedItems` section, one for each character.  For instance, here is a very abbreviated version of the `BalancedItems` array for `GD_CustomItemPools_MainGame.Rewards.RedBoldAccent`:

```
  BalancedItems(0)=( 
        ItmPoolDefinition=ItemPoolDefinition'GD_CustomItemPools_MainGame.Assassin.RedBoldAccent', 
        InvBalanceDefinition=None,
    )
  BalancedItems(1)=( 
        ItmPoolDefinition=ItemPoolDefinition'GD_CustomItemPools_MainGame.Mercenary.RedBoldAccent', 
        InvBalanceDefinition=None,
    )
  BalancedItems(2)=( 
        ItmPoolDefinition=ItemPoolDefinition'GD_CustomItemPools_MainGame.Siren.RedBoldAccent', 
        InvBalanceDefinition=None,
    )
  BalancedItems(3)=( 
        ItmPoolDefinition=ItemPoolDefinition'GD_CustomItemPools_MainGame.Soldier.RedBoldAccent', 
        InvBalanceDefinition=None,
    )
  BalancedItems(4)=( 
        ItmPoolDefinition=ItemPoolDefinition'GD_CustomItemPools_Lilac.Psycho.RedBoldAccent', 
        InvBalanceDefinition=None,
    )
  BalancedItems(5)=( 
        ItmPoolDefinition=ItemPoolDefinition'GD_CustomItemPools_tulip.Mechro.RedBoldAccent', 
        InvBalanceDefinition=None,
    )
```

Each of those sub-pools that it calls out to have a `BalancedItems` array itself, but with just a single item in it, which uses `InvBalanceDefinition` instead of `ItmPoolDefinition`.  For instance, `GD_CustomItemPools_MainGame.Assassin.RedBoldAccent` looks like this:

```
  BalancedItems(0)=( 
        ItmPoolDefinition=None, 
        InvBalanceDefinition=InventoryBalanceDefinition'GD_Assassin_Items_MainGame.BalanceDefs.Assassin_Skin_RedB', 
    )
```

So what UCP does in this "Skinpool Fixes" section, is to cut out the middleman and move the `InvBalanceDefinition`s up into the main `Rewards` pool.  Nothing ever calls those middle pools directly, so they become freed up for any mod to make use of.  The main Rewards pool above, for instance, ends up looking like this after all the hotfixes:

```
  BalancedItems(0)=( 
        ItmPoolDefinition=None,
        InvBalanceDefinition=InventoryBalanceDefinition'GD_Assassin_Items_MainGame.BalanceDefs.Assassin_Skin_RedB',
    )
  BalancedItems(1)=( 
        ItmPoolDefinition=None,
        InvBalanceDefinition=InventoryBalanceDefinition'GD_Mercenary_Items_MainGame.BalanceDefs.Mercenary_Skin_RedB',
    )
  BalancedItems(2)=( 
        ItmPoolDefinition=None,
        InvBalanceDefinition=InventoryBalanceDefinition'GD_Siren_Items_MainGame.BalanceDefs.Siren_Skin_RedB',
    )
  BalancedItems(3)=( 
        ItmPoolDefinition=None,
        InvBalanceDefinition=InventoryBalanceDefinition'GD_Soldier_Items_MainGame.BalanceDefs.Soldier_Skin_RedB',
    )
  BalancedItems(4)=( 
        ItmPoolDefinition=None,
        InvBalanceDefinition=InventoryBalanceDefinition'GD_Psycho_Items_Lilac.BalanceDefs.Psycho_Skin_RedB',
    )
  BalancedItems(5)=( 
        ItmPoolDefinition=None, 
        InvBalanceDefinition=InventoryBalanceDefinition'GD_Mechro_Items_Tulip.BalanceDefs.Mechro_Skin_RedB',
    )
```

So all six of those original pools, from `GD_CustomItemPools_MainGame.Assassin.RedBoldAccent` to `GD_CustomItemPools_tulip.Mechro.RedBoldAccent`, are now free for use.  There's even some registry pages here at the wiki where mod authors can claim skinpools for use in their mods: [[Custom Skin and Head Pool Registry]] and [[TPS Custom Skin and Head Pool Registry]].

# The problem with Challenge Rewards

In general, using those freed skinpools works great, and many folks might never notice any problems.  But it turns out that there's an unwanted side effect relating to how Borderlands hands out challenge rewards.  It turns out to be related to the `Probability` sections inside the main Rewards pools.  I abbreviated the dump up at the top, but the full dump for one of the items in the Rewards pool looks like this:

```
  BalancedItems(0)=( 
        ItmPoolDefinition=ItemPoolDefinition'GD_CustomItemPools_MainGame.Assassin.RedBoldAccent', 
        InvBalanceDefinition=None, 
        Probability=( 
            BaseValueConstant=1.000000, 
            BaseValueAttribute=None, 
            InitializationDefinition=AttributeInitializationDefinition'Transient.AttributeInitializationDefinition_10', 
            BaseValueScaleConstant=1.000000 
        ), 
        bDropOnDeath=True 
    )
```

The problem happens because of that `InitializationDefinition` attribute.  This is something which Borderlands dynamically assigns to the skinpools.  You can try changing the ID on these pools all you want, but the game will always silently overwrite your efforts with a new Transient ID.  If you dig into those objects a bit with `obj dump` on the console, you'll eventually find that they reference the character class that they're associated with.  For instance, if you dig into that one, you'll find this:

```
*** Property dump for object 'PlayerClassAttributeValueResolver Transient.AttributeInitializationDefinition_10:AttributeDefinition_21.PlayerClassAttributeValueResolver_10' ***
=== PlayerClassAttributeValueResolver properties === 
  PlayerClassId=PlayerClassIdentifierDefinition'GD_PlayerClassId.Assassin'
```

When giving out rewards for challenges, these Transient values end up resolving to `1` if they match the class you're currently playing, or `0` otherwise.  The upshot being that when you complete a challenge to the required level, and the challenge rewards you from the Rewards pool, the only item which can drop is the one which matches your character.  Nifty!

Well, not so nifty, because it turns out that actually *using* one of our freed skinpools ends up screwing up all these Transient attributes.  Sometimes, the wrong Transient IDs end up getting assigned to the wrong characters' skinpools.  So for instance if you're a Siren you might end up with a Gunzerker skin.  In other cases, there might end up being *no* skin which can drop for your given class.  Very frequently, this automatic Transient magic will even end up lopping off the very last entry in the Reward pool, which means that Mechromancers won't get any rewards at all!

The problem is somewhat contingent on the number of items you put in the reused skinpool, actually.  If you have only a single item in the pool, the master Reward pool will remain fine, but if you have more than one item, the Reward pool gets screwed up.  It's also worth noting that if you make use of more than one intermediate pool, more than one entry in the Rewards pool will get chopped off.  If you use all six, the Rewards pool will end up completely empty (assuming that each intermediat pool has more than one item in it).

## Example

The UCP 4.0 section `Add Captain Blades Midnight Star and Manly Man Shield to H3RL-E` makes use of the skinpool `GD_CustomItemPools_MainGame.Assassin.OrangeBoldAccent`, which happens to have originally been part of the challenge reward for killing enemies with grenades.  As with all Rewards pools, the order of characters inside its `BalancedItems` pool originally looks like this:

1. Assassin
2. Mercenary
3. Siren
4. Soldier
5. Psycho
6. Mechromancer

Once UCP adds some things to the `Assassin.OrangeBoldAccent` pool, however, the Reward pool ends up looking like this:

1. Assassin (but will drop if you're a Mercenary)
2. Mercenary (but will drop if you're a Siren)
3. Siren (but will drop if you're a Soldier)
4. Soldier (but will drop if you're a Psycho)
5. Psycho (but will drop if you're a Mechromancer)

Note the absence of a Mechromancer skin in there!  It got totally lopped off.  And all the other skins end up "offset" by one, so you don't actually get the skin which you should be getting.

# What To Do About It

Unfortunately, not much, apart from just not actually using skinpools.  Many methods of getting around this have been tried, but so far none have actually worked.  So long as there's only a single item in the used skinpool, no corruption happens to the main Reward pool, but obviously many use cases will require multiple items in a loot pool.  So if you want to completely avoid mucking up Reward pools, stick to one-item pools, or figure out another way to provide the drops you want.

In general, since most users at this point probably don't actually care about skin/head drops (they can easily just be hacked into your profile with editors, etc), it's probably not a problem worth spending much energy on, but it's worth keeping in mind if you want to keep side-effects to a minimum.

# Affected Reward Pools

A list of what skin/head pools are used in what circumstances can be found at the [[Borderlands 2 Skinpool Usage]] and [[Pre Sequel Skinpool Usage]] pages.  The "Challenge Reward Pools" and "Mission Reward Pools" sections are the ones which are perhaps most important, since those attempt to give the user an appropriate skin for the character in-use, and that gets broken by the behavior described here.  The other pools are still technically affected, though, on account of the truncation.

# Skinpools To Avoid in BL2

Or at least, you should avoid these if you're concerned about the possibility of interfering with challenge/mission reward drops.  As I said above, that seems to be the only side effect (that we're aware of, anyway) with using these skinpools.

* `GD_CustomItemPools_Flax.Assassin.FlaxPumpkinHeads`
* `GD_CustomItemPools_Flax.Mechro.FlaxPumpkinHeads`
* `GD_CustomItemPools_Flax.Mercenary.FlaxPumpkinHeads`
* `GD_CustomItemPools_Flax.Psycho.FlaxPumpkinHeads`
* `GD_CustomItemPools_Flax.Siren.FlaxPumpkinHeads`
* `GD_CustomItemPools_Flax.Soldier.FlaxPumpkinHeads`
* `GD_CustomItemPools_Lilac.Psycho.BanditEpic`
* `GD_CustomItemPools_Lilac.Psycho.BanditUncommon`
* `GD_CustomItemPools_Lilac.Psycho.BlueBold`
* `GD_CustomItemPools_Lilac.Psycho.BlueBoldAccent`
* `GD_CustomItemPools_Lilac.Psycho.BluePale`
* `GD_CustomItemPools_Lilac.Psycho.BluePattern`
* `GD_CustomItemPools_Lilac.Psycho.CyanBold`
* `GD_CustomItemPools_Lilac.Psycho.CyanPale`
* `GD_CustomItemPools_Lilac.Psycho.DahlEpic`
* `GD_CustomItemPools_Lilac.Psycho.Gray`
* `GD_CustomItemPools_Lilac.Psycho.GreenBold`
* `GD_CustomItemPools_Lilac.Psycho.GreenBoldAccent`
* `GD_CustomItemPools_Lilac.Psycho.GreenPale`
* `GD_CustomItemPools_Lilac.Psycho.GreenPattern`
* `GD_CustomItemPools_Lilac.Psycho.Head1`
* `GD_CustomItemPools_Lilac.Psycho.Head6`
* `GD_CustomItemPools_Lilac.Psycho.Head7`
* `GD_CustomItemPools_Lilac.Psycho.Head9`
* `GD_CustomItemPools_Lilac.Psycho.HyperionEpic`
* `GD_CustomItemPools_Lilac.Psycho.HyperionUncommon`
* `GD_CustomItemPools_Lilac.Psycho.JakobsEpic`
* `GD_CustomItemPools_Lilac.Psycho.JakobsUncommon`
* `GD_CustomItemPools_Lilac.Psycho.MaliwanEpic`
* `GD_CustomItemPools_Lilac.Psycho.MaliwanUncommon`
* `GD_CustomItemPools_Lilac.Psycho.OrangeBold`
* `GD_CustomItemPools_Lilac.Psycho.OrangeBoldAccent`
* `GD_CustomItemPools_Lilac.Psycho.OrangePale`
* `GD_CustomItemPools_Lilac.Psycho.OrchidHeads`
* `GD_CustomItemPools_Lilac.Psycho.PinkPandoracorn`
* `GD_CustomItemPools_Lilac.Psycho.PurpleBold`
* `GD_CustomItemPools_Lilac.Psycho.PurpleNinja`
* `GD_CustomItemPools_Lilac.Psycho.PurplePale`
* `GD_CustomItemPools_Lilac.Psycho.RedBold`
* `GD_CustomItemPools_Lilac.Psycho.RedBoldAccent`
* `GD_CustomItemPools_Lilac.Psycho.RedPale`
* `GD_CustomItemPools_Lilac.Psycho.SageHead`
* `GD_CustomItemPools_Lilac.Psycho.SageSkin`
* `GD_CustomItemPools_Lilac.Psycho.TedioreEpic`
* `GD_CustomItemPools_Lilac.Psycho.TorgueEpic`
* `GD_CustomItemPools_Lilac.Psycho.TorgueUncommon`
* `GD_CustomItemPools_Lilac.Psycho.VladofEpic`
* `GD_CustomItemPools_Lilac.Psycho.YellowBold`
* `GD_CustomItemPools_Lilac.Psycho.YellowBoldAccent`
* `GD_CustomItemPools_Lilac.Psycho.YellowPale`
* `GD_CustomItemPools_Lobelia.Assassin.LobeliaHead`
* `GD_CustomItemPools_Lobelia.Assassin.LobeliaSkin`
* `GD_CustomItemPools_Lobelia.Mechro.LobeliaHead`
* `GD_CustomItemPools_Lobelia.Mechro.LobeliaSkin`
* `GD_CustomItemPools_Lobelia.Mercenary.LobeliaHead`
* `GD_CustomItemPools_Lobelia.Mercenary.LobeliaSkin`
* `GD_CustomItemPools_Lobelia.Psycho.LobeliaHead`
* `GD_CustomItemPools_Lobelia.Psycho.LobeliaSkin`
* `GD_CustomItemPools_Lobelia.Siren.LobeliaHead`
* `GD_CustomItemPools_Lobelia.Siren.LobeliaSkin`
* `GD_CustomItemPools_Lobelia.Soldier.LobeliaHead`
* `GD_CustomItemPools_Lobelia.Soldier.LobeliaSkin`
* `GD_CustomItemPools_MainGame.Assassin.BanditEpic`
* `GD_CustomItemPools_MainGame.Assassin.BanditUncommon`
* `GD_CustomItemPools_MainGame.Assassin.BlueBold`
* `GD_CustomItemPools_MainGame.Assassin.BlueBoldAccent`
* `GD_CustomItemPools_MainGame.Assassin.BluePale`
* `GD_CustomItemPools_MainGame.Assassin.BluePattern`
* `GD_CustomItemPools_MainGame.Assassin.CyanBold`
* `GD_CustomItemPools_MainGame.Assassin.CyanPale`
* `GD_CustomItemPools_MainGame.Assassin.DahlEpic`
* `GD_CustomItemPools_MainGame.Assassin.Gray`
* `GD_CustomItemPools_MainGame.Assassin.GreenBold`
* `GD_CustomItemPools_MainGame.Assassin.GreenBoldAccent`
* `GD_CustomItemPools_MainGame.Assassin.GreenPale`
* `GD_CustomItemPools_MainGame.Assassin.GreenPattern`
* `GD_CustomItemPools_MainGame.Assassin.Head1`
* `GD_CustomItemPools_MainGame.Assassin.Head6`
* `GD_CustomItemPools_MainGame.Assassin.Head7`
* `GD_CustomItemPools_MainGame.Assassin.Head9`
* `GD_CustomItemPools_MainGame.Assassin.HyperionEpic`
* `GD_CustomItemPools_MainGame.Assassin.HyperionUncommon`
* `GD_CustomItemPools_MainGame.Assassin.JakobsEpic`
* `GD_CustomItemPools_MainGame.Assassin.JakobsUncommon`
* `GD_CustomItemPools_MainGame.Assassin.MaliwanEpic`
* `GD_CustomItemPools_MainGame.Assassin.MaliwanUncommon`
* `GD_CustomItemPools_MainGame.Assassin.OrangeBold`
* `GD_CustomItemPools_MainGame.Assassin.OrangeBoldAccent`
* `GD_CustomItemPools_MainGame.Assassin.OrangePale`
* `GD_CustomItemPools_MainGame.Assassin.PinkPandoracorn`
* `GD_CustomItemPools_MainGame.Assassin.PurpleBold`
* `GD_CustomItemPools_MainGame.Assassin.PurpleNinja`
* `GD_CustomItemPools_MainGame.Assassin.PurplePale`
* `GD_CustomItemPools_MainGame.Assassin.RedBold`
* `GD_CustomItemPools_MainGame.Assassin.RedBoldAccent`
* `GD_CustomItemPools_MainGame.Assassin.RedPale`
* `GD_CustomItemPools_MainGame.Assassin.TedioreEpic`
* `GD_CustomItemPools_MainGame.Assassin.TorgueEpic`
* `GD_CustomItemPools_MainGame.Assassin.TorgueUncommon`
* `GD_CustomItemPools_MainGame.Assassin.VladofEpic`
* `GD_CustomItemPools_MainGame.Assassin.YellowBold`
* `GD_CustomItemPools_MainGame.Assassin.YellowBoldAccent`
* `GD_CustomItemPools_MainGame.Assassin.YellowPale`
* `GD_CustomItemPools_MainGame.Mercenary.BanditEpic`
* `GD_CustomItemPools_MainGame.Mercenary.BanditUncommon`
* `GD_CustomItemPools_MainGame.Mercenary.BlueBold`
* `GD_CustomItemPools_MainGame.Mercenary.BlueBoldAccent`
* `GD_CustomItemPools_MainGame.Mercenary.BluePale`
* `GD_CustomItemPools_MainGame.Mercenary.BluePattern`
* `GD_CustomItemPools_MainGame.Mercenary.CyanBold`
* `GD_CustomItemPools_MainGame.Mercenary.CyanPale`
* `GD_CustomItemPools_MainGame.Mercenary.DahlEpic`
* `GD_CustomItemPools_MainGame.Mercenary.Gray`
* `GD_CustomItemPools_MainGame.Mercenary.GreenBold`
* `GD_CustomItemPools_MainGame.Mercenary.GreenBoldAccent`
* `GD_CustomItemPools_MainGame.Mercenary.GreenPale`
* `GD_CustomItemPools_MainGame.Mercenary.GreenPattern`
* `GD_CustomItemPools_MainGame.Mercenary.Head1`
* `GD_CustomItemPools_MainGame.Mercenary.Head6`
* `GD_CustomItemPools_MainGame.Mercenary.Head7`
* `GD_CustomItemPools_MainGame.Mercenary.Head9`
* `GD_CustomItemPools_MainGame.Mercenary.HyperionEpic`
* `GD_CustomItemPools_MainGame.Mercenary.HyperionUncommon`
* `GD_CustomItemPools_MainGame.Mercenary.JakobsEpic`
* `GD_CustomItemPools_MainGame.Mercenary.JakobsUncommon`
* `GD_CustomItemPools_MainGame.Mercenary.MaliwanEpic`
* `GD_CustomItemPools_MainGame.Mercenary.MaliwanUncommon`
* `GD_CustomItemPools_MainGame.Mercenary.OrangeBold`
* `GD_CustomItemPools_MainGame.Mercenary.OrangeBoldAccent`
* `GD_CustomItemPools_MainGame.Mercenary.OrangePale`
* `GD_CustomItemPools_MainGame.Mercenary.PinkPandoracorn`
* `GD_CustomItemPools_MainGame.Mercenary.PurpleBold`
* `GD_CustomItemPools_MainGame.Mercenary.PurpleNinja`
* `GD_CustomItemPools_MainGame.Mercenary.PurplePale`
* `GD_CustomItemPools_MainGame.Mercenary.RedBold`
* `GD_CustomItemPools_MainGame.Mercenary.RedBoldAccent`
* `GD_CustomItemPools_MainGame.Mercenary.RedPale`
* `GD_CustomItemPools_MainGame.Mercenary.TedioreEpic`
* `GD_CustomItemPools_MainGame.Mercenary.TorgueEpic`
* `GD_CustomItemPools_MainGame.Mercenary.TorgueUncommon`
* `GD_CustomItemPools_MainGame.Mercenary.VladofEpic`
* `GD_CustomItemPools_MainGame.Mercenary.YellowBold`
* `GD_CustomItemPools_MainGame.Mercenary.YellowBoldAccent`
* `GD_CustomItemPools_MainGame.Mercenary.YellowPale`
* `GD_CustomItemPools_MainGame.Siren.BanditEpic`
* `GD_CustomItemPools_MainGame.Siren.BanditUncommon`
* `GD_CustomItemPools_MainGame.Siren.BlueBold`
* `GD_CustomItemPools_MainGame.Siren.BlueBoldAccent`
* `GD_CustomItemPools_MainGame.Siren.BluePale`
* `GD_CustomItemPools_MainGame.Siren.BluePattern`
* `GD_CustomItemPools_MainGame.Siren.CyanBold`
* `GD_CustomItemPools_MainGame.Siren.CyanPale`
* `GD_CustomItemPools_MainGame.Siren.DahlEpic`
* `GD_CustomItemPools_MainGame.Siren.Gray`
* `GD_CustomItemPools_MainGame.Siren.GreenBold`
* `GD_CustomItemPools_MainGame.Siren.GreenBoldAccent`
* `GD_CustomItemPools_MainGame.Siren.GreenPale`
* `GD_CustomItemPools_MainGame.Siren.GreenPattern`
* `GD_CustomItemPools_MainGame.Siren.Head1`
* `GD_CustomItemPools_MainGame.Siren.Head6`
* `GD_CustomItemPools_MainGame.Siren.Head7`
* `GD_CustomItemPools_MainGame.Siren.Head9`
* `GD_CustomItemPools_MainGame.Siren.HyperionEpic`
* `GD_CustomItemPools_MainGame.Siren.HyperionUncommon`
* `GD_CustomItemPools_MainGame.Siren.JakobsEpic`
* `GD_CustomItemPools_MainGame.Siren.JakobsUncommon`
* `GD_CustomItemPools_MainGame.Siren.MaliwanEpic`
* `GD_CustomItemPools_MainGame.Siren.MaliwanUncommon`
* `GD_CustomItemPools_MainGame.Siren.OrangeBold`
* `GD_CustomItemPools_MainGame.Siren.OrangeBoldAccent`
* `GD_CustomItemPools_MainGame.Siren.OrangePale`
* `GD_CustomItemPools_MainGame.Siren.PinkPandoracorn`
* `GD_CustomItemPools_MainGame.Siren.PurpleBold`
* `GD_CustomItemPools_MainGame.Siren.PurpleNinja`
* `GD_CustomItemPools_MainGame.Siren.PurplePale`
* `GD_CustomItemPools_MainGame.Siren.RedBold`
* `GD_CustomItemPools_MainGame.Siren.RedBoldAccent`
* `GD_CustomItemPools_MainGame.Siren.RedPale`
* `GD_CustomItemPools_MainGame.Siren.TedioreEpic`
* `GD_CustomItemPools_MainGame.Siren.TorgueEpic`
* `GD_CustomItemPools_MainGame.Siren.TorgueUncommon`
* `GD_CustomItemPools_MainGame.Siren.VladofEpic`
* `GD_CustomItemPools_MainGame.Siren.YellowBold`
* `GD_CustomItemPools_MainGame.Siren.YellowBoldAccent`
* `GD_CustomItemPools_MainGame.Siren.YellowPale`
* `GD_CustomItemPools_MainGame.Soldier.BanditEpic`
* `GD_CustomItemPools_MainGame.Soldier.BanditUncommon`
* `GD_CustomItemPools_MainGame.Soldier.BlueBold`
* `GD_CustomItemPools_MainGame.Soldier.BlueBoldAccent`
* `GD_CustomItemPools_MainGame.Soldier.BluePale`
* `GD_CustomItemPools_MainGame.Soldier.BluePattern`
* `GD_CustomItemPools_MainGame.Soldier.CyanBold`
* `GD_CustomItemPools_MainGame.Soldier.CyanPale`
* `GD_CustomItemPools_MainGame.Soldier.DahlEpic`
* `GD_CustomItemPools_MainGame.Soldier.Gray`
* `GD_CustomItemPools_MainGame.Soldier.GreenBold`
* `GD_CustomItemPools_MainGame.Soldier.GreenBoldAccent`
* `GD_CustomItemPools_MainGame.Soldier.GreenPale`
* `GD_CustomItemPools_MainGame.Soldier.GreenPattern`
* `GD_CustomItemPools_MainGame.Soldier.Head1`
* `GD_CustomItemPools_MainGame.Soldier.Head6`
* `GD_CustomItemPools_MainGame.Soldier.Head7`
* `GD_CustomItemPools_MainGame.Soldier.Head9`
* `GD_CustomItemPools_MainGame.Soldier.HyperionEpic`
* `GD_CustomItemPools_MainGame.Soldier.HyperionUncommon`
* `GD_CustomItemPools_MainGame.Soldier.JakobsEpic`
* `GD_CustomItemPools_MainGame.Soldier.JakobsUncommon`
* `GD_CustomItemPools_MainGame.Soldier.MaliwanEpic`
* `GD_CustomItemPools_MainGame.Soldier.MaliwanUncommon`
* `GD_CustomItemPools_MainGame.Soldier.OrangeBold`
* `GD_CustomItemPools_MainGame.Soldier.OrangeBoldAccent`
* `GD_CustomItemPools_MainGame.Soldier.OrangePale`
* `GD_CustomItemPools_MainGame.Soldier.PinkPandoracorn`
* `GD_CustomItemPools_MainGame.Soldier.PurpleBold`
* `GD_CustomItemPools_MainGame.Soldier.PurpleNinja`
* `GD_CustomItemPools_MainGame.Soldier.PurplePale`
* `GD_CustomItemPools_MainGame.Soldier.RedBold`
* `GD_CustomItemPools_MainGame.Soldier.RedBoldAccent`
* `GD_CustomItemPools_MainGame.Soldier.RedPale`
* `GD_CustomItemPools_MainGame.Soldier.TedioreEpic`
* `GD_CustomItemPools_MainGame.Soldier.TorgueEpic`
* `GD_CustomItemPools_MainGame.Soldier.TorgueUncommon`
* `GD_CustomItemPools_MainGame.Soldier.VladofEpic`
* `GD_CustomItemPools_MainGame.Soldier.YellowBold`
* `GD_CustomItemPools_MainGame.Soldier.YellowBoldAccent`
* `GD_CustomItemPools_MainGame.Soldier.YellowPale`
* `GD_CustomItemPools_Orchid.Assassin.OrchidHeads`
* `GD_CustomItemPools_Orchid.Mechro.OrchidHeads`
* `GD_CustomItemPools_Orchid.Mercenary.OrchidHeads`
* `GD_CustomItemPools_Orchid.Siren.OrchidHeads`
* `GD_CustomItemPools_Orchid.Soldier.OrchidHeads`
* `GD_CustomItemPools_Sage.Assassin.SageHead`
* `GD_CustomItemPools_Sage.Assassin.SageSkin`
* `GD_CustomItemPools_Sage.Mechro.SageHead`
* `GD_CustomItemPools_Sage.Mechro.SageSkin`
* `GD_CustomItemPools_Sage.Mercenary.SageHead`
* `GD_CustomItemPools_Sage.Mercenary.SageSkin`
* `GD_CustomItemPools_Sage.Siren.SageHead`
* `GD_CustomItemPools_Sage.Siren.SageSkin`
* `GD_CustomItemPools_Sage.Soldier.SageHead`
* `GD_CustomItemPools_Sage.Soldier.SageSkin`
* `GD_CustomItemPools_allium.Assassin.AlliumTGHeads`
* `GD_CustomItemPools_allium.Assassin.AlliumXmasHeads`
* `GD_CustomItemPools_allium.Mechro.AlliumTGHeads`
* `GD_CustomItemPools_allium.Mechro.AlliumXmasHeads`
* `GD_CustomItemPools_allium.Mercenary.AlliumTGHeads`
* `GD_CustomItemPools_allium.Mercenary.AlliumXmasHeads`
* `GD_CustomItemPools_allium.Psycho.AlliumTGHeads`
* `GD_CustomItemPools_allium.Psycho.AlliumXmasHeads`
* `GD_CustomItemPools_allium.Siren.AlliumTGHeads`
* `GD_CustomItemPools_allium.Siren.AlliumXmasHeads`
* `GD_CustomItemPools_allium.Soldier.AlliumTGHeads`
* `GD_CustomItemPools_allium.Soldier.AlliumXmasHeads`
* `GD_CustomItemPools_nasturtium.Assassin.NasturtiumEasterHeads`
* `GD_CustomItemPools_nasturtium.Assassin.NasturtiumVdayHeads`
* `GD_CustomItemPools_nasturtium.Mechro.NasturtiumEasterHeads`
* `GD_CustomItemPools_nasturtium.Mechro.NasturtiumVdayHeads`
* `GD_CustomItemPools_nasturtium.Mercenary.NasturtiumEasterHeads`
* `GD_CustomItemPools_nasturtium.Mercenary.NasturtiumVdayHeads`
* `GD_CustomItemPools_nasturtium.Psycho.NasturtiumEasterHeads`
* `GD_CustomItemPools_nasturtium.Psycho.NasturtiumVdayHeads`
* `GD_CustomItemPools_nasturtium.Siren.NasturtiumEasterHeads`
* `GD_CustomItemPools_nasturtium.Siren.NasturtiumVdayHeads`
* `GD_CustomItemPools_nasturtium.Soldier.NasturtiumEasterHeads`
* `GD_CustomItemPools_nasturtium.Soldier.NasturtiumVdayHeads`
* `GD_CustomItemPools_tulip.Mechro.BanditEpic`
* `GD_CustomItemPools_tulip.Mechro.BanditUncommon`
* `GD_CustomItemPools_tulip.Mechro.BlueBold`
* `GD_CustomItemPools_tulip.Mechro.BlueBoldAccent`
* `GD_CustomItemPools_tulip.Mechro.BluePale`
* `GD_CustomItemPools_tulip.Mechro.BluePattern`
* `GD_CustomItemPools_tulip.Mechro.CyanBold`
* `GD_CustomItemPools_tulip.Mechro.CyanPale`
* `GD_CustomItemPools_tulip.Mechro.DahlEpic`
* `GD_CustomItemPools_tulip.Mechro.Gray`
* `GD_CustomItemPools_tulip.Mechro.GreenBold`
* `GD_CustomItemPools_tulip.Mechro.GreenBoldAccent`
* `GD_CustomItemPools_tulip.Mechro.GreenPale`
* `GD_CustomItemPools_tulip.Mechro.GreenPattern`
* `GD_CustomItemPools_tulip.Mechro.Head1`
* `GD_CustomItemPools_tulip.Mechro.Head6`
* `GD_CustomItemPools_tulip.Mechro.Head7`
* `GD_CustomItemPools_tulip.Mechro.Head9`
* `GD_CustomItemPools_tulip.Mechro.HyperionEpic`
* `GD_CustomItemPools_tulip.Mechro.HyperionUncommon`
* `GD_CustomItemPools_tulip.Mechro.JakobsEpic`
* `GD_CustomItemPools_tulip.Mechro.JakobsUncommon`
* `GD_CustomItemPools_tulip.Mechro.MaliwanEpic`
* `GD_CustomItemPools_tulip.Mechro.MaliwanUncommon`
* `GD_CustomItemPools_tulip.Mechro.OrangeBold`
* `GD_CustomItemPools_tulip.Mechro.OrangeBoldAccent`
* `GD_CustomItemPools_tulip.Mechro.OrangePale`
* `GD_CustomItemPools_tulip.Mechro.PinkPandoracorn`
* `GD_CustomItemPools_tulip.Mechro.PurpleBold`
* `GD_CustomItemPools_tulip.Mechro.PurpleNinja`
* `GD_CustomItemPools_tulip.Mechro.PurplePale`
* `GD_CustomItemPools_tulip.Mechro.RedBold`
* `GD_CustomItemPools_tulip.Mechro.RedBoldAccent`
* `GD_CustomItemPools_tulip.Mechro.RedPale`
* `GD_CustomItemPools_tulip.Mechro.TedioreEpic`
* `GD_CustomItemPools_tulip.Mechro.TorgueEpic`
* `GD_CustomItemPools_tulip.Mechro.TorgueUncommon`
* `GD_CustomItemPools_tulip.Mechro.VladofEpic`
* `GD_CustomItemPools_tulip.Mechro.YellowBold`
* `GD_CustomItemPools_tulip.Mechro.YellowBoldAccent`
* `GD_CustomItemPools_tulip.Mechro.YellowPale`

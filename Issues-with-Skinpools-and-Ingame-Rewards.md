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

# Skinpools To Avoid

The skinpool lists on both the [[Custom Skin and Head Pool Registry]] and [[TPS Custom Skin and Head Pool Registry]] pages have little **(C)** and **(M)** identifiers next to the skinpool name, to let you know which ones are used for challenge rewards and which ones are used for mission rewards.  If you're going to be putting more than one item into a skinpool, you'd probably want to avoid using those, because they can screw up those rewards.  At that point, it's pretty much just using the relevant [[Borderlands 2 Skinpool Usage]] or [[Pre Sequel Skinpool Usage]] pages to decide which of the drops you'd be okay interfering with.

Most of what's in this page isn't something that you actually need to know about when writing mods (and it's entirely extraneous if you're only *using* mods), but it may be of interest to folks who want to know how mod files work, and how hotfixes interact with "regular" commands, etc.

# Set versus Hotfix

This is well-covered elsewhere, but it may be worth reiterating here.  There are two kinds of statement which make up Borderlands mods: `set` statements, and hotfixes.

## "set" statements

`set` statements are the most basic and easy-to-understand of the modding statements.  They take an object name, a property name, and a new value to set that property to.  For instance, the following statement in a mod file would set the game to the four-player difficulty scaling:

    set WillowCoopGameInfo NumPlayers 4

The object name is `WillowCoopGameInfo`, the property name is `NumPlayers`, and the new value is `4`.

These statements, while simple, have a couple of drawbacks:

1. They can only modify objects which are available from the main menu of the game.  If you can't do an `obj dump <objectname>` from the main menu and see the data you want to change, a `set` statement will not work, and you'll have to use a hotfix instead.
2. They can also only modify an *entire* property.  For the above example, the property was only a single number so it hardly matters, but some properties are gigantic.  If you want to change the main enemy loot drop pool, for instance (`GD_Itempools.GeneralItemPools.Pool_GunsAndGear`), you'll be looking at a statement whose value approaches 4000 characters long.  If you're only looking to modify a small part of that property, such as one of the probability weights, using a hotfix may be simpler.

## Hotfixes

As covered elsewhere, hotfixes come in three flavors: Patch, OnDemand, and Level.  "OnDemand" hotfixes get applied when a specific class gets loaded, are usually used to edit character information.  "Level" hotfixes get applied when a level is loaded.  "Patch" hotfixes are pretty much never used by mods, and are only really seen in official Gearbox patches.

Taken from [the Hotfix tutorial](https://github.com/BLCM/BLCMods/wiki/Tutorial:-Hotfix-Data), the data portion of a hotfix looks like so:

    Patch:
    "<object>,<path>,<old_value>,<value>"

    On Demand:
    "<package>,<object>,<path>,<old_value>,<value>"

    Level:
    "<level>,<object>,<path>,<old_value>,<value>"

For OnDemand and Level hotfixes, the "`package`" and "`level`" values are optional, and on all of them the "`old_value`" values are optional.

So our above `set` example could be written with a Patch hotfix like so:

    WillowCoopGameInfo,NumPlayers,,4

Or a Level hotfix like so:

    ,WillowCoopGameInfo,NumPlayers,,4

One of the advantages of a hotfix is that we can modify a single specific part of a property rather than redefining the whole thing.  Using `GD_Itempools.GeneralItemPools.Pool_GunsAndGear` as an example, if we wanted to double the weight of weapon drops in that pool, we could use this Level hotfix *(the default value we're changing is `1`)*:

    ,GD_Itempools.GeneralItemPools.Pool_GunsAndGear,BalancedItems[0].Probability.BaseValueScaleConstant,,2

# What Borderlands Sees



Most of what's in this page isn't something that you actually need to know about when writing mods (and it's entirely extraneous if you're only *using* mods), but it may be of interest to folks who want to know how mod files work, and how hotfixes interact with "regular" commands, etc.

# Set versus Hotfix

This is well-covered elsewhere, but it may be worth reiterating here.  There are two kinds of statement which make up Borderlands mods: `set` statements, and Hotfixes.

`set` statements are the most basic and easy-to-understand of the modding statements.  They take an object name, a property name, and a new value to set that property to.  For instance, the following statement in a mod file would set the game to the four-player difficulty scaling:

    set WillowCoopGameInfo NumPlayers 4

The object name is `WillowCoopGameInfo`, the property name is `NumPlayers`, and the new value is `4`.

These statements, while simple, have a couple of drawbacks:

1. They can only modify objects which are available from the main menu of the game.  If you can't do an `obj dump <objectname>` from the main menu and see the data you want to change, a `set` statement will not work, and you'll have to use a hotfix instead.
2. They can also only modify an *entire* property.  For the above example, the property was only a single number so it hardly matters, but some properties are gigantic.  If you want to change the main enemy loot drop pool, for instance (`GD_Itempools.GeneralItemPools.Pool_GunsAndGear`), you'll be looking at a statement whose value approaches 4000 characters long.  If you're only looking to modify a small part of that property, such as one of the probability weights, using a hotfix may be simpler.

# What Borderlands Sees



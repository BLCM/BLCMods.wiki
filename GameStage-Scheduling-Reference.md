There are a set of constants defined in Borderlands, with names like `GD_Itempools.Scheduling.GameStage_02`.  These are used by the game to restrict what loot is available at what levels, which is how you only have pistols at the beginning of the game, etc.  The number at the end of the object (ie: the `02` in `GameStage_02`) matches the level that the constant matches, so gear which has a `MinGameStageRequirement` of `GD_Itempools.Scheduling.GameStage_15` will only be available in levels whose Game Stage is at least 15.

The actual constants can be tweaked by modding, however.  UCP, for instance, sets the `02`, `03`, and `07` levels to `1`, which allows all weapon types (minus launchers), grenades, and Eridium right from the start of the game.

It's worth noting that these mostly just unlock weapon/item types and rarities, but are *not* used to determine when things like weapon accessories and elements are unlocked - those are basically hardcoded in each item/weapon's parts list.  This applies to class mods, grenade mod delivery systems, grenade mod payloads, when rocket+grenade ammo can show up in vending machine's, etc.  Apocalyptech's [BL2 Early Bloomer](https://github.com/BLCM/BLCMods/tree/master/Borderlands%202%20mods/Apocalyptech/BL2%20Early%20Bloomer) and [TPS Early Bloomer](https://github.com/BLCM/BLCMods/tree/master/Pre%20Sequel%20Mods/Apocalyptech/TPS%20Early%20Bloomer) mods unlock basically everything from the beginning of the game, so see those for reference, if you're curious where everything else is.

# BL2 GameStage Scheduling Reference

GameStage | Unlocks
--- | ---
`02` | <ul><li>White and Green Pistols</li><li>Dice Chest "low" pistol rewards</li></ul>
`03` | <ul><li>White and Green Standard Shields *(shields might not actually unlock until `04`)*</li><li>some skin rewards</li></ul>
`04` | Main Standard shields pool
`05` | <ul><li>White and Green Shotguns + ARs</li><li>Spell Grenades</li><li>the other Dice Chest rewards</li><li>Gwen's Head</li></ul>
`06` | Grenade ammo
`07` | <ul><li>All weapon (minus launchers), standard shield, and grenade rarities</li><li>Eridium</li><li>Seraph Crystals</li></ul>
`08` | Turtle and Spike shields (all rarities)
`09` | *(nothing)*
`10` | <ul><li>Nova Shields (all rarities) *(Nova shields might not actually unlock until `12`)*</li><li>Rocket Launchers (all rarities)</li></ul>
`11` | *(nothing)*
`12` | <ul><li>Corrosive, Explosive, Fire, and Shock Nova Shields (all rarities)</li><li>Maylay Shields (all rarities)</li></ul>
`13` | Booster Shields (all rarities)
`14` | <ul><li>Absorb Shields (all rarities)</li><li>main Relic pool *(Relics might not actually unlock until `15`)*</li></ul>
`15` | <ul><li>Relics (all rarities)</li><li>Amp Shields (all rarities)</li></ul>
`16` | Adaptive Shields (all rarities)
`17` | *(nothing)*
`18` | *(nothing)*
`19` | *(nothing)*
`20` | *(nothing)*
`21` | *(nothing)*
`22` | *(nothing)*
`23` | *(nothing)*
`24` | Used to determine whether story missions give Backpack SDU rewards

# TPS GameStage Scheduling Reference

GameStage | Unlocks
--- | ---
`02` | White and Green Pistols
`03` | <ul><li>White and Green ARs</li><li>White and Green Standard Shields *(shields might not unlock until `04`)*</li></ul>
`04` | <ul><li>White OzKits</li><li>main Shield Pool</li></ul>
`05` | <ul><li>White and Green Shotguns, Snipers, and Grenade Mods</li><li>main Lasers pool</li><li>Gwen's Head</li><li>Moonstone *(lasers might not drop until `06`)*</li></ul>
`06` | <ul><li>Green OzKits</li><li>main Grinder pool *(grinder may not be active until `07`)*</li><li>Blue weapons (minus launchers, including SMGs *(note that white+green SMGs cannot drop at this point)*)</li><li>Shift weapons (Boomacorn, Jack-O-Cannon, The Machine, Ol'Painful, Contraband Sky Rocket)</li></ul>
`07` | <ul><li>Grinder</li><li>Blue and higher grenade mods, standard shields, and weapons (minus launchers and SMGs)</li><li>Glitch weapons</li><li>Many other Claptastic Voyage pools</li></ul>
`08` | <ul><li>SMGs (all rarities)</li><li>Blue OzKits</li><li>Spike and Turtle shields (all rarities)</li></ul>
`09` | *(nothing)*
`10` | <ul><li>Launchers (all rarities)</li><li>Nova Shields (all rarities)</li><li>Some DLC Grinder Recipes</li></ul>
`11` | *(nothing)*
`12` | <ul><li>Purple OzKits</li><li>Maylay Shields (all rarities)</li><li>Ice, Corrosive, Shock, Fire, and Explosive Nova Shields (all rarities)</li></ul>
`13` | Booster Shields (all rarities)
`14` | Absorb Shields (all rarities)
`15` | Amp Shields (all rarities)
`16` | <ul><li>Adaptive Shields (all rarities)</li><li>New-style Hyperion Weapons (all rarities)</li></ul>
`17` | *(nothing)*
`18` | Legendary OzKits
`19` | *(nothing)*
`20` | *(nothing)*
`21` | *(nothing)*
`22` | *(nothing)*
`23` | *(nothing)*
`24` | Used to determine whether story missions give Backpack SDU rewards

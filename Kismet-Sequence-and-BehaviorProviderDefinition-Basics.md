Kismet Sequences and BehaviorProviderDefinition (BPD) objects serve some pretty similar purposes.  Together, they form the backbone of nearly all dynamic and complex activity in Borderlands.  Editing either of them will tend to be a bit more complex than doing other modding type activity, since insead of just changing data values, or lists of data values, you're going to be updating actual logic which the game engine uses to control the game flow.  Editing BPDs and Kismets is about as close as you can get in Borderlands 2/TPS modding to doing something like real game code.

* [Tools](#tools)
* [Kismet Sequences](#kismet-sequences)
* [BehaviorProviderDefinitions (BPDs)](#behaviorproviderdefinitions-bpds)

# Tools

The best tool at the moment for visualizing what both Kismets and BPDs look like is [Apocalyptech's BPD/Kismet Grapher](http://apocalyptech.com/games/bl-bpd/) ([sourcecode at github](https://github.com/apocalyptech/borderlands-bpd)).  In its simplest form, just visit the page, plug in the variable name that you want to investigate, and see what comes up.  For browsing through the object data itself, [[BLCMM|Borderlands Community Mod Manager]]'s Object Explorer is, of course, the usual first stop.  Apocalyptech's [FT/BLCMM Explorer Project](https://github.com/apocalyptech/ft-explorer) is pretty useful too, since it provides a simple tree-based view into the data.

# Kismet Sequences

Kismet sequences are generally attached to level definitions themselves, and serve as a backbone for behavior throughout the level as a whole, and will often be involved in mission flow as well.  They control things like cutscene playback, elements like the floor masher puzzle in Lair of Infinite Agony, and a variety of other things.

The term "Kismet" won't actually show up much (if at all) when browsing through Borderlands objects - the name comes from the terms that are used inside the Unreal UDK, which Borderlands developers use to create the game in the first place.  The [documentation for Unreal's Kismet Editor](https://api.unrealengine.com/udk/Three/KismetUserGuide.html) is a good read, just so you know the general kinds of things which Kismet Sequences will be used for, and to get a feel for how this all looks to actual developers.

The main `Sequence` objects which define a whole Kismet Sequence will be found at objects such as `
Glacial_Dynamic.TheWorld:PersistentLevel.Main_Sequence`, which defines the sequences for Windshear Waste.  In FT/BLCMM Explorer, the tree starts out looking like this:

![Kismet Sequence in FT/BLCMM Explorer](https://raw.githubusercontent.com/BLCM/BLCMods/master/wikiresources/kismetbpd/kismet_tree.png)

As you can see, there's at least a few subsequences in there as well: `ClaptrapIntro`, `Defend1_LeavingScared`, etc.  The majority of the objects which you can find underneath the main sequence objects will have some common identifiers in the object name, like `SeqAct` (Sequence Action), `SeqEvent` (Sequence Event), and `SeqVar` (Sequence Variable).

# BehaviorProviderDefinitions (BPDs)
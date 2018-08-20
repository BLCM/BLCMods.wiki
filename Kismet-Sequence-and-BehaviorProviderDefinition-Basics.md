Kismet Sequences and BehaviorProviderDefinition (BPD) objects serve some pretty similar purposes.  Together, they form the backbone of nearly all dynamic and complex activity in Borderlands.  Editing either of them will tend to be a bit more complex than doing other modding type activity, since insead of just changing data values, or lists of data values, you're going to be updating actual logic which the game engine uses to control the game flow.  Editing BPDs and Kismets is about as close as you can get in Borderlands 2/TPS modding to doing something like real game code.

* [Tools](#tools)
* [Kismet Sequences](#kismet-sequences)
* [BehaviorProviderDefinitions (BPDs)](#behaviorproviderdefinitions-bpds)

# Tools

The best tool at the moment for visualizing what both Kismets and BPDs look like is [Apocalyptech's BPD/Kismet Grapher](http://apocalyptech.com/games/bl-bpd/) ([sourcecode at github](https://github.com/apocalyptech/borderlands-bpd)).  In its simplest form, just visit the page, plug in the variable name that you want to investigate, and see what comes up.  For browsing through the object data itself, [[BLCMM|Borderlands Community Mod Manager]]'s Object Explorer is, of course, the usual first stop.  Apocalyptech's [FT/BLCMM Explorer Project](https://github.com/apocalyptech/ft-explorer) is pretty useful too, since it provides a simple tree-based view into the data.

# Kismet Sequences

Kismet sequences are attached to level definitions themselves, and serve as a backbone for behavior throughout the level as a whole, and will often be involved in mission flow as well.  They control things like cutscene playback, elements like the floor masher puzzle in Lair of Infinite Agony, and a variety of other things.

The term "Kismet" won't actually show up much (if at all) when browsing through Borderlands objects - the name comes from the terms that are used inside the Unreal UDK, which Borderlands developers use to create the game in the first place.  The [documentation for Unreal's Kismet Editor](https://api.unrealengine.com/udk/Three/KismetUserGuide.html) is a good read, just so you know the general kinds of things which Kismet Sequences will be used for, and to get a feel for how this all looks to actual developers.

The main `Sequence` objects which define a whole Kismet Sequence will be found at objects such as `
Glacial_Dynamic.TheWorld:PersistentLevel.Main_Sequence`, which defines the sequences for Windshear Waste.  In FT/BLCMM Explorer, the tree starts out looking like this:

![Kismet Sequence in FT/BLCMM Explorer](https://raw.githubusercontent.com/BLCM/BLCMods/master/wikiresources/kismetbpd/kismet_tree.png)

As you can see, there's at least a few subsequences in there as well: `ClaptrapIntro`, `Defend1_LeavingScared`, etc.  The majority of the objects which you can find underneath the main sequence objects will have some common identifiers in the object name, like `SeqAct` (Sequence Action), `SeqEvent` (Sequence Event), and `SeqVar` (Sequence Variable).

Going into actual Kismet Sequence editing is a topic for another wiki page at a future date, but fortunately editing Kismets isn't too bad so long as you have an idea of the flow of the sequence.  The [BPD/Kismet Grapher](http://apocalyptech.com/games/bl-bpd/) mentioned above is the best resource for that at the moment.  Each sequence object inside the sequence (generally `SeqAct` or `SeqEvent`) contains an `OutputLinks` array which defines which sequence objects are called after this one.  Sometimes the object in question may choose to do one or the other based on some conditions (or something), but the graphs should hopefully give a pretty good feel for what's going on there.  There's also a `VariableLinks` array to define which variables are being looked at/acted on, and `InputLinks` and `EventLinks` arrays which control other aspects of the object.

When graphing a Kismet Sequence through the grapher, you can either start with a specific sequence object (such as `Glacial_Dynamic.TheWorld:PersistentLevel.Main_Sequence.ClaptrapIntro.SeqEvent_Console_0`), or you can plug in the master sequence object name itself, to get a graph which includes all connected elements.  Note that graphing a whole sequence can result in some prodigiously huge graphs, so once you've found what you're looking for, you may want to go back and just graph from the relevant starting point.  There will be many unconnected graphs inside the main graph.

# BehaviorProviderDefinitions (BPDs)

BPDs, in contrast to Kismet Sequences, are attached to specfic objects within the game, such as containers, enemies, NPCs, gun barrels, projectiles, and are used to define more nebulous behaviors such as your characters' action skills.  A [[BPD Classroom]] page exists to go into some detail on decoding and editing BPDs, though some basics will be covered here as well.

Editing BPDs is more complex than editing Kismet Sequences, because all of the code-like flow happens inside a *single* object, instead of spread out over dozens (or even hundreds) of separate sequence objects.  The data inside a BPD is packed up inside a bunch of different nested arrays, with some fairly nonobvious methods for linking everything together.  To make matters worse, there are some elements of BPD objects which are automatically overwritten by the engine, if you try to edit them, so some parts of BPD structures can't even be edited.  (Or at least, nobody has figured out a way to prevent the overwriting yet.)  The BPD Classroom link does a good job of going through all of those details.

In the end, though, BPD graphs ends up looking a lot like a Kismet Sequence would.  The BPD/Kismet Grapher linked above is the best way to get a feel for how a particular BPD is working.  The grapher includes a *lot* more seemingly-cryptic information in each of the nodes, because modders looking to edit BPDs will need to know a lot of internal indexes and the like in order to successfully make edits.
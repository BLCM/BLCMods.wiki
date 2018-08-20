Kismet Sequences and BehaviorProviderDefinition (BPD) objects serve some pretty similar purposes.  Together, they form the backbone of nearly all dynamic and complex activity in Borderlands.  Editing either of them will tend to be a bit more complex than doing other modding type activity, since insead of just changing data values, or lists of data values, you're going to be updating actual logic which the game engine uses to control the game flow.  Editing BPDs and Kismets is about as close as you can get in Borderlands 2/TPS modding to doing something like real game code.

* [Tools](#tools)
* [Kismet Sequences](#kismet-sequences)
* [BehaviorProviderDefinitions (BPDs)](#behaviorproviderdefinitions-bpds)

# Tools

The best tool at the moment for visualizing what both Kismets and BPDs look like is [Apocalyptech's BPD/Kismet Grapher](http://apocalyptech.com/games/bl-bpd/) ([sourcecode at github](https://github.com/apocalyptech/borderlands-bpd)).  In its simplest form, just visit the page, plug in the variable name that you want to investigate, and see what comes up.  For browsing through the object data itself, [[BLCMM|Borderlands Community Mod Manager]]'s Object Explorer is, of course, the usual first stop.  Apocalyptech's [FT/BLCMM Explorer Project](https://github.com/apocalyptech/ft-explorer) is pretty useful too, since it provides a simple tree-based view into the data.

# Kismet Sequences

Kismet sequences are generally attached to level definitions themselves, and serve as a backbone for behavior throughout the level as a whole, and will often be involved in mission flow as well.  The term "Kismet" won't actually show up much (if at all) when browsing through Borderlands objects.

# BehaviorProviderDefinitions (BPDs)
# BLCMods Wiki

> *sniff sniff...* Smells like... an off-worlder. How are you liking our wiki, anyways?

***the wiki is ~~always~~ under heavy development, if you have any knowledge to share, please do so***

This wiki attempts to serve as a central documentation point for dealing with Borderlands
modding, specifically for Borderlands 2, The Pre-Sequel, Borderlands 3, and Tiny Tina's
Wonderlands.  (For BL1, you'll have to look elsewhere, alas.)  There's information for
people who just want to run mods, but the majority of the info is more geared towards
folks who want to write mods themselves.

Most of the links down below are BL2/TPS-specific; we've got pages set up for Borderlands 3
and Tiny Tina's Wonderlands here:

- [[Borderlands 3 Modding Info]]
- [[Wonderlands Modding Info]]

## Finding Mods

- [borderlandsmodding.com](https://borderlandsmodding.com/) has a page on [finding and downloading BL2/TPS mods](https://borderlandsmodding.com/finding-mods/).

Or you can jump straight to the mod cabinets here:
- [Borderlands 2/TPS Cabinet](https://github.com/BLCM/ModCabinet/wiki).
- [Borderlands 3 Cabinet](https://github.com/BLCM/bl3mods/wiki).
- [Wonderlands Cabinet](https://github.com/BLCM/wlmods/wiki).

## User Modding Resources
**Get started by installing [Python SDK](https://bl-sdk.github.io/) to set up the game for modding and allow the use of SDK mods.**
If you need to configure text mods you want to use the [[Borderlands Community Mod Manager]] (OpenBLCMM), which is the new replacement for FilterTool!
- [[Functional Changes from FilterTool to BLCMM]]
- [Text Mod Setup Guide](https://borderlandsmodding.com/running-mods/)
- [[Linux and Mac Setup Gotchas]]
- [[Patching FaQ]]
- [[Randomizer PythonSDK FaQ]]
- [[Hex Edits]] (mostly unnecessary since PythonSDK exists)

## Tools

### General-Purpose Tools
- [[Borderlands Community Mod Manager]] (OpenBLCMM) - Highly recommended mod management tool.  You want to be using this to manage your mods, both for authors and users.
- [Borderlands Hex Multitool](https://github.com/c0dycode/Borderlands-Hex-Multitool) - Patches Borderlands to do things like raise the maximum character level, backpack size, money, etc.  
- [BL2 Gibbed save editor](https://github.com/gibbed/Gibbed.Borderlands2/releases) - savegame editor for BL2 saves
- [TPS Gibbed save editor](https://github.com/gibbed/Gibbed.BorderlandsOz/releases) - savegame editor for TPS saves


### Modder's Tools

- [Unreal Package Decompressor](https://www.gildor.org/downloads) - Required if you want to dig into Borderlands's UPK content directly
- [UE Explorer](http://eliotvu.com/portfolio/view/21/ue-explorer) - Lets you browse around Borderlands UPK files directly; very useful if the data you're looking for isn't already bundled with FilterTool.  Requires that the UPKs be decompressed with the Unreal Package Decompressor first.
- [FilterTool Explorer](https://github.com/apocalyptech/ft-explorer) - Provides a tree-like view into OpenBLCMM's bundled object information, like UE Explorer does, but without needing to deal with UPKs.
- [Balanced Items Generator](https://github.com/apocalyptech/balanced) - Little utility to help visualize BalancedItems probabilities, and assist in figuring out the values you might want to change, for a mod.

### Deprecated Tools

- [Behavior Parser](https://github.com/adudney/BL2_Behavior) - Utility to help parse `BehaviorProviderDefinition` structures inside Borderlands data.
- [Hotfix Converter](https://github.com/adudney/BL2_Converter)
- [Hotfix Unconverter](https://github.com/adudney/BL2_Unconverter) 
- [Borderlands 2 exe Patcher](https://github.com/AnotherBugworm/Borderlands2Patcher) 


## Resources

### Modder's Resources: Information/HOWTOs/Tutorials

- [[Tutorial: Enabling Console]]
- [[Tutorial: Getting Started Making Mods]]
- [[Tutorial: Map merging by LightChaosman]]
- [Tutorial: TOFU'S BL2 SKIN MODDING GUIDE](https://github.com/BLCM/BLCMods/blob/master/Borderlands%202%20mods/Tofu/TOFU'S%20BL2%20SKIN%20MODDING%20GUIDE.pdf)
- [Tutorial: How to commit a mod to github](https://github.com/BLCM/BLCMods/wiki/Contribution)
- [[Tutorial: Text Formatting]]
- [[Anatomy of a Patch/Mod File|Anatomy-of-a-Mod-File]]
- [[Understanding Borderlands Weight and Probability Values]]
- [[Understanding Item and Weapon Parts Definitions]]

### Registry Pages / Data Lookups

- BL2 Registry Pages:
  - [[Custom Skin and Head Pool Registry]]
    - [[Issues with Skinpools and Ingame Rewards]]
  - [[Custom SkinCOM/SkinGrenade/SkinRelic/SkinShield Registry|Custom SkinCOM Registry]]
- TPS Registry Pages:
  - [[TPS Custom Skin and Head Pool Registry]]
- Data Reference Pages
  - [[Level Name Reference]] *(for use in `SparkLevelPatchEntry` hotfixes)*
  - [Population Point Location Reference](https://github.com/BLCM/BLCMods/wiki/Population-Point-Location-Reference)
  - [[GameStage Scheduling Reference]]
  - [[Skill HUD Slot Reference]]
  - Container Reference
    - [[Borderlands 2 Container Reference]]
    - [[Pre-Sequel Container Reference]]
  - Skinpool/Headpool Usage
    - [[Borderlands 2 Skinpool Usage]]
    - [[Pre-Sequel Skinpool Usage]]
- Resource Lists
   - Always loaded resources
      - [[Always Loaded: ParticleSystem]]
      - [[Always Loaded: FiringModeDefinition]]
      - [[Always Loaded: Textures]]
   - Raw Resources
      - [[Resource: WeaponAttributeDefinitions]]
      - [[Resource: WeaponPartDefinition]]
- Archived Unreal Engine 3 Documentation
   - [[Unreal Engine 3 Console Commands]]
   - [[Unreal Engine 3 Kismet User Guide]]

### BehaviorProviderDefinition/Kismet Documentation

*(If you don't know what this is already, it's not for you.  They're quite complex.  Get used to modding other stuff first, and then come back here once you've levelled up a few times.)*

- [[Kismet Sequence and BehaviorProviderDefinition Basics]]
- [[BPD Classroom]]
- [apocalyptech's BPD/Kismet graph generator](https://apocalyptech.com/games/bl-bpd/) ([sourcecode](https://github.com/apocalyptech/borderlands-bpd))

### Borderlands 3

See [[Borderlands 3 Modding Info]] for our current BL3 documentation.

### Wonderlands

See [[Wonderlands Modding Info]] for our current Wonderlands documentation.


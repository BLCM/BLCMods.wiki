# BLCMods Wiki

> *sniff sniff...* Smells like... an off-worlder. How are you liking our wiki, anyways?

***the wiki is ~~always~~ under heavy development, if you have any knowledge to share, please do so***

## User Resources
**Get started by installing the [[Borderlands Community Mod Manager]] (BLCMM), which is the new replacement for FilterTool!**
- [[Functional Changes from FilterTool to BLCMM]]
- [Unofficial Community Patch Setup / Installation FAQ](https://docs.google.com/document/d/17bwfQXWavBDiQuthxueXbRzB7LIx37Ki1a4-P-0qBW8)
- [[Linux and Mac Setup Gotchas]]
- [[Patching FaQ]]
- [[Randomizer FaQ]]

## Tools

### General-Purpose Tools
- [[Borderlands Community Mod Manager]] (BLCMM) - Highly recommended mod management tool.  You want to be using this to manage your mods, both for authors and users.
- [Borderlands Hex Multitool](https://github.com/c0dycode/Borderlands-Hex-Multitool) - Patches Borderlands to do things like raise the maximum character level, backpack size, money, etc.  
- [BL2 Gibbed save editor, fixed by FDH](https://github.com/FromDarkHell/Gibbed.Borderlands2/releases/tag/1.0.6) - savegame editor for BL2 saves
- [TPS Gibbed save editor](https://github.com/gibbed/Gibbed.BorderlandsOz) - savegame editor for TPS saves


### Modder's Tools

- [Unreal Package Decompressor](https://www.gildor.org/down/44/umodel/decompress.zip) - Required if you want to dig into Borderlands's UPK content directly
- [UE Explorer](http://eliotvu.com/portfolio/view/21/ue-explorer) - Lets you browse around Borderlands UPK files directly; very useful if the data you're looking for isn't already bundled with FilterTool.  Requires that the UPKs be decompressed with the Unreal Package Decompressor first.
- [FilterTool Explorer](https://github.com/apocalyptech/ft-explorer) - Provides a tree-like view into BLCMM's bundled object information, like UE Explorer does, but without needing to deal with UPKs.
- [Balanced Items Generator](https://github.com/apocalyptech/balanced) - Little utility to help visualize BalancedItems probabilities, and assist in figuring out the values you might want to change, for a mod.

### Deprecated Tools

- [Behavior Parser](https://github.com/adudney/BL2_Behavior) - Utility to help parse `BehaviorProviderDefinition` structures inside Borderlands data.
- [[UCP Filter Tool]] used to be the main mod management application for Borderlands 2/TPS, but has now been superceded by BLCMM.
- [Hotfix Converter](https://github.com/adudney/BL2_Converter)
- [Hotfix Unconverter](https://github.com/adudney/BL2_Unconverter) 
- [Borderlands 2 exe Patcher](https://github.com/AnotherBugworm/Borderlands2Patcher) 
- [BL2 Gibbed save editor](https://github.com/gibbed/Gibbed.Borderlands2/releases) use the one in [general-purpose-tools](https://github.com/BLCM/BLCMods/wiki#general-purpose-tools) as it has fixed issues that the latest version linked here has


## Resources

### Modder's Resources: Information/HOWTOs/Tutorials

- [[Tutorial: Enabling Console]]
- [[Tutorial: Getting started making your own mods|Tutorial:-Mod-Basics]]
- [[Tutorial: Whats a Hotfix and why do we use it?|Tutorial:-Hotfix-Data]]
- [[Tutorial: Map merging by LightChaosman|Tutorial:-Map-merging-by-LightChaosman]]
- [Tutorial: DAVE'S BL2 SKIN MODDING GUIDE](https://cdn.rawgit.com/BLCM/BLCMods/bb1933f7/Borderlands%202%20mods/Dave/DAVE%27S%20BL2%20SKIN%20MODDING%20GUIDE.pdf)
- [Tutorial: How to commit a mod to github](https://github.com/BLCM/BLCMods/wiki/Contribution)
- [[Tutorial: Text Formatting|Tutorial:-Text-Formatting]]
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
  - [[GameStage Scheduling Reference]]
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
- [apocalyptech's BPD/Kismet graph generator](http://apocalyptech.com/games/bl-bpd/) ([sourcecode](https://github.com/apocalyptech/borderlands-bpd))

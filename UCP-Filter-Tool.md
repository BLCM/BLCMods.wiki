# Deprecated Page

**NOTE:** FilterTool has been replaced by [[BLCMM|Borderlands Community Mod Manager]], and FT is no longer the recommended application for working with Borderlands 2/TPS mods.  Please head over to the BLCMM page and upgrade!

## Old Content
*This Page is dedicated to the **[UCP Filter Tool](https://www.dropbox.com/sh/bva2028ban8u1hs/AAAwiSZmV3a7dn6yFdzuZkwoa?dl=0)** by **LightChaosman**    
for **Borderlands 2** and **Borderlands: The Pre-Sequel***

The UCP Filter Tool can be used to:
- [Set keys to open the console](https://github.com/BLCM/BLCMods/wiki/UCP-Filter-Tool#unlocking-console)
- [Unlock full usage of the console](https://github.com/BLCM/BLCMods/wiki/UCP-Filter-Tool#unlocking-console)
- [Customise features of the patch](https://github.com/BL2CP/BLCMods/wiki/UCP-Filter-Tool#configuring-patch).
- [Import mods](https://github.com/BLCM/BLCMods/wiki/UCP-Filter-Tool#importing-mods).
- [Have profiles](https://github.com/BLCM/BLCMods/wiki/UCP-Filter-Tool#importing-mods).
- [Organise Mods and subdivide features](https://github.com/BLCM/BLCMods/wiki/UCP-Filter-Tool#structural-edits).
- [Edit and create mods](https://github.com/BLCM/BLCMods/wiki/UCP-Filter-Tool#creating-mods).
   
**[LightChaosman](https://www.youtube.com/channel/UCgJ6TA5sZ_Rwc1LPDYbQT1Q)** has produced two demonstrations of the tool (as of 08.06.2017):
- [Version 1](https://youtu.be/2WSXBABY2nk)
- [Version 2](https://youtu.be/zJ4qI4U_lE0)

### Mac Instructions are different: [FilterTool Installation on OS X](https://github.com/BLCM/BLCMods/wiki/FilterTool-Installation-on-Mac-OS-X)

### Java Runtime Environment

This tool requires **[Java Runtime Environment](https://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html)**   
If you don't have it already:
1. Go to [Oracle's Site](https://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html)
1. Check `Accept License Agreement` ([Oracle Binary Code License Agreement for Java SE](http://www.oracle.com/technetwork/java/javase/terms/license/index.html))
1. Download the version that matches your operating system.   
  (if you're unsure what OS architecture you have (`x64` or `x86`) then go with the `x86` version)
1. Run the `exe` or `tar.gz` that you downloaded, and follow prompts given.

If you do not want to install JRE, many features that this tool provides can be [done manually](https://github.com/BLCM/BLCMods/wiki/Tutorial:-Installation)

### Installation

1. Go to the [Dropbox](https://www.dropbox.com/sh/bva2028ban8u1hs/AAAwiSZmV3a7dn6yFdzuZkwoa?dl=0)
1. Click **Download** in the top right, and select *Direct download*
3. Open the `FilterTool 2.0.zip` and extract `FilterTool.jar` and `Patch.txt` to either:
- A folder somewhere on your computer    
  (may need to specify the location of `Borderlands2.exe` and `BorderlandsPreSequel.exe`)
- Your **Borderlands 2** Binaries Folder   
  (usually `Steam\steamapps\common\Borderlands 2\Binaries`)
- Your **Borderlands: The Pre-Sequel** Binaries Folder   
  (usually `Steam\steamapps\common\BorderlandsPreSequel\Binaries`)

  *If you wish to use the patch for TPS, replace `Patch.txt` with this [Patch](https://raw.githubusercontent.com/BLCM/BLCMods/master/Pre%20Sequel%20Mods/Community%20Patch/CommunityPatch)*

5. Open `FilterTool.jar` with **Java(TM) Platform SE binary**  
  (This was added to your context menu when you installed Java Runtime Environment)

### Unlocking Console

On the first launch of the program:

- A welcome message displays, outlining various features.
![Welcome](https://raw.githubusercontent.com/BLCM/BLCMods/master/wikiresources/UCPFT%20Intro00.png)   
  (To access again use `Help>Show first time message`)

- A window appears where you can select actions to be performed, check all of them.   
![Select options](https://raw.githubusercontent.com/BLCM/BLCMods/master/wikiresources/UCPFT%20Intro01.png)   
  (To access again use `Setup tools>Automatically hex-edit files and enable console`)

- *For the games you have selected to hex edit, if you did not install the tool to either of your Binaries folders*  
A window will open for you to select `Borderlands2.exe` and/or `BorderlandsPreSequel.exe` on your computer.   

- The actions you have selected will be completed through a series of windows.   
  (Hexedit BL2 -> Hexedit TPS -> ConsoleKey BL2 -> ConsoleKey TPS)

Setting a key for the console allows it to be opened.   
- The keys to choose from are `Tilde` and `F6`.   
- `Tilde` on the QWERTY (Standard) Keyboard is left of `1` and above `TAB`.

Hex editing the games allows the console to be used for mods since it   
- Removes the limitation that most commands will be said into chat.  
- Enables the set command to be used outside of offline mode.   

### Configuring Patch

- This is the window that will now appear every time the tool is launched.    
![UCP Filter Tool|v2.0](https://raw.githubusercontent.com/BLCM/BLCMods/master/wikiresources/UCPFT%20Intro02.png)  

- In this window, features of the patch can be disabled and enabled as you please.   
![UCP Filter Tool|v2.0](https://raw.githubusercontent.com/BLCM/BLCMods/master/wikiresources/UCPFT%20Intro03.png)

- When you're done, you can save the patch in `File>Save patch` or `CTRL`+`S`   
![UCP Filter Tool|v2.0](https://raw.githubusercontent.com/BLCM/BLCMods/master/wikiresources/UCPFT%20Intro04.png) 

- If you wish, you can save the patch as another file in `File>Save to file` or `CTRL`+`SHIFT`+`S`    
![UCP Filter Tool|v2.0](https://raw.githubusercontent.com/BLCM/BLCMods/master/wikiresources/UCPFT%20Intro05.png) 

- Or change the patch that is opened by default in `File>Change default patch` 
![UCP Filter Tool|v2.0](https://raw.githubusercontent.com/BLCM/BLCMods/master/wikiresources/UCPFT%20Intro06.png) 

- Once you've saved your patch, to run it in the game open the console and type `Exec ` then the filename of the patch you saved, by default, this is `Patch.txt`.   
![UCP Filter Tool|v2.0](https://raw.githubusercontent.com/BLCM/BLCMods/master/wikiresources/UCPFT%20Intro07.png)   
![UCP Filter Tool|v2.0](https://raw.githubusercontent.com/BLCM/BLCMods/master/wikiresources/UCPFT%20Intro08.png)  

### Importing Mods

- Mods can be imported in `Developer tools>Add single mod`, and will be added to the patch.
![UCP Filter Tool|v2.0](https://raw.githubusercontent.com/BLCM/BLCMods/master/wikiresources/UCPFT%20Intro13.png)
![UCP Filter Tool|v2.0](https://raw.githubusercontent.com/BLCM/BLCMods/master/wikiresources/UCPFT%20Intro14.png)  

- A mod folder can be used to import mods in `Developer tools>Import mods folder`.    
  It will be created if it does not exist.
![UCP Filter Tool|v2.0](https://raw.githubusercontent.com/BLCM/BLCMods/master/wikiresources/UCPFT%20Intro10.png)
![UCP Filter Tool|v2.0](https://raw.githubusercontent.com/BLCM/BLCMods/master/wikiresources/UCPFT%20Intro11.png)
![UCP Filter Tool|v2.0](https://raw.githubusercontent.com/BLCM/BLCMods/master/wikiresources/UCPFT%20Intro12.png)

These mods can be checked and unchecked just as the features of the patch can be.   
Some mods go better with particular mods, and not so good with others, yet you may still want to have them all.

- You can create profiles to save different variants on the same patch in `Profiles>New profile`.  
![UCP Filter Tool|v2.0](https://raw.githubusercontent.com/BLCM/BLCMods/master/wikiresources/UCPFT%20Intro09.png)  
![UCP Filter Tool|v2.0](https://raw.githubusercontent.com/BLCM/BLCMods/master/wikiresources/UCPFT%20Intro15.png)  
![UCP Filter Tool|v2.0](https://raw.githubusercontent.com/BLCM/BLCMods/master/wikiresources/UCPFT%20Intro16.png)  

If mods conflict with each other, the mod that is loaded last will take priority over the area of conflict.   
This can be controlled using structural edits from `Developer tools>Enable structural edits`.    
You can now drag around categories to change the load order.    
Create new categories and move them into other categories to better organise mods.

Unless the mod is made in such a way to be automatically categorised when imported it will not be configurable yet.    
This can be added manually using content edits from `Developer tools>Enable content edits`.    
If you open the folder from the mod you will see a list of all the lines of code;    
you can create a new category using structural edits and move these lines of codes into toggleable categories.

### Creating Mods

[This section is yet to be completed]

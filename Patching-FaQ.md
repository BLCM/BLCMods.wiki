Welcome to the Unofficial Community Patch (UCP) Setup / Installation and Modding FAQ! Below, the most asked questions are answered. If you read through everything and still have problems, please let us know in `#patch-mod-troubleshooting` on the [Discord](https://discord.gg/shadowevil) or create an issue on the github 

# UCP Related FAQ

## 1.1 What do I need to use the UCP / mods?
- A ****_legit,NON pirated_**** version of Borderlands 2 / TPS on Steam
- Java to use the Filter Tool
- The patch file / mod itself


## 1.2 How do I install the UCP / mods?
- Download LightChaosman's [Filter Tool](https://www.dropbox.com/sh/bva2028ban8u1hs/AAAwiSZmV3a7dn6yFdzuZkwoa?dl=0) and install Java if you don't have it yet.
- Start the Filter Tool and select "Hex edit Borderlands2.exe" and "Enable console" with Tilde or F6 (you can skip this if you did it already)
- Place the mod file into your Borderlands 2 Binaries folder (`\SteamLibrary\steamapps\common\Borderlands 2\Binaries`)
- Start Borderlands and go into the main menu, hit the console key and enter `exec MODNAME.txt` without the quote symbols (if the mod isn't a .txt, you can leave the file extension off)
- If the console shows no errors other than 
`Unrecognized GD_Aster_Weapons.Snipers.SR_Maliwan_4_Aquamarine:WeaponPartListCollectionDefinition_306`or something similar involving `Aquamarine`  
or chat ***NOT*** showing `*username* says: exec MODNAME.txt`, everything worked!



If you're on Mac / Linux, follow [this guide](https://github.com/BLCM/BLCMods/wiki/Linux-and-Mac-Setup-Gotchas)


## 1.3 How do I install/uninstall the Filter Tool?
- You don't install or uninstall the Filter Tool, it's a Java application which doesn't get installed.

## 1.4 The Filter Tool doesn't recognize the patch.
- Click "File" in the navigation bar, then "Open File", then select the patch file.

## 1.5 Is the Filter Tool supposed to be a Winrar(`.rar`) file?
 Why do I get a Winrar files instead of a program?
- You need to install [Java Runtime enviroment](https://java.com/en/download/) for your system.

## 1.6 The Filter Tool doesn't find my `Borderlands2.exe`.
- Make sure you selected the correct `.exe`. If you see no `.exe` file, your file extensions are disabled. 
In that case, just pick the Borderlands2 application.

## 1.7 I can’t get the Filter Tool to work no matter what I do. Is there another way to hex edit my Borderlands 2?
- Yes, [C0dycode’s Hex Multitool](https://github.com/c0dycode/Borderlands-Hex-Multitool) and the [Borderlands 2 Patcher](https://github.com/bugworm/BorderlandsPatcher) as well as [manual hex editing](https://www.youtube.com/watch?v=o_ee3BM1TQQ)

## 1.8 Can I use the Community Patch or mods on my console?
- No. And it'll never happen either since it's against console ToS.

## 1.9 How do I know the UCP is running?
- Go ingame and compare skills from your skill tree with the changes made by the UCP. Changelog can be found [here](https://www.dropbox.com/s/pxf45ah6ic5m18q/Full_UCP_Changelog.txt?dl=0)

## 1.10 Do I need to execute the UCP every time I go into the game?
- You need to execute the UCP every time you start up Borderlands.

## 1.11 I can’t open the console.
- Go to `\Documents\My Games\Borderlands 2\WillowGame\Config` and open the `WillowInput.ini` file, search for `ConsoleKey` and set it to `F6`, then try again.
 If the file is all messed up, delete it, launch Borderlands 2, close it again and you should have a fresh `WillowInput.ini` file.

## 1.12 When I execute the patch in the console, it says it can’t find the `patch.txt`.
- Make sure you have the UCP in the right folder (Right Click Borderlands 2 on Steam -> Properties -> Local files -> Browse local files… -> Binaries `(FILE GOES IN HERE)`).
Also make sure you didn’t save the UCP as `patch.txt.txt` (this happens if you don’t have file extensions enabled but still named the files patch.txt instead of just “patch”).
You can also type in `exec patch.txt.txt` if you can't be bothered to fix it.

## 1.13 When I execute the patch in the console, it just says it in chat `say exec patch.txt`
- Make sure you actually hex edited your Borderlands, and if you did already try again with another method [(Filter Tool / Hex Multitool / Manual hex edit](https://www.youtube.com/watch?v=o_ee3BM1TQQ)

## 1.14 When I execute the UCP or when I enter the game with the UCP my game crashes.
- We don't really have any fixes for game crashing on execute / on game start besides not using a cracked version of Borderlands 2, deleting your Borderlands2.exe and letting Steam verify your game's integrity and then hex editing your game again with another method (eg. Hex Multitool), then trying again. 
Also make sure you didn’t break your patch file somehow.

## 1.15 How do I enable the optional changes of the UCP?
- Open the UCP with the Filter Tool. 
- Go to the optionals category and open up the change you want
- Uncheck the current module and check the optional module
- Save the UCP

## 1.16 How do I uninstall the Community Patch?
- You don't need to "uninstall" the Community Patch. 
Just don't execute it when you enter the game and you're good to go.

## 1.17 Half of the patch doesn't work / I'm getting two error lines which say something with `Transient.SparkServiceConfiguration_6`.
- The hotfixes don't work which means either:
1. You're executing multiple mods with hotfixes one after another or using a `master.txt` (which you SHOULD **_NOT_** DO)
2. You're not online or connected to SHiFT or Steam
3. You executed the mod/patch ingame, not in the main menu
4. You executed the mod/patch too fast in the main menu
5. You're using a cracked version of Borderlands
- If 2. is the case, try setting your game to offline and use the offline patch which can also be found in Shadow's video or on the Github.

## 1.18 Even after all attempts, the UCP still doesn’t work properly.
- Rename your UCP file to something else and try again, this is an unknown issue and sometimes this fixes the issue.
 Also when hex editing your Borderlands 2, try turning off any Anti-Virus you’re running (like Avast).

## 1.19 My Cradle/Tidal Wave/ Emperor/etc aren't being replaced!
-You need to open the UCP with the Filter Tool, then go to the optional replacements tab, find the change you want to enable, untick the option you don't want first then tick on which change you want. 
Don't forget to press `file>save patch` so your changes are [saved](https://i.imgur.com/STcbJ7d.png)!

## 1.20 What is a hotfix?
- Basically a different kind of command which requires a connection to Steam / SHiFT. You can only execute one batch of hotfixes at once.

## 1.21 Can I execute one mod after another?
- Principally yes, but you need to merge all mods which have hotfixes in them.

## 1.22 Can I make a master.txt to execute all of my mods in one?
- No
See above in 1.17/1.21 for why.

## 1.23 Can I use the UCP / mods in coop?
- Yes, the host determines what’s active in the game lobby. 
If the host is running the UCP and none of the other players do, they also get the UCP changes, however everybody should run the same mods to avoid issues like skins not appearing.

## 1.24 Can I use mods without the UCP?
- Yes, however if a mod contains hotfixes but doesn’t contain Gearbox’ Base Game hotfixes (eg. Death Mark buff / Varkid Evolution changes etc.), the Gearbox’ Base Game hotfixes will be lost upon mod execution.

## 1.25 When I try to start Borderlands TPS after hex-editing it give me the error code "0xc0000142"
- Didn't I tell you that you need a legit version of Borderlands? [:^)](https://www.google.com/search?q=smug+anime+girl)

## 1.26 I suddenly have random items in my inventory (eg. a Pimpernel) without even doing the Pirate DLC.
You're playing Zer0 and your hotfixes aren't working.
The UCP uses skin lootpools to add "new" lootpools to the game and it happens to use Zer0's. Make sure your hotfixes are working.

# 2. Filter Tool FAQ 

## 2.1 How can I merge mods/hotfixes?
- Open the Filter Tool.
- In the navigation bar, select `File` and `Open file` and pick the mod.
- Once the mod is opened in the Filter Tool, click on `Developer Tools` and choose `Add single mod`.
- Pick the mod you want to add and done.
- If you want to change the load order, click "Developer Tools" and choose `Enable structural edits`, then drag the mod where you want it to be. 
**Mods lower in the load order will overwrite mods higher in the load order.**

## 2.2 How can I “unmerge” mods/hotfixes or how can I get a specifc part from a mod as a file?
- Open the Filter Tool.
- In the navigation bar, select "File" and "Open file" and pick the mod.
- Once the mod is opened in the Filter Tool, `click on Developer Tools` and make sure `Enable structural / content edits` is checked
- Right click the category / mods you don’t want and either delete it or `Export category as mod` if you want that category / mod in a separate file

## 2.3 So I mergered all the mods, what do I execute now?
-The file you saved the mods into. 
So if you merged your mods into the UCP and saved it to the `patch.txt`, you execute the `patch.txt`.

## 2.4 How do I read `----hidden----` / edit code with the Filter Tool?
- In the navigation bar, click `Developer tools`, uncheck `Hide actual code` and check `Enable structural / content edits`.

## 2.5 How do I dump code with the Filter Tool?
- In the navigation bar, click `Misc tools` and click `Object explorer`. Put the object into the search bar and click `Dump` or put single words into the search bar and click `Search`.

## 2.6 What is `convert .hotfix` file?
- This is a necessary option that you will need for very minimal files (ex: DarkHell's Skill Randomizer)

## 2.7 My Filter Tool crashes when I’m trying to merge large mods (eg. Randomizer mods).
-If your filtertool is having issues merging large mods (think, randomizers), and crashing at some point, but is otherwise working fine,
Odds are your operating system is not giving java enough RAM to work with. 
If this is the case, the log files should mention something about `heapspace`.
To fix this, run the filtertool using cmd, using any of these three commands, which try to allocate more & more RAM to java.

`java -XX:MaxHeapFreeRatio=50 -Xmx1g -jar FilterTool.jar`

`java -XX:MaxHeapFreeRatio=50 -Xmx1536m -jar FilterTool.jar`

`java -XX:MaxHeapFreeRatio=50 -Xmx2g -jar FilterTool.jar`

Try the 1g version first, then the others. 

[1g version download](https://cdn.discordapp.com/attachments/368861246642192387/452765970210095126/run.bat) (put in the same folder as the Filter Tool and run the run.bat)

## 2.8 My Filter Tool crashes pretty much immediately after starting it.
-If your filtertool is not starting, but you are being able to execute as a .jar file, try running it using your command line interface.
To run it with CMD you usually use `java -jar FilterTool.jar`.
Instead, try running it with java `-XX:MaxHeapFreeRatio=50 -jar FilterTool.jar`
It should look [like this](http://i.imgur.com/1KlYie9.png)
To open a CMD in your binaries folder, hold shift while right clicking (no file selected) in your binaries folder, it will look something [like this](http://i.imgur.com/UutSgKq.png).
Alternatively you can type cmd in your address bar and press enter.
If that didn’t work, FT does not have proper write permissions in the location you're executing it. 
Run it as administrator, or at a different location, or make sure your file permissions aren't denying it write permission.

## 2.9 I have issues with the Filter Tool on Mac.
-If you're running MAC or have issues starting the filtertool in general, use filtertool 2.1.3 open beta instead of 2.2, which can be found [here](https://www.dropbox.com/sh/ho7ahw79dfwp842/AACtct5tY-eNWPHqRI0Bv0Zwa?dl=0)
This version should open normally on all platforms, but has less support for mod development.

## 2.10 I still have issues with the Filter Tool.
-Completely remove outdated-java-versions with [this tool](https://www.java.com/en/download/uninstalltool.jsp)
More information about this uninstaller can be found [here](https://www.java.com/en/download/faq/uninstaller_toolfaq.xml)
The user can choose to remove all or select specific versions of Java to remove.
Only Java versions installed using the Java installer are detected.
If Java is bundled with any application that uses its own installer, that version of Java will not be offered for removal.

Check if there are any outdated-versions left of the JRE
x64 Path: `C:\Program Files\Java\`
x86 Path: `C:\Program Files (x86)\Java\`
If you do, check via your Windows Controlpanel if you can uninstall it that way.
Should you have removed ALL java versions, download the newest version [here](https://www.java.com/en/download/manual.jsp)

## 2.11 How do I set a mod file to `Offline`? 
- Open the mod file in the Filter Tool
- At the bottom left, select Patch Type and pick `Offline`
- Save (preferably to a new file)

# General Mods FAQ 

## 3.1 When I execute a mod it gives me something with `Unrecognized GD_Aster_Weapons.Snipers.SR_Maliwan_4_Aquamarine:WeaponPartListCollectionDefinition_306`or something similar involving `Aquamarine`.
- This is an error on Gearbox’ coding side, Aquamarine Snipers technically don’t exist inside the outside of hotfixes so this error can be safely ignored.

## 3.2 The Enemy Randomizer doesn't work for me.
- Very first thing, make sure other mods work which include hotfixes (eg. UCP, make sure you're connected to Steam / SHiFT etc etc)
- MERGE THE ENEMY RANDOMIZER WITH ANY MODS YOU USE.
The Enemy Randomizer uses hotfixes and you can't execute one mod with hotfixes after another with hotfixes, they need to be merged with the Filter Tool
- If it still doesn't work, make sure you have all story DLCs and UVHM Pack 2 (Digistruct Peak). 
You also need the Headhunter Packs OR disable them in the Enemy Randomizer with the Filter Tool, See [here](https://i.imgur.com/i2mPHym.png)

Final notes: Enemy Randomizer requires a mid-good PC cause it loads every map in the game at once.

## 3.3 Where can I find the Randomizer file(s)?
[Enemy Randomizer](https://github.com/BLCM/BLCMods/blob/master/Borderlands%202%20mods/LightChaosman/Enemy_Randomizer.txt)
[Skill Randomizer](https://github.com/BLCM/BLCMods/blob/master/Borderlands%202%20mods/FromDarkHell/BL2SkillRandomizer.rar)
[Weapon & Item Randomizer](https://github.com/BLCM/BLCMods/blob/master/Borderlands%202%20mods/FromDarkHell/Weapons/CERandomizer.md)
[4x Spawns](https://github.com/BLCM/BLCMods/blob/master/Borderlands%202%20mods/soze/4xspawns.txt)
[No Spawn Limit](https://github.com/BLCM/BLCMods/blob/master/Borderlands%202%20mods/LightChaosman/NoSpawnLimit.txt)
Make sure to follow instructions and merge everything.

## 3.4 The Randomizer mods don't work in coop, my friend keeps disconnecting / crashing or can't join at all.
- They aren't made to work in coop, they load all maps in the game at once and that's extremely resource heavy.
You can try going to Sanctuary and letting your friend join there but no thing's guaranteed to work.
Chances of random crashes are VERY high and this is not fixable.
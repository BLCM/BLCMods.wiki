Most of the steps described below are automated by the [UCP Filter Tool](https://github.com/BLCM/BLCMods/wiki/UCP-Filter-Tool)

Aside from unlocking the default console or organising files, most of the steps below are automated by [C0dyCode's Autohotkey Script](https://github.com/c0dycode/BL2ModStuff/tree/master/Autoexec)
# For those of you who prefer video tutorials
*Derch*'s Tutorial:    
[![Derch's Install Tutorial](http://img.youtube.com/vi/HT79s6_KXqQ/0.jpg)](https://youtu.be/HT79s6_KXqQ)


# Part 1: Console Access

This part is automated by the [UCP Filter Tool](https://github.com/BLCM/BLCMods/wiki/UCP-Filter-Tool), included in [Part 2](https://github.com/BLCM/BLCMods/wiki/Tutorial:-Installation#ucp-filter-tool)

## Enabling the Console

The console can be enabled in the `willowinput.ini` in:

* `documents/my games/'X'/willowgame/config/` for Windows.
* `library/application support/'X'/willowgame/config/` for Mac.
* `~/.local/share/aspyr-media/'X'/willowgame/config/` for Linux.

The 'X' must be replaced by either **`borderlands 2`** or **`borderlands the pre-sequel`**, depending on which game you want to work on.
 
Once you find the file, use a text editor to access its contents. 
* Use `Edit>Find` or `Ctrl`+`F` or `Cmd`+`F` and find `[Engine.Console]`.   
* Under this, you will see `ConsoleKey=` and `TypeKey=`.  

You can set these keys to any key of your choosing, however it's best to do `ConsoleKey=Tilde` and `TypeKey=Backslash`, since these keys are generally not used for anything else.  

On the QWERTY (Standard) Keyboard `Tilde` is the key left of `1` and above `TAB`, `Backlash` is the key above `Enter`, below 'Return' and right of `}]`.  

Once you've set the keys, while in-game pressing the `ConsoleKey` will open the console with a log at the top of the screen, and pressing the `TypeKey` will open the console with just a command line at the bottom of the screen. 

## Uses and Limitations

Here is a list of [Console Commands](https://steamcommunity.com/linkfilter/?url=https://github.com/magicGonads/Borderlands-Cheat-Tables/releases)

At this point, the console can be used in a very limited way. Here are some of the commands that can be used:  
* `Shot`
* `TiledShot`
* `Stat FPS`
* `ToggleHud`
* `Quit`

If you try to use a command that doesn't exist, or a command you don't have access to, it will simply type into the game chat instead of running them. 

However, to patch the game we need access to `Set` command and some other extra permissions. 

# Part 2: Patching Game

From this moment on, `BORDERLANDSGAME` will be used to mean the directory your game files   
(either **`borderlands 2`** or **`borderlandspresequel`**)   

To access `BORDERLANDSGAME`: 
1. Go to your Steam Library   
1. Right-Click on the game
1. Click Properties at the bottom of the list
1. Go to the Local Files tab
1. Click Browse Local Files

## Patching Methods
All of these methods involve changing the non-writable memory of the game's executable so that the console is unrestricted. They all use different methods to change specific values, some can work while the game is running temporarily, others work by editing the executable itself.

### For Windows

#### Hex Editing
This method uses a hex editor to permanently edit the executable so that the console is fully unlocked.    
Should work for all platforms, you may need a different hex editor if on non-windows.

1. Go to `BORDERLANDSGAME/Binaries/Win32`.  
1. **BACK UP** `Borderlands2.exe` or `BorderlandsPreSequel.exe`.
1. Install a [Hex Editor](http://www.hexworkshop.com/).
1. Open `Borderlands2.exe` or `BorderlandsPreSequel.exe` in the Hex Editor.
1. Click the dropdown menu `Edit` and go to `Find and Replace`   
(Or use `Ctrl`+`H` or `Cmd`+`H`)
1. Set it to `Hex Values`.
1. Replace `83 C4 0C 85 C0 75 1A 6A` with `83 C4 0C 85 FF 75 1A 6A`.
1. Replace `73 00 61 00 79 00` with `00 00 00 00 00 00`.
1. Save changes.

#### UCP Filter Tool
To patch the game using [UCP Filter Tool](https://github.com/BLCM/BLCMods/wiki/UCP-Filter-Tool):

1. Download and place `FilterTool.jar` in `BORDERLANDSGAME/binaries`   
1. Open `FilterTool.jar` with [Java Runtime Environment](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html)  
1. Follow automated prompts to patch the game

#### The Patcher  
This method uses the [Patcher](https://github.com/AnotherBugworm/Borderlands2Patcher)   
Which will automatically hex edit the executable and set your `ConsoleKey` (as already done in Part 1)    
Run the Patcher executable and follow any prompts, there should be help information given.

#### Cheat Engine (Non-Permanent)

If you are on Windows, you can still enable all of the blocked commands using [Cheat Engine Scripts](https://github.com/MagicGonads/Borderlands-Cheat-Tables/releases/download/2/UnlockConsole.CT).

1. Open `UnlockConsole.CT` in Cheat Engine     
1. Once either Borderlands 2 or Borderlands: The Pre-Sequel is running.
1. Click the monitor icon in the top left in Cheat Engine
1. Select `Borderlands2.exe` or `BorderlandsPreSequel.exe` in the process list
1. Click `Open`
1. Check `Disable Console Say` and `Unlock Set Utility`.  
1. Close Cheat Engine

This must be repeated every time you use mods, so it is non-permanent.

Downloads for Cheat Engine can be found [Here](http://www.cheatengine.org/downloads.php)     
A download without installer is available for [Cheat Engine 6.6](http://www.cheatengine.org/download/CheatEngine66_NOsetup.rar)

#### Autohotkey (Non-Permanent)

The autohotkey script will enable developer commands and bypass the sanity check in addition to regularly patching the game.    It will also automatically execute the patch file so you don't have to type it. Must be run every time you wish to use patched features or mods.      

To use [C0dyCode's Autohotkey Script](https://github.com/c0dycode/BL2ModStuff/tree/master/Autoexec) to patch the game:
1. Download an appropriate version of the Autohotkey script
1. Follow [Cody's instructions](https://github.com/c0dycode/BL2ModStuff/tree/master/Autoexec#installation)

### For Mac & Linux

Follow this [Method](https://www.reddit.com/r/Borderlands/comments/5y35js/community_patch_for_linuxand_probably_mac/)

A more detailed step-by-step on Linux (which mostly applies to Mac as well) can be found here: http://apocalyptech.com/games/bl-modding/

# Part 3: File Execution

## Exec Command

Place any mods you want to use inside the BORDERLANDSGAME/binaries.

Launch the game and once you are at the main menu (past any loading screens) run `Exec *`.  
Where `*` is the filename of each file you installed to `BORDERLANDSGAME/binaries`.
  
The extension must also be included (usually `.txt`, sometimes there is no extension)  
You will need to do this every time you launch the game.

## Organising Files

Since you must run an exec command on every file, it is a good idea to organise the files in a way that allows the formation of a master file; A file that will execute every other file so you only need to execute one.

This master file can be created by:
- Pasting the contents of each file onto the end of one   
(you now don't need any of the other files)   
*OR*
- Writing a file that contains (for each on a separate line) `Exec *` for each file  
(Doesn't handle files with names containing spaces or graves)   
*OR*
- Using [UCP Filter Tool](https://www.dropbox.com/sh/isg9g1sj155r08z/AABIgLFZZ9bryhSjQuqMUiYsa?dl=0#) to customise your patch install and install mods through a unified graphical user interface.   
(Requires [Java Runtime Environment](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html))   
*OR*
- Using [`ExecLoader.bat`](https://github.com/BL2CP/BLCMods/blob/master/ExecLoader.bat) to construct `Autorun`   
(Must be stored in a subfolder of `Binaries`, only for Windows)

#### UCP Filter Tool 

To use [UCP Filter Tool](https://github.com/BLCM/BLCMods/wiki/UCP-Filter-Tool) for organising files:

1. Download and place `FilterTool.jar` and `Patch.txt` in `BORDERLANDSGAME/binaries`   
1. Open `FilterTool.jar` with [Java Runtime Environment](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html)  
1. Check/uncheck features according to your preferences  
1. Add mods through `Developer tools>Add single mod`, this will open a folder browser, select a mod.   
 *OR*   
 Add mods through `Developer tools>Import mods folder`, a `mods` folder will be created in `Binaries`, put mods in this 
 folder then use the button again.
1. If you wish, use `File>Change default patch` to change the master file.
1. Press `File>Save patch` and the master file will be updated.

#### ExecLoader
To use [`ExecLoader.bat`](https://github.com/BL2CP/BLCMods/blob/master/ExecLoader.bat):

1. Download the file
1. Create a new folder inside `BORDERLANDSGAME/Binaries`
1. Put `ExecLoader.bat` inside it
1. Run `ExecLoader.bat`   
  This will create `Buffer` and `Data` folders.
1. Place the files you want to install inside `Data`
1. Run `ExecLoader.bat`  
  This will create `Autorun` as well as renamed copies of the files in `Data` in `Binaries`
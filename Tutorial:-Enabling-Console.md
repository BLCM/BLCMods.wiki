This page details the steps necessary to hex-edit your Borderlands 2/TPS game to allow mods, and enable the console so that you can actually execute them.

* [The Modern Method](#the-modern-method)
* [Manual Methods/Details](#manual-methodsdetails)
* [For those of you who prefer video tutorials](#for-those-of-you-who-prefer-video-tutorials)
* [Part 1: Console Access](#part-1-console-access)
  * [Enabling the Console](#enabling-the-console)
  * [Uses and Limitations](#uses-and-limitations)
* [Part 2: Patching Game](#part-2-patching-game)
  * [Patching Methods](#patching-methods)
    * [Cross-Platform: BLCMM](#cross-platform-blcmm)
    * [For Windows](#for-windows)
      * [Hex Editing](#hex-editing)
      * [Hex Multitool](#hex-multitool)
      * [The Patcher](#the-patcher)
      * [Cheat Engine (Non-Permanent)](#cheat-engine-non-permanent)
      * [Autohotkey (Non-Permanent)](#autohotkey-non-permanent)
    * [For Mac & Linux](#for-mac--linux)
* [Part 3: File Execution](#part-3-file-execution)
  * [Exec Command](#exec-command)

# The Modern Method

[[BLCMM|Borderlands Community Mod Manager]] is the latest community tool to manage mods and enable these features.  For 99% of people, BLCMM will do just about everything detailed on this page, and it's all you need to install in order to start using BL2/TPS mods.  You'll want to be using BLCMM to manage your mods anyway, so we would *highly* recommend just using that.  If you don't want to use BLCMM, or install Java, though, this page should detail the steps needed to do this all by hand.

When BLCMM starts for the first time, it will give you a window with the option to hex-edit your game executable (which will allow mods to be run), and set a hotkey with which to open the console (so that you can actually execute the patches).  Once BLCMM is running, that screen will be avialable again with even more options, at `Tools -> Setup game files for mods`.  Most of the extra options are performance tweaks which it makes to your INI files, but for Windows users, there will also be an experimental auto-patch-execute which can be installed, courtesy [c0dyc0de](https://github.com/c0dycode).

You can also use that `Tools -> Setup game files for mods` menu to revert any of those changes, to bring Borderlands 2/TPS to their pre-modding states.

# Manual Methods/Details

Everything which follows shouldn't actually be necessary, but in case you're curious about the older versions, or want to try your hand at doing things manually, it'll remain on this page for now.

# For those of you who prefer video tutorials
*Shadow*'s Tutorial:    
[![Shadow's Install Tutorial](https://img.youtube.com/vi/NcsMrAceKjQ/maxresdefault.jpg)](https://www.youtube.com/watch?v=NcsMrAceKjQ)


# Part 1: Console Access

This part is automated by the [BLCMM](https://github.com/BLCM/BLCMods/wiki/Borderlands-Community-Mod-Manager)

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

# Part 2: Patching Game

From this moment on, `BORDERLANDSGAME` will be used to represent the directory of your game files   
(either **`Borderlands 2`** or **`borderlandspresequel`**)   

To access `BORDERLANDSGAME`: 
1. Go to your Steam Library   
1. Right-Click on the game
1. Click Properties at the bottom of the list
1. Go to the Local Files tab
1. Click Browse Local Files

## Patching Methods
All of these methods involve changing the non-writable memory of the game's executable so that the console is unrestricted. They all use different methods to change specific values, some can work while the game is running temporarily, others work by editing the executable itself.

### Cross-Platform: BLCMM
As mentioned at the top, [[BLCMM|Borderlands Community Mod Manager]] can do this easily on its own.  Click on the link for installation instructions!

### For Windows

#### Hex Editing
This method uses a hex editor to permanently edit the executable so that the console is fully unlocked.    
Should work for all platforms, you may need a different hex editor if on non-windows.

1. Go to `BORDERLANDSGAME/Binaries/Win32`.  
1. **BACK UP** `Borderlands2.exe` or `BorderlandsPreSequel.exe`.
1. Install a [Hex Editor](https://mh-nexus.de/en/hxd/).
1. Open `Borderlands2.exe` or `BorderlandsPreSequel.exe` in the Hex Editor.
1. Click the dropdown menu `Search` and go to `Replace`   
(Or use `Ctrl`+`R`)
1. Set it to `Hex Values`.
1. Replace `83 C4 0C 85 C0 75 1A 6A` with `83 C4 0C 85 FF 75 1A 6A`.
1. Replace `73 00 61 00 79 00` with `00 00 00 00 00 00`.
1. Save changes.

#### Hex Multitool
This method uses c0dycode's [Hex Multitool](https://github.com/c0dycode/Borderlands-Hex-Multitool) 
![](https://raw.githubusercontent.com/c0dycode/Borderlands-Hex-Multitool/master/Images/UI.png)   
Does basically the same as BLCMM but doesn't offer any mod organizing.   
Also has some additional patches like maximum currency, level and turning off sanity checks.   
Run the Multiool executable, select your `Borderlands2.exe` and/or `BorderlandsPreSequel.exe`, select your prefered options and click apply.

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

This script is deprecated in favor of the autoexec code available via BLCMM. The autohotkey script will enable developer commands and bypass the sanity check in addition to regularly patching the game.    It will also automatically execute the patch file so you don't have to type it. Must be run every time you wish to use patched features or mods.      

To use [C0dyCode's Autohotkey Script](https://github.com/c0dycode/BL2ModStuff/tree/master/Autoexec) to patch the game:
1. Download an appropriate version of the Autohotkey script
1. Follow [Cody's instructions](https://github.com/c0dycode/BL2ModStuff/tree/master/Autoexec#installation)

### For Mac & Linux

The BL2 UHD update has temporarily broken BLCMMs hex-editing. The old method of editing/replacing `engine.upk` doesn't work anymore, but Mac can still be patched (not sure about Linux)

On Mac, while on Finder, do the keyboard shortcut "CTRL/Command + Shift + G" and paste in `~/Library/Application Support/Steam/steamapps/common/Borderlands 2/Borderlands2.app/Contents/MacOS/`. You should see a Unix executable named `BL2`. Open this file in your preferred hex-editing tool (ex: Hex Fiend). Search for `73 00 00 00 61 00 00 00 79 00 00 00` using the "Find" function, and replace the 73, 61, and 79 with 00, (need double zero not just one zero) then save. BL2 should now be ready to execute mods.

~~As with Windows, [[BLCMM|Borderlands Community Mod Manager]] is the preferred method for doing this, but you can still use the old methods if you like.  Details are available on [apocalyptech's page](https://apocalyptech.com/games/bl-modding/), or via [this reddit post](https://www.reddit.com/r/Borderlands/comments/5y35js/community_patch_for_linuxand_probably_mac/).~~

# Part 3: File Execution

## Exec Command

Place any mods you want to use inside "BORDERLANDSGAME/Binaries" (more specifically for Mac, `Borderlands 2/Contents/GameData/Binaries`)

On Windows launch the game and once you are at the main menu (past any loading screens) run `exec FileName`. (including the extension at the end, such as `.txt` or `.blcm`  

On Mac there is a small difference where you need to go to the main menu and then go back to the "Title" Screen to run `exec FileName` from that screen. It is outlined here [Linux and Mac Setup Gotchas](https://github.com/BLCM/BLCMods/wiki/Linux-and-Mac-Setup-Gotchas#linuxmac-run-mods-from-the-title-screen)
  
The extension must also be included (usually `.txt` or `.blcm`, sometimes there is no extension)  
You will need to do this every time you launch the game.

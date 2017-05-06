# Patching Methods
All of these methods, to my knowledge, involve changing the non-writable memory of the game's executable so that the console is unrestricted. They all use different methods to change specific values, some can work while the game is running temporarily, others work by editing the executable itself.

### Hex Editing
This method uses a hex editor to permanently edit the executable so that the console is fully unlocked.    
Should work for all platforms, you may need a different hex editor if on non-windows.

1. Go to `BORDERLANDSGAME/Binaries/Win32`.  
(Where `BORDERLANDSGAME` is the directory your game is installed to)
1. **BACK UP** `Borderlands2.exe` or `BorderlandsPreSequel.exe`.
1. Install a [Hex Editor](http://www.hexworkshop.com/).
1. Open `Borderlands2.exe` or `BorderlandsPreSequel.exe` in the Hex Editor.
1. Click the dropdown menu `Edit` and go to `Find and Replace`   
(Or use `Ctrl`+`H` or `Cmd`+`H`)
1. Set it to `Hex Values`.
1. Replace `83 C4 0C 85 C0 75 1A 6A` with `83 C4 0C 85 FF 75 1A 6A`.
1. Replace `73 61 79` with `00 00 00`.
1. Save changes.

## For Windows

### The Patcher  
This method uses the [Patcher](https://github.com/AnotherBugworm/Borderlands2Patcher)   
Which will automatically hex edit the executable and set your `ConsoleKey` (as already done in Tutorial 1)    
Run the Patcher executable and follow any prompts, there should be help information given.

### Cheat Engine (Non-Permanent)

If you are on Windows, you can still enable all of the blocked commands using [Cheat Engine Scripts](https://github.com/MagicGonads/Borderlands-Cheat-Tables/releases/download/2/UnlockConsole.CT).

Check `Disable Console Say` and `Unlock Set Utility`.

Downloads for Cheat Engine can be found [Here](http://www.cheatengine.org/downloads.php)     
A download without installer is available for [Cheat Engine 6.6](http://www.cheatengine.org/download/CheatEngine66_NOsetup.rar)

## For Mac & Linux
Follow this [Method](https://www.reddit.com/r/Borderlands/comments/5y35js/community_patch_for_linuxand_probably_mac/)

## What about the mods?

The next [Tutorial](https://github.com/BL2CP/BLCMods/wiki/Installation-03:-File-Execution) will explain how to use the console to install mods.
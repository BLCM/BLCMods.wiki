# Console Access

## Enabling the Console

The console can be enabled in the `willowconfig.ini` in:

* `documents/my games/'X'/willowgame/config/` and for Windows.
* `library/application support/'X'/willowgame/config/` for Mac.
* `share/aspyr-media/'X'/willowgame/config/` for Linux.

The 'X' must be replaced by either **`borderlands 2`** or **`borderlands the pre-sequel`**, depending on which game you want to work on.
 
Once you find the file, use a text editor to access its contents. Then use `Ctrl+F` or `Cmd+F` and find `[Engine.Console]`. Under this, you will see `ConsoleKey=` and `TypeKey=`.  
You can set these keys to any key of your choosing, however it's best to do `ConsoleKey=Tilde` and `TypeKey=Backslash`, since these keys are generally not used for anything else.  

On the QWERTY (Standard) Keyboard `Tilde` is the key left of `1` and above `TAB`, `Backlash` is the key above `Enter`, below 'Return' and right of `}]`.  

Once you've set the keys, while in-game pressing the `ConsoleKey` will open the console with a log at the top of the screen, and pressing the `TypeKey` will open the console with just a command line at the bottom of the screen. 

## Uses and Limitations

At this point, the console can be used in a very limited way. Here are some of the commands that can be used:  
* `Shot`
* `TiledShot`
* `Stat FPS`
* `ToggleHud`
* `Quit`

If you try to use a command that doesn't exist, or a command you don't have access to, it will simply type into the game chat instead of running them. 

However, to patch the game we need access to `Set` command and some other extra permissions. 

# Patching Game

## Patching Methods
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

### For Windows

#### The Patcher  
This method uses the [Patcher](https://github.com/AnotherBugworm/Borderlands2Patcher)   
Which will automatically hex edit the executable and set your `ConsoleKey` (as already done in Tutorial 1)    
Run the Patcher executable and follow any prompts, there should be help information given.

#### Cheat Engine (Non-Permanent)

If you are on Windows, you can still enable all of the blocked commands using [Cheat Engine Scripts](https://github.com/MagicGonads/Borderlands-Cheat-Tables/releases/download/2/UnlockConsole.CT).

Check `Disable Console Say` and `Unlock Set Utility`.

Downloads for Cheat Engine can be found [Here](http://www.cheatengine.org/downloads.php)     
A download without installer is available for [Cheat Engine 6.6](http://www.cheatengine.org/download/CheatEngine66_NOsetup.rar)

### For Mac & Linux
Follow this [Method](https://www.reddit.com/r/Borderlands/comments/5y35js/community_patch_for_linuxand_probably_mac/)

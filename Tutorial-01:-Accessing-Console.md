# Getting Started
## Enabling the Console

The console can be enabled in the `willowconfig.ini` in:

* `documents/my games/Borderlands 'X'/willowGame/config/` and for Windows.
* `library/application support/Borderlands 'X'/willowGame/config/` for Mac.
* `share/aspyr-media/Borderlands 'X'/willowGame/config/` for Linux.

The 'X' must be replaced by either **2** or **The Pre-Sequel**, depending on which game you want to work on.
 
Once you find the file, use a text editor to access its contents. Then, use `Ctrl+F` or `Cmd+F` and find `[Engine.Console]`. Under this, you will see `ConsoleKey=` and `TypeKey=`.  
You can set these keys to any key of your choosing, however it's best to do `ConsoleKey=Tilde` and `TypeKey=Backslash`, since these keys are generally not used for anything else.  

On the QWERTY (Standard) Keyboard `Tilde` is the key left of `1` and above `TAB`, `Backlash` is the key above `Enter`, below 'Return' and right of `}]`.  

Once you've set the keys, when in-game, pressing the `ConsoleKey` will open the console with a log at the top of the screen, and pressing the `TypeKey` will open the console with just a command line at the bottom of the screen. 

## Uses and Limitations

At this point, the console can be used in a very limited way. Here are some of the commands that can be used:  
* `Shot`
* `TiledShot`
* `Stat FPS`
* `ToggleHud`
* `Quit`

If you try to use a command that doesn't exist, or a command you don't have access to, it will simply type into the game chat instead of running them. 

However, to patch the game we need access to `Set` command and some other extra permissions. 
The primary method of acquiring these permissions will be explained in [Tutorial 02: Patching Game](https://github.com/BL2CP/BLCMods/wiki/Tutorial-02:-Patching-Game) .
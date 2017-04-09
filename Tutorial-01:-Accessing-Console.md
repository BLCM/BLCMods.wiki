## Enabling the Console

The console can be enabled in the `willowconfig.ini` in `.../BORDERLANDSGAME/willowGame/config/`.    
(`...` represents `documents/my games` for Windows, `library/application support` for Mac, `share/aspyr-media` for Linux)   
`BORDERLANDSGAME` represents either `borderlands 2` or `borderlandspresequel`  
 
Use `Ctrl+F` or `Cmd+F` and find `[Engine.Console]`, under this you will see `ConsoleKey=` and `TypeKey=`.  
Set these to keys of your choosing however it's best to do `ConsoleKey=Tilde` and `TypeKey=Backslash`.  

On the QWERTY (Standard) Keyboard `Tilde` is the key left of `1` and above `TAB`, `Backlash` is the key above `Enter`, below 'Return' and right of `}]`.  

Press the `ConsoleKey` to open the console with a log at the top of the screen, and `TypeKey` to open the console with just a command line at the bottom of the screen. 

## Uses and Limitations

At this point the console can be used in a very limited way, here are some of the commands that can be used:  
- `Shot`
- `TiledShot`
- `Stat FPS`
- `ToggleHud`
- `Quit`

If you try to use other commands it will simply type into chat instead of running them.  

However, to patch the game we need access to `Set` and some extra permissions. 
The primary method of acquiring these permissions will be explained in [Tutorial 02: Patching Game](https://github.com/BL2CP/BLCMods/wiki/Tutorial-02:-Patching-Game)
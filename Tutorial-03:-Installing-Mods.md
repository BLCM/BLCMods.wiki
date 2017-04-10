## Binaries Folder

Place any mods you want to use inside the `BORDERLANDSGAME/binaries`.  
`BORDERLANDSGAME` represents the directory that your game was installed to.

## Exec Command

Launch the game and once you are at the main menu (past any loading screens) run `Exec *`.  
Where `*` is the filename of each file you installed to `Binaries`.
  
The extension must also be included (usually `.txt`, sometimes there is no extension)  
You will need to do this every time you launch the game.

## Organising Files

Since you must run an exec command on every file, it is a good idea to organise the files in a way that allows the formation of a master file; A file that will execute every other file so you only need to execute one.

This master file can be created by:
- Pasting the contents of each file onto the end of one   
(you now don't need any of the other files)   
*OR*
- Writing a file that contains (for each on a separate line) `Exec *` for each file  
(Doesn't handle files with names containing spaces or graves/tildes)   
*OR*
- Using [`ExecLoader.bat`](https://github.com/BL2CP/BLCMods/blob/master/ExecLoader.bat) to construct `Autorun`   
(Must be stored in a subfolder of `Binaries`, only for Windows)

To use `ExecLoader.bat`:

1. Download the file
1. Create a new folder inside Binaries
1. Put `ExecLoader.bat` inside it
1. Run `ExecLoader.bat`   
  This will create `Buffer` and `Data` folders.
1. Place the files you want to install inside `Data`
1. Run `ExecLoader.bat`  
  This will create `Autorun` as well as renamed copies of the files in `Data' in 'Binaries'


## Learn Modding

The next [Tutorials](https://github.com/BL2CP/BLCMods/wiki/Tutorial-04:-Dumping-Objects) will be on how modding works.
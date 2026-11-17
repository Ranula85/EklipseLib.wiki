EklipseLib requires a very specific structre to be used for the files, even though files outside this structure can be perfectly loaded using the built-in functions, it is heavily recommended not to do this since both the `TextureAtlas` and `UIPage` have some code in their Read/Write functions that assumes the structure is being used.
***
## How to organize your files?
### The recommended structure
The best way to organize your files for you to find no troubles or errors is using different folders for each thing. <br>
In the folder where the csproj is, add an `Assets` folder, this folder will contain all data needed by the scripts, each in a different subfolder:
### `Sprites`
Add your raw image files here alongside with the `TextureAtlas` xml files, you can add subfolders in here.
### `UI`
This folder must contain the `UIPage` xml files for each UI page.
### `Audio`
This folder must contain the audio files, all the files in this folder and subfolders will be considered `SFX` sounds by the `AudioManager`, to add `MUSIC` sounds, they must be placed in a subfolder called _MUSIC_

## Working outside the recommended structure
It is completely possible to work outside this structure, although unrecommended. Both `TextureAtlas` and `UIPage` xml files start with the directory of the texture or texture atlas, respectively. When generating xml files using the given functions (e.g. using the helper tool to generate these files), the path is by default set to meet the recommended structure. Changing this allows for different structures to be used. <br>
### Rules to follow
This freedom of structure still requires some rules to be followed to work properly:
- All sound files must be added from the same file, the one given to the `AudioManager` initializer.
- All music files must be contained in a subfolder called _MUSIC_ inside the audio folder.

***
**NOTE**: The helper tool assumes in some instances that the recommended structure is being used. Using a different structure for the helper might crash the program.
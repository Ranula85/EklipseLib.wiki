The helper tool was created quickly with the intention of having a way to make it easier to work with the xml files for `TextureAtlas` and `UIPage`. Because of this, it is highly unstable and meant to be used carefully (in other words, don't do weird things or it crashes)
# The Initial Command Window
The program starts in a console window where the user can write different commands:
- `? <command>`: gives more detailed info about the specified command, if no command is given, it gives you general info about all commands
- `quit`: stops the program
- `sheet <folderPath>`: Opens the directory given, finds all xml and png files in it and displays them on the console, the user is now prompted to use one of the following commands:
  - `<fileName> new`: creates a blank xml spritesheet that uses the given texture, this opens the Texture Atlas Creator Helper window
  - `<fileName> edit`: opens the given xml spritesheet to allow editing, this opens the Texture Atlas Creator Helper window
  - `<fileName> delete`: deletes the given xml file (only xml files)
  - `cancel`: goes back to the initial state of the program
- `ui <folderPath>`: Opens the directory given, finds all xml and png files in it and displays them on the console, the user is now prompted to use one of the following commands:
  - `<fileName> new`: creates a blank xml ui page that uses the given atlas xml, this opens the UI Page Creator Helper window
  - `<fileName> edit`: opens the given xml ui page to allow editing, this opens the UI Page Creator Helper window
  - `<fileName> delete`: deletes the given xml file (only xml files)
  - `cancel`: goes back to the initial state of the program
  - **NOTE**: the only reasons png files are displayed here is because it shares some code with the `sheet` command, there is use for them in the commands and trying to use them will cause a crash
***
# The Texture Atlas Creator Helper window
Using the `new` or `edit` command after the `sheet` command will open a new window. It is important to **keep the console window open while this new window is used**. <br>
In this window, you will see the full image of the TextureAtlas, along with red boxes representing the different regions. There are many available actions:
- Holding `Left Click` will create a new region on the selected area.
- Hovering over a region will show its name, pressing `Space` now will open its info, you can cycle through them with `Tab` and type in a new value, pressing `Enter` to save it.
- `Esc` closes the info box of an element.
- Pressing `.` lets you create autoregions of a given size the user must type as `X,Y`. Regions of that size will be created in the entire span of the atlas, being cut at image borders.
- Pressing `,` clears all regions
<br>
Once you are done editing the sheet, closing the editor window will prompt you (back in the console window) to choose whether or not to save the changes, typing anything but "y" discards the changes, otherwise, the window will prompt you to give the file a name (you can either add the .xml or not, it's fine either way), the file will be saved to the given folder (a subfolder created where the program is being executed)

# The UI Page Creator Helper window
Using the `new` or `edit` command after the `ui` command will open a new window. It is important to **keep the console window open while this new window is used**. <br>
In this window, you will see the current layout of the UI, there are many available actions:
- Hovering over any element will show its name, you can drag elements with `Left Click` to move them and `Right Click` to delete them.
- Add new ones with the buttons on the right of the screen (this gray space is outside the UI itself).
- See their info by pressing `Space` while hovering over one, you can then cycle through them with `Tab` and type in a new value, pressing `Enter` to save it.
- `Esc` closes the info box of an element.
- Pressing `.` lets you change the window size (first press to change X size, press again to change Y size, press again to stop changing, `Enter` to save changes)
- Pressing `,` lets you type the name of a region of the atlas, pressing `Enter` will create a panel with that texture.
- Pressing `Right Alt` reloads the UI Page, discarding all changes.
- While inspecting a Button, `Alt + Left Click` a Label/Panel to assing it to the Button and `Alt + Right Click` the Button to unassign them (the second one works without inspecting the Button).
- While inspecting an element, `Ctrl + Left Click` to only drag it and not everything else the mouse is touching.
<br>
Once you are done editing the UI, closing the editor window will prompt you (back in the console window) to choose whether or not to save the changes, typing anything but "y" discards the changes, otherwise, the window will prompt you to give the file a name (you can either add the .xml or not, it's fine either way), the file will be saved to the given folder (a subfolder created where the program is being executed)
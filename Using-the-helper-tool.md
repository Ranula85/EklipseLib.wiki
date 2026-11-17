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

# The Texture Atlas Creator Helper window
Using the `new` or `edit` command after the `sheet` command will open a new window. It is important to **keep the console window open while this new window is used**. <br>
[missing info about the window]

# The UI Page Creator Helper window
Using the `new` or `edit` command after the `ui` command will open a new window. It is important to **keep the console window open while this new window is used**. <br>
[missing info about the window]
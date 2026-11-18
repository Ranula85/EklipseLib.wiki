This wiki page aims to give information about the different classes this framework includes.
# Texture-Related Classes
## TextureRegion
This class holds the information about a rectangle region of a given texture.<br>
Variables:
- `Texture` (`Raylib.Texture2D`): the texture the region is based on.
- `Rect` (`Raylib.Rectangle`): the rectangular region of this texture that is used by this class.<br>

Methods/Others:
- `Size`: returns a `Vector2` with the size of the region.
- `Equals()`: checks if 2 `TextureRegion`'s are the same (comparing their rectangles and textures) [Note: for this method to return `true`, both `TextureRegion`'s must use the same texture ID, i.e, they must be created using the same texture instance]
- `Equivalent()`: checks if 2 `TextureRegion`'s are the same (comparing only their rectangles) [Note: this method will return `true` even if the textures are different images, only use this if it is certain that both regions exist in the same `TextureAtlas`]
## Sprite
A derivative from `TextureRegion` that includes information about how to be drawn.<br>
New Variables:
- `Scale` (`Vector2`): scales the sprite.
- `Rotation` (`float`): rotates the sprite around the `Origin` (this is counted in degrees and goes clockwise)<br>

Methods/Others:
- `Size`: returns a `Vector2` with the size of the region, considering the `Scale`.
- `Origin`: returns a `Vector2` that points at the center of the sprite.
- `Equals()`: same as before, but checking `Scale` and `Rotation` too.
- `Equivalent()`: same as before, but checking `Scale` and `Rotation` too.
## TextureAtlas
This class works as a collection of many `TextureRegion`'s of a same texture.<br>
Variables:
- `Texture` (`Raylib.Texture2D`): the texture used in the atlas.
- `Regions`(`Dictionary<string, TextureRegion>`): the list of all regions associated to a name.<br>

Methods/Others:
- `AddRegion()`, `GetRegion()`, `GetRegionName()`, `RemoveRegion()` and `Clear()`: self-descriptive. All of them except `Clear()` require a `string name` to be given. `AddRegion()` also requires `x, y, w, h` (all `int`'s) parameters or a `Rectangle rect` parameter.
- `ReadFromFile()` [static]: returns the `TextureAtlas` stored in the given xml file.
- `WriteToFile()` [static]: writes the given `TextureAtlas` in a file in the given location.
- `Dispose()`: clears regions and unloads textures.
# UI-Related Classes
## UI Page
This class is the UI counterpart to the `TextureAtlas`. It holds all `UIElement`'s associating them to a name, and can be Read/Written from xml files.<br>
Variables:
- `uiAtlas` (`TextureAtlas?`): the atlas used by the elements of this UI Page.
- `OGSize` ('Vector2') and `Scale` (`int` [private set]): the original scale the UI was built for (defaults to 500,500) and the scale to which it is being displayed.
- 'Background' (`Raylib.Color`): the bg color of this page.
- `uiElements` (`Dictionary<string, UIElement>`): the list of all UiElements associated to a name.<br>

Methods/Others:
- `Draw()` and `Update()`: displays all ui elements and updates elements that depend on time/input (like buttons)
- `PageResized()`: use this method to change `Scale`. This method resizes every UI component to fit the new scale.
- `ReadFromFile()` and `WriteToFile()`: given a path / UIPage and path, it reads/writes the xml holding the information for a UIPage.
- `Dispose()`: Disposes of the atlas, clears all ui elements and unloads all fonts and textures used by these.
## UIElement
An abstract class used by the different elements.<br>
Variables:
- `Position` (`Vector2`): the ui position to place this element in.
- `Color` (`Raylib.Color`): the color of buttons and texts / a tint given to the sprite in panels.
- `IsChild` (`bool`): default is false, used by elements that are controlled by others (like button texts/images).<br>
There is also an empty `Draw` method.
### Label
Derives from `UIElement`, holds information about text labels.<br>
Variables and methods:
- `Text` (`string`): the text the label displays.
- `TextSize` and `Spacing` (`int`'s): tell the label how big to draw the text and how spaced apart letters should be.
- `TextFont` (`Raylib.Font`): the font used by this text.
- `Draw()`: draws the label, if the label is a child, it won't be drawn (it is handled by the parent element)
### Panel
Derives from `UIElement`, holds information about sprite panels.<br>
Variables and methods:
- `Sprite` (`Sprite`): the sprite used by the panel.
- `Draw()`: draws the panel, if the panel is a child, it won't be drawn (it is handled by the parent element)
### Button
Derives from `UIElement`, holds information about buttons.<br>
Variables:
- `Enabled` (`bool`): whether or not the button's logic works, a disabled button changes its color to `DisabledColor`.
- `Size` (`Vector2`): the size of the rectangle this button occupies.
- `ButtonText` (`Label?`): optional label to assign to this button, the constructor will make the given Label a child.
- `Image` (`Panel?`): optional panel to assign to this button, the constructor will make the given Panel a child.
- `BorderColor` (`Raylib.Color`): the color for the borders of the button.
- `DisabledColor` (`Raylib.Color`): the color used when the button is not enabled.
- `HoveringHighlights` (`bool`): whether or not to give a slight dark tint to the button when the cursor is over it. <br>

Methods and events:
- `SetEvents()`, `Held()`, `Clicked()`, `Hovered()`: internal methods that set up the event structure for buttons.
- `Hover [event]: triggers every frame the cursor is hovering over the button.
- `Hold [event]`: triggers every frame left click is pressed down while hovering over the button.
- `Press [event]`: triggers once after pressing and releasing left click while hovering over the button.
- `Draw()`: draws the button rectangle with its `Color`, a border around it with its `BorderColor`, and its child `Label` and `Panel`, if it has them.
# Audio-Related Classes
## MUSIC and SFX
Twin classes that hold a music sound or a sfx sound.<br>
Common variables and methods:
- `Path` (`string` [only get]): the path to the file where the audio file is.
- `Volume` and `Pitch` (`float`'s): control the volume and pitch the audio is played with.
- `Pause()`, `Resume()` and `Stop()`: pauses, resume and stop the sound, respectively. <br>

The `Play()` method is different in each class:
- `SFX.Play(float volumeMod = 1, float pitchMod = 1)`: plays the sfx with the given volume modifier and pitch modifier.
- `MUSIC.Play(float volumeMod = 1, float pitchMod = 1, float time = 0)`: plays the music with the given volume modifier and pitch modifier and starting at the given time. <br>

`MUSIC` also includes a `Loops` variable of type `bool` that controls whether or not the music should start again after finishing.

## AudioManager
This class holds all of the SFX and MUSIC instances and controls all of the sounds being played.<br>
Variables:
- `static Instance`: the way to access the `AudioManager`.
- `MasterVolume`, `MusicVolume`, `SfxVolume` and `Pitch` (`float`'s): volumes are bounded in [0,1], normal pitch is 1.
- The dictionaries for sfxs `sfx`, musics `music` and musics playing that have looping `LoopPlaying`.<br>

Methods:
- `Initialize(string path)` [static]: must be called when initializing the game, `path` is the path to the folder where all sounds are stored (`Assets/Audio` if the recommended file structure is being followed)
- `AddSFX()`, `AddMusic()`, `RemoveSound()`, `ClearMusic()`, `ClearSFX()`, `PlaySFX(string name, bool variation = false)`, `PlayMusic(string name, float time = 0)`, `PauseSound()`, `ResumeSound()`, `StopSound()`: self-descriptive, all of them (except the `Clear()` ones) require a `string name` to be given, the first 2 also require a `SFX` or `MUSIC` instance to be given.
- `Update()`: must be called every frame, checks if the loopings musics finished and restarts them if so.
# The `Scene` class
The scene class is, as of now, relatively optional. It currently acts as a wrapper for the UI Page and some useful methods for it.<br>
It has a `UIPage Page` [only get] variable and the following methods:
- `Update()`: udpates the ui page.
- `Draw()`: draws the ui page after refreshing the screen using the ui background color.
- `ChangePage(UIPage newPage)`: disposes of the old page and sets `newPage` as the new page for the ui, scaling it down until if fits in the screen (only if needed).<br>

This is the least complete class yet, in the future plans, this will include all the information about existing entities in a world space and a physics system.
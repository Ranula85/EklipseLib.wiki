This wiki page aims to explain the structure XML files for `TextureAtlas`'s and `UIPage`'s must follow
# The `TextureAtlas` XML File
This kind of XML File uses the following structure:
- A header with the xml version and encoding.
- An initial root element called `TextureAtlas`
- An element called `Texture` with the value being the relative path to the texture the atlas uses. (`Assets/Sprites/img.png` if the recommended structure is being used)
- An element called `Regions` that stores all `Region` elements.
- Each `Region` element must have the following attributes:
  - `name` for the name given to the region in the atlas.
  - `x`, `y`, `w` and `h` for the x and y position of the top-left corner of the region, and the width and height of the region. <br>

The following is an example of a valid XML file for a `TextureAtlas`:

	<?xml version="1.0" encoding="utf-8" ?>
	<TextureAtlas>
		<Texture>Assets/Sprites/test.png</Texture>
		<Regions>
			<Region name="Sprite1" x="0" y="0" w="100" h="100"></Region>
			<Region name="Sprite2" x="100" y="0" w="50" h="50"></Region>
		</Regions>
	</TextureAtlas>

# The `UIPage` XML File
This kind of XML File uses the following structure:
- A header with the xml version and encoding.
- An initial root element called `UIPage`
- An element called `Size` with the value being the size of the UIPage (given as WIDTH,HEIGHT)
- An element called `Atlas` with the value being the relative path to the `TextureAtlas` the page uses. (`Assets/Sprites/atlas.xml` if the recommended structure is being used)
- An element called `BgColor` with 3 attributes `R`, `G` and `B` being the color (given in RGB) for the background of the ui page
- An optional element called `Labels` that holds all `Label` elements:
- Each `Label` element must meet the following structure:
  - Have attributes `name` for the name, `x` and `y` for the position and `text` for the text displayed in the label.
  - Have a sub-element called `Color` with the value being the color of the Label (expressed as R,G,B)
  - An optional `Settings` sub-element with attributes `size` for the text size, `spacing` for the spacing and `font` for the font used (`Default` uses the generic font, giving a relative path looks for a font file in that path and loads it if it is found)
- An optional element called `Panels` that holds all `Panel` elements:
- Each `Panel` element must meet the following structure:
  - Have attributes `name` for the name, `x` and `y` for the position and `texture` for the name given in the `TextureAtlas` to the region used by the panel.
  - Have a sub-element called `Color` with the value being the color of the Label (expressed as R,G,B)
  - An optional `Settings` sub-element with attributes `scale` for the scale of the panel (expressed as X,Y) and `rotation` for the rotation the panel has.
- An optional element called `Buttons` that holds all `Button` elements:
- Each `Button` element must meet the following structure:
  - Have attributes `name` for the name, `x`, `y` for the position and `w`, `h` for the size of the button.
  - Have a sub-element called `Color` with the value being the color of the Label (expressed as R,G,B)
  - An optional `Settings` sub-element with attributes `highlight` for the `HoveringHighlights` bool in the button (this value must be `true` or `false`), and `borderColor` for the color of the borders (expressed as R,G,B)
  - An optional `Label` element with the value being the name given to a label element that you want to assign to this button.
  - An optional `Sprite` element with the value being the name given to a panel element that you want to assign to this button.<br>

The following is an example of a valid XML file for a `UIPage`:

	<?xml version="1.0" encoding="utf-8" ?>
	<UIPage>
		<Size>1200,800</Size>
		<Atlas>Assets/Sprites/test_atlas.xml</Atlas>
		<BgColor R="100" G="100" B="255"></BgColor>

		<Labels>
			<Label name="Label1" x="100" y="50" text="This is a label">
				<Color>255,0,0,255</Color>
				<Settings size="50" spacing="5" font="Default"/>
			</Label>
			<Label name="Label2" x="200" y="100" text="Wide">
				<Color>255,255,0,255</Color>
				<Settings size="60" spacing="10" font="Default"/>
			</Label>
		</Labels>

		<Panels>
			<Panel name="Panel1" x="400" y="600" texture="Sprite1">
				<Color>255,255,255,255</Color>
				<Settings scale="1,1" rotation="0"/>
			</Panel>
		</Panels>
	
		<Buttons>
			<Button name="Button1" x="600" y="500" w="100" h="100">
				<Color>100,0,0,255</Color>
				<Settings highlight="true" borderColor="0,0,0"/>
				<Label>Label2</Label>
			</Button>
			<Button name="Button2" x="800" y="50" w="100" h="100">
				<Color>0,100,0,255</Color>
				<Settings highlight="true" borderColor="255,255,255"/>
				<Sprite>Panel1</Sprite>	
			</Button>
		</Buttons>
	</UIPage> 
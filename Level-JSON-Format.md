**Spoiler warning:** This file documents every object in the game. If you want
to experience the puzzles as they were intended, play the game before reading.

___

See `level_demo.json` for an example level that creates every type of rectangle.

<b>Note:</b> All level data and associated recordings is loaded from Java
resources. In this document, "path" refers to a resource path which can
be passed to
[Class.getResource(String)](https://docs.oracle.com/javase/8/docs/api/java/lang/Class.html#getResource-java.lang.String-).
Newly created levels have to be put inside the `jar` file in order to be
found by the program.

### Name, width, height

Every level must have a `name`, `width`, and `height` field. The width/height
are actually the size of the play area, not the window; the window is a little
bigger to accommodate its title bar and other decorations.

<table>
	<tr>
		<td>name</td>
		<td>Level title</td>
	</tr>
	<tr>
		<td>width</td>
		<td>Initial level width</td>
	</tr>
	<tr>
		<td>height</td>
		<td>Initial level height</td>
	</tr>
</table>

<details>
	<summary>Example</summary>
	
```
{
	"name": "Hello World!",
	"width": 800,
	"height": 500,
	"solution": "/solution.rec",
	...
}
```
</details>

### Optional fields

`solution`: path to a recording file which will be used to replay the puzzle's
solution.

`newTitle`: path to the level to use as the title screen.

`popup`: message to display in a popup dialog box when the level is loaded for
the first time.

### Rectangles

A level's rectangles are declared in the `movingRectangles`, `walls`, `areas`,
and `hints` fields. Each of these fields corresponds to a list of rectangle
objects of its type.

<details>
	<summary>Example</summary>
	
```
{
	...
	"movingRectangles": [
		...
	],
	"walls": [
		...
	],
	"areas": [
		...
	],
	"hints": [
		...
	]
}
```
</details>

Every rectangle must fill the `type`, `x`, `y`, `width`, and `height` fields
Additionally, it must contain data for any unique attributes listed below. This
data corresponds to the values taken by a rectangle's `@JsonCreator` constructor.

**Note:** (0, 0) is at the top left corner of the window. Each rectangle's
(x, y) position is the top left corner of that rectangle. Accordingly, the
direction of increasing *y* is downwards.

Areas are special rectangles that apply an effect to all Moving Rectangles that
are touching them.

Switch Rectangles and Switch Areas are paired by their key. Whenever a Switch
Area has a Moving Rectangle inside it, all Switch Rectangles that shares its key
will be enabled. Otherwise, all those Switch Rectangles will be disabled.

<p align="center"><b>All rectangles</b></p>
<table>
	<tr>
		<td>type (string)</td>
		<td>Identifier for type of rectangle</td>
	</tr>
	<tr>
		<td>x (int)</td>
		<td><i>x</i> position</td>
	</tr>
	<tr>
		<td>y (int)</td>
		<td><i>y</i> position</td>
	</tr>
	<tr>
		<td>width (int)</td>
		<td>Width in the <i>x</i> dimension</td>
	</tr>
	<tr>
		<td>height (int)</td>
		<td>Height in the <i>y</i> dimension</td>
	</tr>
</table>

#### movingRectangles

<p align="center"><b>Moving Rectangle</b></p>
<table>
	<tr>
		<td><i>Description</i></td>
		<td>Can be pushed around or controlled by the player</td>
	</tr>
	<tr>
		<td>type</td>
		<td>MovingRectangle</td>
	</tr>
	<tr>
		<td>color (string)</td>
		<td>One of BLACK, BLUE, GRAY, GREEN, ORANGE, RED, or PLAYER
			(dark blue usually used for a controllable rectangle)</td>
	</tr>
	<tr>
		<td>controlledByPlayer (boolean)</td>
		<td>(Optional) Set to "true" to enable player control</td>
	</tr>
</table>
<p align="center"><b>Switch Rectangle</b></p>
<table>
	<tr>
		<td><i>Description</i></td>
		<td>Moving Rectangle that can have its collision with other
			Moving Rectangles turned on or off
			<br><b>Inherits all non-type properties from Moving
			Rectangle (see above)</b></td>
	</tr>
	<tr>
		<td>type</td>
		<td>SwitchRectangle</td>
	</tr>
	<tr>
		<td>key (string)</td>
		<td>Value used to pair this with Switch Areas</td>
	</tr>
</table>

<details>
	<summary>Example</summary>
	
```
{
	"type": "MovingRectangle",
	"controlledByPlayer": "true",
	"x": 250,
	"y": 470,
	"width": 20,
	"height": 20,
	"color": "PLAYER"
}
```
</details>

#### wallRectangles

<p align="center"><b>Wall Rectangle</b></p>
<table>
	<tr>
		<td><i>Description</i>
		<td>Immovable wall</td>
	</tr>
	<tr>
		<td>type</td>
		<td>WallRectangle</td>
	</tr>
	<tr>
		<td>resizeBehavior (string)</td>
		<td>One of STAY or PREVENT:
			<ul>
				<li>STAY: does not interact with window edges
				<li>PREVENT: stops window edge from passing
					through it
			</ul>
		</td>
	</tr>
</table>

<details>
	<summary>Example</summary>
	
```
{
	"type": "WallRectangle",
	"x": 0,
	"y": 0,
	"width": 800,
	"height": 10,
	"resizeBehavior": "STAY"
}
```
</details>

#### areas

<p align="center"><b>Antigravity Area</b></p>
<table>
	<tr>
		<td><i>Description</i></td>
		<td>Disables Moving Rectangle's gravity while touching</td>
	</tr>
	<tr>
		<td>type</td>
		<td>AntigravityArea</td>
	</tr>
</table>
<p align="center"><b>Goal Area</b></p>
<table>
	<tr>
		<td><i>Description</i></td>
		<td>Load the next level after a controllable Moving Rectangle has
			been touching this for a long enough time</td>
	</tr>
	<tr>
		<td>type</td>
		<td>GoalArea</td>
	</tr>
	<tr>
		<td>nextLevel (string)</td>
		<td>Path to the next level's JSON</td>
	</tr>
	<tr>
		<td>hasParticles (boolean)</td>
		<td>Whether to display a particle explosion and sound effect on
			level completion</td>
	</tr>
</table>
<p align="center"><b>Grow Area</b></p>
<table>
	<tr>
		<td><i>Description</i></td>
		<td>Grow a smaller Moving Rectangle until it is as wide/tall as
			this</td>
	</tr>
	<tr>
		<td>type</td>
		<td>GrowArea</td>
	</tr>
	<tr>
		<td>xGrowth (int)</td>
		<td>Rate to increase width in pixels/frame</td>
	</tr>
	<tr>
		<td>yGrowth (int)</td>
		<td>Rate to increase height in pixels/frame</td>
	</tr>
</table>
<p align="center"><b>Image Area</b></p>
<table>
	<tr>
		<td><i>Description</i></td>
		<td>Display an image<br><b>Note: Does not need a width or height,
			they are taken from the image</b></td>
	</tr>
	<tr>
		<td>type</td>
		<td>ImageArea</td>
	</tr>
	<tr>
		<td>source (string)</td>
		<td>Path to image to display</td>
	</tr>
	<tr>
		<td>imitatedArea (Area)</td>
		<td>Area object which this will imitate the effects of. The
			imitated Area does not need x, y, width, or height
			values.</td>
	</tr>
</table>
<p align="center"><b>Shrink Area</b></p>
<table>
	<tr>
		<td><i>Description</i></td>
		<td>Shrink a larger Moving Rectangle until it is as wide/tall as
			this</td>
	</tr>
	<tr>
		<td>type</td>
		<td>ShrinkArea</td>
	</tr>
	<tr>
		<td>xShrink (int)</td>
		<td>Rate to decrease width in pixels per frame</td>
	</tr>
	<tr>
		<td>yShrink (int)</td>
		<td>Rate to decrease height in pixels per frame</td>
	</tr>
</table>
<p align="center"><b>Switch Area</b></p>
<table>
	<tr>
		<td><i>Description</i></td>
		<td>Enable or disable paired Switch Rectangles</td>
	</tr>
	<tr>
		<td>type</td>
		<td>SwitchArea</td>
	</tr>
	<tr>
		<td>color (string)</td>
		<td>One of TRANSLUCENT_BLUE, TRANSLUCENT_GREEN,
			TRANSLUCENT_ORANGE, TRANSLUCENT_PINK, TRANSLUCENT_RED,
			or TRANSLUCENT_YELLOW
			<br>The color is usually chosen to match the Switch
			Rectangles which this is paired with</td>
	<tr>
		<td>key (string)</td>
		<td>Value used to pair this with Switch Rectangles</td>
	</tr>
</table>

<details>
	<summary>Example</summary>
	
```
{
	"type": "GrowArea",
	"x": 0,
	"y": 430,
	"width": 20,
	"height": 50,
	"xGrowth": 0,
	"yGrowth": 1
}
```
</details>

#### hints

These rectangles become visible when the player requests a hint. They are
invisible otherwise and always intangible.

<p align="center"><b>Hint Rectangle</b></p>
<table>
	<tr>
		<td><i>Description</i></td>
		<td>Become visible to the player when they press the hint
			button</td>
	</tr>
	<tr>
		<td>type</td>
		<td>HintRectangle</td>
	</tr>
	<tr>
		<td>color (string)</td>
		<td>One of BLACK, BLUE, GRAY, GREEN, ORANGE, RED, PLAYER (dark
			blue usually for the player), TRANSLUCENT_BLUE,
			TRANSLUCENT_GREEN, TRANSLUCENT_ORANGE, TRANSLUCENT_PINK,
			TRANSLUCENT_RED, or TRANSLUCENT_YELLOW
			<br>The color is usually chosen to match the Moving
			Rectangle or Area it is meant to represent</td>
	</tr>
</table>

<details>
	<summary>Example</summary>
	
```
{
	"type": "HintRectangle",
	"x": 440,
	"y": 460,
	"width": 30,
	"height": 30,
	"color": "GREEN"
}
```
</details>

### Attaching areas to rectangles

Rectangles can optionally have an `attachments` field that corresponds to areas
which should remain stuck to the rectangle as it moves. Each attachment object
requires an `area` field with an area object and an `options` field that
describes how the area is attached.

Attached areas do not need to include fields for their `x` and `y` position
because these will be inherited from the rectangle. If a width/height option is
used, the area similarly does not need to include a field for its `width` and/or
`height`.

The options should include exactly one directional option and any number of
width/height options.

#### Directional options

<table>
	<tr>
		<td>GLUED_NORTH</td>
		<td>Area remains stuck on top of the rectangle</td>
	</tr>
	<tr>
		<td>GLUED_SOUTH</td>
		<td>Area remains stuck on the bottom  of the rectangle</td>
	</tr>
	<tr>
		<td>GLUED_WEST</td>
		<td>Area remains stuck to the left of of the rectangle</td>
	</tr>
	<tr>
		<td>GLUED_EAST</td>
		<td>Area remains stuck to the right of the rectangle</td>
	</tr>
</table>

#### Width/height options

<table>
	<tr>
		<td>SAME_WIDTH</td>
		<td>Area will keep its width equal to the rectangle's width</td>
	</tr>
	<tr>
		<td>SAME_HEIGHT</td>
		<td>Area will keep its height equal to the rectangle's height</td>
	</tr>
</table>

<details>
	<summary>Example</summary>
	
```
{
	"type": "MovingRectangle",
	...
	"attachments": [
		{
			"area": {
				"type": "GrowArea",
				"width": 60,
				"xGrowth": 1,
				"yGrowth": 0
			},
			"options": ["GLUED_WEST", "SAME_HEIGHT"]
		},
		{
			"area": {
				"type": "ShrinkArea",
				"height": 10,
				"xShrink": 1,
				"yShrink": 0
			},
			"options": ["GLUED_NORTH", "SAME_WIDTH"]
		}
	]
}
```
</details>
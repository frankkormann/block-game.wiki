A level pack is a `zip` file which contains external level files and solution
recordings, images, etc. used in this levels. The game can load this instead of
the default levels that it comes with.

### Level loading process

When the game starts, it reads the savedata value `title_screen` and loads the
level path contained within it. If there is nothing saved there, it will load
`title_0.json`. Therefore, a level pack should contain a level called
`title_0.json` as its first level (or title screen).

When the player activates a Goal Area, the game will load the level path in its
`nextLevel` field as described in
[Level JSON Format](https://github.com/frankkormann/block-game/wiki/Level-JSON-Format).

### Adding levels

Levels are read from `json` files as described in
[Level JSON Format](https://github.com/frankkormann/block-game/wiki/Level-JSON-Format).
Simply include these `json` files in the `zip`.

### Enabling level select menu

The level select menu will be available when the savedata value
`level_select_unlocked` contains `true`. This value can be manipulated by a level
when it is loaded through the `storeValues` field.

You must also create a `level_select_index.json` file as described in
[Level Select Index Format](https://github.com/frankkormann/block-game/wiki/Leve-Select-Index-Format).

### Extra files

Any extra files referred to by levels, such as solution recordings or images,
must also be included in the `zip`. When referring to these files, all paths are
relative to the `zip`'s root.

### Loading a level pack

Pass the path to the `zip` file as a command-line argument when running the game.
For example, if your level pack is located at `C:\MyLevels.zip`, run
`"resizer 1.0.jar" C:\MyLevels.zip`.
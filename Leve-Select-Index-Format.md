The level select index is used by the level select menu to display each level's
name and whether is has been beaten or not. It also lets the user load a
specific level.

### File name and location

The file must be named `level_select_index.json`. It must be directly inside the
zip file--not inside a subdirectory.

### Structure

The level select index is composed of any number of Worlds which each can
contain any number of Levels.

<b>World</b>

A World looks like a string name paired with a list of Levels.

<details open>
	<summary>Example</summary>

```
"World 1": {
	(level 1),
	(level 2),
	...
}
```
</details>

<b>Level</b>

A Level looks like a string name paired with a path to that level and the level
number.

The path is used to locate the file to load for the Level. It should be relative
to the root of the zip file.

The level number is used to track whether each level has been beaten/visited or
not. It should match the number in the level file pointed to by the path and each
level should have a unique number. Due to technical constraints, it must be
within the range [0, 63].

<details open>
	<summary>Example</summary>

```
"1-1: Hello!": {
	"path": "/level_1-1.json",
	"number": 0
}
```
</details>

### Full example

This will create a level select menu with this structure:

```
World 1
 | 1-1: Level name #1
 | 1-2: level name #2
World 2
 | 2-1: Hello
 | 2-2: World!
World 3
 | 3-1: Creative level name
 | 3-2: Yet another level
```

```
{
	"World 1": {
		"1-1: Level name #1": {
			"path": "/level_1-1.json",
			"number": 0
		},
		"1-2: Level name #2": {
			"path": "/level_1-2.json",
			"number": 1
		}
	},
	"World 2": {
		"2-1: Hello": {
			"path": "/level_2-1.json",
			"number": 3
		},
		"2-2: World!": {
			"path": "/level_2-2.json",
			"number": 4
		}
	},
	"World 3": {
		"3-1: Creative level name": {
			"path": "/level_3-1.json",
			"number": 5
		},
		"3-2: Yet another level": {
			"path": "/level_3-2.json",
			"number": 6
		}
	}
}
```
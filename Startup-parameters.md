You can start `d2tm` (`d2tm.exe` on Windows) with one or more parameters.

Usage:

```
d2tm[.exe] [-windowed] [-screenWidth <width>] ...
```

Multiple params can be given at once.

**Example**

```
d2tm.exe -nosound -windowed
```

Runs the game windowed with all audio (sound effects and music) disabled.

Run `d2tm --help` to print the full list from the game itself.

## Graphics

`-windowed` - run in a window instead of fullscreen

`-fullscreen` - run fullscreen instead of windowed

`-screenWidth <value>` - width of the screen / window (minimum 800)

`-screenHeight <value>` - height of the screen / window (minimum 600)

## Sound / Music

`-nosound` - disable all audio (sound effects and music)

`-nomusic` - disable music only; sound effects stay enabled

## Experimental

`-game <filename>` - run with a specific rules file instead of `game.ini`

## Other

`-autopause` - pause the game when the window loses focus

## Debugging

`-debug` - run in debug mode

`-debug-units` - draw extra debug information on units

`-noai` - disable all player AI

`-oneai` - disable all player AI except one

`-nowormai` - disable the sandworm AI

`-noreinforcements` - do not spawn reinforcements during campaign missions

`-noairest` - disable the initial delay before player AI becomes active

`-usages` - draw the count of units, structures, projectiles and particles in use vs. available during gameplay

## Help

`--help` - print the parameter list and exit

There are several startup flags available to start `d2tm.exe` with.

Usage is:
```
d2tm.exe -<flag> ...
```

Multiple flags can be given at once.

**Example usage**

```
d2tm.exe -nosound -windowed
```

This runs the game, without sounds enabled and in windowed mode.

## Available flags

`windowed` - run in Windowed mode

`nosound` - no sounds enabled

`nomusic` - no music enabled, sound effects remain enabled

`game <filename>` - run the game with a specific rules file (when not specific, default, it is `game.ini`)


### Flags used for debugging
`noai` - disable AI behavior

`oneai` - only enable one AI

`noreinforcements` - do not spawn reinforcements during campaign missions

`usages` - this draws the amount of units, structures, projectiles and particles in use vs available during gameplay


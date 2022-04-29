Currently there is no options or config screen in-game.

You *can* change the resolution by opening the `settings.ini` file (which is in the directory of `d2tm`).

Go to section `[SETTINGS]`.

Example:
```
[SETTINGS]
#Uncomment to hard set resolution, keep commented to use auto-detection
ScreenWidth=800
ScreenHeight=600
#this flag is not yet supported
MP3Music=false
```

Change `ScreenWidth` and `ScreenHeight` to your desired needs.

If the game is unable to use the screen resolution the game will not be able to boot. With an error window like:

![image](https://user-images.githubusercontent.com/1332066/132581966-1b469121-d2f9-4117-bca3-df8e6df90164.png)

You can see the reasons for that in the `log.txt` file:
```
\\-------------------
\\Dune II - The Maker
\\-------------------
\\
\\-------------------
\\Version information
\\-------------------
6|INFO|VERSION|Version 0.6.0, Compiled at Sep  7 2021 , 23:14:30|Initializing
7|INFO|SETUP|Fullscreen mode|Initializing
\\-------
\\Allegro
\\-------
125|INFO|ALLEGRO|Allegro 4.2.2, MinGW32|SUCCESS|Allegro init
....snip....
349|INFO|ALLEGRO|Resolution 1234x776 loaded from ini file.|Resolution from ini file
2318|INFO|ALLEGRO|Setting up 1234x776 resolution from ini file.|Custom resolution from ini file.
2320|INFO|ALLEGRO|Commencing|Autodetecting resolutions
2677|INFO|ALLEGRO|Failed to initializ graphics mode.|FAILED|Initializing graphics mode (fullscreen)
```

You can try running in `windowed` mode if you believe the resolution is correct. Windowed mode supports different screen resolutions than fullscreen mode (see currently supported resolutions in [cScreenInit.cpp](https://github.com/stefanhendriks/Dune-II---The-Maker/blob/master/utils/cScreenInit.cpp#L29 "Supported resolutions array")).


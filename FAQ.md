# Game does not start (Windows 10)
Symptoms:
- using `windowed.bat` you get "Failed to initialize graphics mode"
- when starting `d2tm.exe` you get to see a menu, usually at the top right
   - mouse does not seem to respond

Possible solutions:
- Change the game's resolution in `game.ini` , [read here how to do that](https://github.com/stefanhendriks/Dune-II---The-Maker/wiki/Changing-screen-resolution)
- Open executable properties; then tab Compatibility. Change high DPI settings => Override high DPI scaling behavior. Apply settings and try running again.

[See also this GH ticket](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/314)
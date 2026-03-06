# How do I save/load the game?
Saving/Loading is not implemented yet.

## Workaround

For now, if you want to go to a next mission you can use the debug keys to quickly win a mission, or instantly jump to the last mission.

- Hold down `TAB` and `F1` to jump to mission 9.
- Hold down `TAB` and `F2` to win mission.

[Here are all debug keys listed](https://github.com/stefanhendriks/Dune-II---The-Maker/wiki/Controls#debug-mode-keys).


# Game does not start (Windows 10) (version 0.7.0 or lower)
## Symptoms
- using `windowed.bat` you get "Failed to initialize graphics mode"
- when starting `d2tm.exe` you get to see a menu, usually at the top right
   - mouse does not seem to respond

## Possible solutions
- Change the game's resolution in `settings.ini` , [read here how to do that](https://github.com/stefanhendriks/Dune-II---The-Maker/wiki/Changing-screen-resolution)
- Open executable properties; then tab Compatibility. Change high DPI settings => Override high DPI scaling behavior. Apply settings and try running again.

[See also this GH ticket](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/314)

# Does it run on Linux/Mac OS?
Currently D2TM runs natively on Windows. You might be able to run it on Wine. But do note that D2TM is a 32 bit application at the moment. There is work being done to upgrade the internal libraries so that D2TM can (also) become cross-platform.

See also [this](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/58) and [this](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/57) ticket.
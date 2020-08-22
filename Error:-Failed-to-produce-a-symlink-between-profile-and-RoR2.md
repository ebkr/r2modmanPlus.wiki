### Haven't been able to run once:

1. Make sure r2modman isn't installed in the Risk of Rain 2 folder.
2. Move both off the ExFAT drive.
3. Re-format the drive that's in ExFAT.
4. Switch to Legacy Mode in the manager's settings.
    - This does however stop syncing between Risk of Rain 2 and your Profile, which results in the *Config Editor* being disabled.
    - Some mods may not work in Legacy Mode.

For the most part, if you keep the manager and the game on your C:\ drive, everything should go smoothly.

### Have ran previously with r2modman:
It's likely that something is still using the winhttp.dll file, which causes this error.

1. Disable Razer Cortex (if installed).
2. Manually delete the winhttp.dll file in the Risk of Rain 2 folder.
3. If neither of these work, restart your computer.
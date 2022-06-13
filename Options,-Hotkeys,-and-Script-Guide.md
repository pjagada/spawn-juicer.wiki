# Options, Hotkeys, and Script Guide

## Options - `2_options.ahk`
* `SEED` - string - this is the seed that the `SeedChange` script uses to change the seed in atum for all instances.
* `toggleSprint` - boolean - whether or not you want the `ToggleSprintHitboxes` script to toggle your sprint (will not do anything if you use hold sprint).
* `hitboxes` - boolean - whether or not you want the `ToggleSprintHitboxes` script to toggle your hitboxes.
* `TTS_speed` - integer - how fast you want the TTS person to speak (1 is the slowest).
* `hotkeyCooldown` - integer - how many milliseconds the script will wait after getting a hotkey input before registering further inputs (useful for if you accidentally double tap a hotkey so it doesn't break everything)
* `unpauseOnSwitch` - boolean - if this is true, the macro will automatically unpause an instance when you get switched to it
* `fullscreen` - boolean - all resets are windowed anyways, but if this is enabled, you will be fullscreened when you switch to an instance
* `playSound` - boolean - this will play a windows sound whenever a spawn is ready and you are switched to an instance. If you want a custom sound, add a file called `spawnready.mp3` in the macro folder.
* `disableTTS` - boolean - this will disable the "ready" that is played when the macro starts
* `fullScreenDelay` - integer - this is a millisecond delay that you should increase if you have fullscreening issues
* `restartDelay` - integer - if you checked the `instanceNumber.txt` files in all your instances and are still getting the startup error about it, increase this
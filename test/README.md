# Smooth City 0.5.9, test version

Fixes skipping and stutter that happens with V Sync on. On some PCs Windows reports late when a picture was shown, and the game engine's clock then stalls and jumps. This version replaces V Sync with a frame limit at the screen's refresh rate, so the clock stays right. It has not been run in the game yet.

**Without installing anything:** turning V Sync off in the game's settings has the same effect.

**Install:** close the game, download [SmoothCity-0.5.9-test.zip](https://github.com/Superkob/shadows-of-doubt-rainy-day-mods/raw/main/test/SmoothCity-0.5.9-test.zip), and extract it into the game folder (the one with `Shadows of Doubt.exe`). Choose to replace the file when Windows asks.

**Go back:** close the game and do the same with [SmoothCity-0.5.7-go-back.zip](https://github.com/Superkob/shadows-of-doubt-rainy-day-mods/raw/main/test/SmoothCity-0.5.7-go-back.zip).

The log is `BepInEx\LogOutput.log` in the game folder. Copy it before starting the game again, because each start replaces it.

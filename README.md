# Rainy Day mod pack for Shadows of Doubt

One download with 16 mods, the mod loader and everything else they need. Made for **game version 42.05** on Windows (Steam, normal version, not the "mono" beta).

## Install

1. Download **[RainyDayPack-1.2.0.zip](https://github.com/Superkob/shadows-of-doubt-rainy-day-mods/raw/main/RainyDayPack-1.2.0.zip)**. The download starts right away.
2. In Steam, right-click Shadows of Doubt > **Manage** > **Browse local files**. A folder opens that contains `Shadows of Doubt.exe`. Close the game if it is running.
3. Open the zip, select everything inside it and drag it into that folder. `winhttp.dll` and the `BepInEx` folder must sit **next to** `Shadows of Doubt.exe`, not in a folder of their own.
4. Start the game from Steam. The **first start takes several minutes** and needs an internet connection, because the mod loader prepares itself. The window may stay black or look frozen. Let it finish. Later starts are faster.
5. On the title screen, start a **new city** to get everything.

**Updating from an older pack:** close the game, unzip the new one into the same folder and choose **Replace the files in the destination**. Your saves stay. So do your mod settings, except those of Places and Quarters, which go back to normal.

If you already have other mods for this game, move your old `BepInEx` folder somewhere else first.

**Back up your saves before you start.** They are in `%USERPROFILE%\AppData\LocalLow\ColePowered Games\Shadows of Doubt` (paste that into the File Explorer address bar).

For a smoother game, turn off **Enable Frame Rate Cap** in the game's settings. It limits the game to 30 frames per second.

### Did it work?

In a city, press **F8**. If your account with bills appears, the mods are running. If nothing happens, check step 3. If `BepInEx\LogOutput.log` doesn't exist after a start, the files are in the wrong folder.

## Keys

| Key | What it does |
|---|---|
| F4 | Gangs: who holds this block, and work you took on |
| F6 | Your police record. In jail: serve, pay bail or stay silent. When chased: give yourself up |
| F8 | Your account and bills |
| F11 | Smooth City fixes on or off |
| T | Take a tram, at a tram stop |
| Right mouse / left mouse / R | With a gun in hand: aim, fire, reload |

### On a controller (Xbox names)

| Button | What it does |
|---|---|
| Hold LB + RB | Opens a menu with your police record, bills and gangs. When chased: give yourself up. In jail: serve, pay bail or stay silent |
| Click the right stick | Reload your gun, or take a tram at a tram stop |
| Y / X | With a gun in hand: aim, fire |

F11 is only on the keyboard.

## What is new in 1.2.0

Smooth City 0.5.7:

- Fixes a freeze of about 0.2 seconds that came back every 1.5 seconds while cameras or other security were switched off.
- Removes rooms you have not been near for a minute, so that preparing rooms ahead no longer stops in long sessions.
- Writes memory use and more detail about long freezes to the log file. Nothing is sent anywhere.

If the game still stutters, keep `BepInEx\LogOutput.log` from that session before you start the game again.

If something breaks, go back to [version 1.1.0](https://github.com/Superkob/shadows-of-doubt-rainy-day-mods/raw/main/RainyDayPack-1.1.0.zip) the same way you update.

Since 1.1.0: controller support for the police record, bills, gangs, reloading and the tram and police windows. The buttons have not been tried in the game yet.

## What is in it

| Mod | Version | What it adds |
|---|---|---|
| [Cases](docs/Cases.md) | 0.3.2 | 18 kinds of murder case, two side jobs, 78 street conversations |
| [Night Shift](docs/NightShift.md) | 0.1.3 | A police scanner and two side jobs |
| [Places](docs/Places.md) | 0.1.3 | University, library, sports hall and harbour, with four murder cases |
| [Quarters](docs/Quarters.md) | 0.1.5 | Precincts and wards per quarter, and hover trams |
| [Gangs](docs/Gangs.md) | 0.1.10 | Gangs with turf, bosses, wars and work for you |
| [City Net](docs/CityNet.md) | 0.1.4 | A search engine, personal pages and a crime forum on every computer |
| [Hard Time](docs/HardTime.md) | 0.1.8 | Police record, warrants, jail, alibis and confessions |
| [Guns](docs/Guns.md) | 0.1.9 | Guns you can aim, fire and reload, with rubber bullets |
| [Power Rooms](docs/PowerRooms.md) | 0.1.2 | A switchboard in every power room, keycard doors in luxury buildings |
| [Expenses](docs/Expenses.md) | 0.1.5 | Rent, bills, fees and tips for sale |
| [Long Memory](docs/LongMemory.md) | 0.2.1 | People remember how you treated them |
| [City Plans](docs/CityPlans.md) | 0.7.2 | New townspeople in every city |
| [Clear View](docs/ClearView.md) | 0.1.5 | Larger text, a better map, steadier controller handling |
| [Case Fixes](docs/CaseFixes.md) | 0.1.7 | Repairs bugs that made cases and jobs impossible to finish |
| Smooth City | 0.5.7 | Fewer stutters, and objects appear from further away |
| Libraries | 1.0.1 | Shared parts the others need |

## Good to know

- **Cities made with Places don't load without it.** Keep the pack installed for as long as you play such a city.
- These are test builds. All of them have run together in the game, this version for about 20 minutes. Nobody has played a new side job or murder case from start to finish yet.
- A game update can break the mods until they are rebuilt. If the game stops starting after an update, use "Turn off" below.
- To change settings, close the game and edit the files in `BepInEx\config`. They appear after the first start.
- When something goes wrong, keep `BepInEx\LogOutput.log` before you start the game again. It is overwritten at every start.

## Turn off or remove

- **Turn off for now:** rename `winhttp.dll` in the game folder to `winhttp.dll.off`. Rename it back to turn the mods on.
- **Remove:** delete `winhttp.dll`, `doorstop_config.ini`, `.doorstop_version`, `changelog.txt`, and the `BepInEx`, `dotnet` and `RainyDayPack` folders.

## Made by others

The pack contains these projects, unchanged except for one setting (the loader's console window is off). Their licences are in [licenses](licenses).

- [BepInEx](https://github.com/BepInEx/BepInEx) 6.0.0-be.788 (LGPL-2.1), the mod loader, with the libraries it uses
- .NET runtime 6.0.7 by Microsoft (MIT)
- [AssetBundleLoader, CommunityCaseLoader and DDSLoader](https://github.com/piepieonline/ShadowsOfDoubtMods) by Piepieonline (MIT)
- [SOD.Common and SOD.RelationsPlus](https://github.com/Ven0maus/SOD.Common) by Venomaus (MIT)
- UniverseLib (LGPL-2.1), Castle.Core (Apache-2.0), Newtonsoft.Json (MIT), BigGustave (public domain)
- Hand positions for the guns from Guns by TeamSpyraxi (MIT)

Not made or endorsed by ColePowered Games. You need your own copy of the game. No game files are included.

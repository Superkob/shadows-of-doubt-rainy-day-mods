# RainyDayGuns 0.1.9

Aim, fire and reload the guns that are already in Shadows of Doubt.

## Use
- Hold the secondary button (right mouse) to aim, press attack (left mouse) to fire. Without aiming, attack swings the gun. The Faucon Rifle fires while held.
- `Controls.AimToggle` lets one press start aiming and the next stop it. Looking at a table, the same button puts the gun down.
- R reloads, and so does firing an empty gun. On a controller, press the right stick; the button shows on screen while there is something to load. If you look at something you can search, the stick searches it, unless you are aiming. Rounds come from ammo boxes you carry; an empty box is thrown away. The shotgun takes one shell at a time.
- Lucky 7: 7 rounds. Lazarus 5: 10. Shackley Shotgun: 5. Hamilton Rifle: 5. Faucon Rifle: 20. Deer slugs make the shotgun fire one heavy, accurate shot.
- Guns and ammo are sold by the weapons dealer. A gun you find is partly loaded.
- Shooting a light puts it out. Shooting a camera or sentry gun switches it off for a day.

## Rubber bullets
Guns fire rubber bullets. They knock people out and never kill, and leave no wounds, blood or bullet holes in walls. Windows still crack. Ammo boxes are named and described that way; murderers use live rounds, so their victims still have bullet wounds.

## The law
Most ordinary people run from gunfire; a few fight (`Crime.Brave`). A shot is a crime unless you are defending yourself against someone already fighting you. Hitting someone is assault. If anyone notices, enforcers are called. Pointing a gun at someone frightens them.

## Settings
In `BepInEx/config/RainyDay.Guns.cfg`. For testing: `GiveGuns` fills the inventory when a save loads (don't save afterwards), and `Debug.Log` logs every shot.

Built against the files of game version 42.05. The hand rotations of the guns come from Guns by TeamSpyraxi (MIT licence).

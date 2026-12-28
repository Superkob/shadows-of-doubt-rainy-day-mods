# RainyDayPowerRooms 0.1.2

A main switchboard in every power room, and keycard doors in luxury buildings.

## The switchboard
The game already has a locked Power Room in nearly every building, with nothing to do in it. Now a switchboard hangs there.
- Lights: every light in the building goes out.
- Security: cameras, sentry guns and alarms go off.
- Door locks: keycard doors open, and shutters that an alarm brought down go up.
- Main fuse: pull it out and everything goes off, for longer.

After about 12 game minutes somebody from the building walks down, goes to the board and switches the power back on. A door wedge keeps them out, and without the fuse they cannot fix it. The power comes back by itself after 1.5 game hours, or 4 if you kept the fuse. The breaker boxes on each floor work as before.

## Keycard doors
Buildings on expensive land, and hotels, have card readers next to the handles of flats and offices. If a city has no such building, the best address in town gets them.
- Red is locked, green is open, dark is no power.
- With the card on you, the door opens with one click.
- There is no keyhole, so lock picks do not work.
- Get in with a resident's card (it lies where the spare key used to be), with the master card next to the switchboard, or by cutting the power to the doors. The door breaker on one floor opens the card doors on that floor.
- The door of the Power Room itself still has an ordinary lock.

## Good to know
Power cuts and taken master cards are kept with your save. Without the mod the save still works, and the cards are ordinary keys again. Every part has a switch in `BepInEx/config`. Turn on `Debug.Log` while testing.

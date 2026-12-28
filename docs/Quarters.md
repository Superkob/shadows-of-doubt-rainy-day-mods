# RainyDayQuarters 0.1.5

Every quarter gets its own precinct, ward and street character, and hover trams run between them.

## What works in cities you already have
- Trams: one stop in every quarter, marked on the map. Stand in the shelter and press T, or the right stick on a controller. A button prompt shows. 0.1.5 makes the menu pages behave on a controller, which has not been tried yet. The fare is 5 crows plus 2 per city block, and the trip takes 6 minutes or more of game time. The tram won't stop while you are being chased.
- Card log: at a stop, pay 10 crows to read who got on or off there in the last two days. Citizens far from you use the tram for work, shopping and going home.
- Police squads and hospital wards carry the names of the quarters they look after. Officers answer calls in their own quarter first and walk the streets there. Poorer quarters wait a few minutes longer.
- After a knockout you wake up in the ward of the quarter you were in.
- The name of a quarter shows when you walk in, with a line about it the first time.

## What needs a new city
- An office in each quarter that has one to spare becomes a real precinct with its own staff. Quarters with three offices or more also get a ward. The others are looked after from City Hall.
- A precinct is open to visitors: at its door you get a guest pass for an hour, unless you are being chased. City Hall stays closed, as in the game.
- Each kind of quarter gets its own street furniture and mess: burning barrels in the red light and industrial quarters, no graffiti or scaffolding downtown, more trees in residential streets.

## Settings
In `BepInEx/config/RainyDay.Quarters.cfg`. Every part has a switch.

## Good to know
Names and precincts are written into a new city, using only things the game already has, so the city still loads without the mod. The tram log is a small extra file next to the save.

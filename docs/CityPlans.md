# RainyDayCityPlans 0.7.2

New townspeople for every city, and seven planned cities. Three have a look of their own: Butterbrook (cosy village), Edelmere (mountain town) and Wonderwick (theme park).

## Use
Make a new city and give it one of these names: Butterbrook, Edelmere, Wonderwick, Saltmarrow, Vantage, Neon Mile, Cinder Basin. The plan sets the size, so the size you pick in the menu is ignored. The plans are text files you can edit; the look of a city is the `theme` part.

## Townspeople in any city
About a third of the people in every other city now wear the new clothes, in new cities and in saves you already have. `PeopleEverywhere` sets the share: 0 is nobody, 1 is everybody. Names stay the same.

## Settings
In `BepInEx/config/RainyDay.CityPlans.cfg`. `Borrow` gives a city you already have the look of a planned one, such as `Shanghai Heights=Butterbrook`. `People` turns off the themed clothes, names and temperaments. `Scenery` turns off the added trees, roofs, hills and rides. `Enabled` turns off every look.

## Good to know
Scenery has no collision, so you can walk through it. Sky, paint and scenery are put on when a city starts and are not written into the save. In a planned city with a look, clothes, names and temperaments are chosen when it is made. In other cities, people in an old save are dressed when it loads, and the clothes are written into the save the next time you save. Setting `PeopleEverywhere` to 0 later does not undress them, so keep a backup of the save. If you remove the mod, the costume pieces disappear and the ordinary clothes stay.

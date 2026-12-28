# RainyDayClearView 0.1.5

Larger text, a more useful map and steadier controller handling.

## Text
- LargeText: turns on the game's own large text, which it normally keeps for screens of 1280x800 and below.
- TypedNotes (off): opens handwritten notes in clear type.

## Map
- IconSize: bigger shop icons that stay readable when you zoom out.
- OpeningHours: closed shops go grey, and pointing at a shop shows its hours.
- CasePins: diamonds mark the places pinned to the active case, and the homes and workplaces of pinned people if the card already shows them. Click one to open its card.
- KeepView: the map opens where you left it, unless you have walked more than 25 m.
- FindNearest: right-click the map, "Find nearest...", then pick food, snacks, groceries, medicine, a shop, a bar or your apartment. It plots a route to the closest open one.
- ArrivalTime: your route shows distance and arrival time, and warns if the shop closes first.
- Centring on something after zooming now lands on it.

## Controller
- PredictableCards: the d-pad on the case board picks the card in that direction and scrolls to it.
- PagesBeforeInventory: d-pad up turns the page of what you are looking at instead of opening the inventory.
- ModMenu: hold both shoulder buttons (the lean buttons) to open a menu with your police record, bills and gangs. It shows what the Rainy Day mods you have offer, and replaces F4, F6 and F8.
- KeepStickScrolling: keeps the right stick scrolling the case board and map.

Each one has a switch in `BepInEx/config/RainyDay.ClearView.cfg`. If you install Map Improvements or Controller Fix, turn off IconSize (1), KeepView and PredictableCards here first.

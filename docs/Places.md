# RainyDayPlaces 0.1.3

A university, a public library, a sports hall and a working harbour for ordinary cities, with registers that hold clues and four murder cases.

**The buildings only appear in cities made after you install it. A city that has them no longer loads without this mod, so keep it installed for as long as you play that city.** Cities you already have don't change.

## The places
- University: a lecture hall, registry, campus library, faculty with a laboratory and chemical store, classrooms, a canteen, and three floors of student homes under a clock tower.
- Public library: a reading hall, newspaper archive, book stacks and a study hall under a dome.
- Sports hall: a gymnasium, kit desk, weight room and changing room.
- Harbour: a warehouse with a customs desk, and a pier with a crane and a moored freighter at the waterfront.
- 29 new pieces of furniture and 14 new jobs, done by ordinary citizens.

Small cities get fewer places, so that homes and shops still fit. The university and the pier are always there, the library needs 13 city blocks inside the waterfront, the sports hall needs 16 (a Large city) and the harbour warehouse needs 21. `Places.AllInSmallCities` in the config changes that.

## New in 0.1.3
- The clues of the four murder cases show their name when you point at them.
- Second Place and The Manifest no longer strike on the street, because a victim there can keep running and the case then never opens.

## New in 0.1.2
- The gymnasium has a basketball court with wooden boards, painted lines and two hoops.
- Rooms get the floors and walls that were chosen for them, such as varnished boards in the gymnasium and panelling in the lecture hall. Before, the game picked at random.
- The sports hall, harbour, registry and faculty have their own icons on the map.

The court, floors and walls only appear in cities made with this version.

## New in 0.1.1
- The pier has three working lamps, and street lamps light the things on it.
- Routes go around lecture benches, reading tables and other large pieces instead of through them.
- The map shows the pier at its real size. Auto Travel to a spot on the pier takes you to the street beside it.
- More reading tables and low bookcases in the reading hall.
- Large cities now get the sports hall too.

Furniture and new buildings only change in cities made with 0.1.1 or later. The rest also works in a city from 0.1.0.

## The clues
- The library, campus library, registry, kit desk and customs desk keep a register: the sales ledger in the back office. Before a murder the killer has often signed for something that fits the weapon, such as a book on knots or poisons, a dumbbell, or a customs form for sporting arms. Two innocent people have signed for the same thing.
- A borrowed book lies in the killer's home.
- The library sends v-mails about overdue books, to the killer and to the other readers.
- You can borrow books and sign forms yourself at the desk.
- Murder cases: TheLateFee, TheThesis, SecondPlace, TheManifest. The new jobs count towards who becomes the killer.

## Settings
In `BepInEx/config/RainyDay.Places.cfg`. Every place and every clue has a switch. `Debug.Log` names what a killer borrowed, so turn it off when you play for real.

## Good to know
Made for game version 42.05. After a game update it has to be rebuilt.

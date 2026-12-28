# RainyDayHardTime 0.1.8

A police record, warrants and jail for you. Alibis, confessions and harder arrests for suspects.

New in 0.1.8, not tried in the game yet:

- Controller: hold both shoulder buttons for the police record, giving yourself up, and the desk in your cell (needs Rainy Day Clear View 0.1.5 for the menu). Police windows start on the harmless button.

New in 0.1.7:

- Firing a gun is a crime when somebody notices, even if you hit nobody (setting Police.Gunfire, needs Rainy Day Guns). Shots that hit somebody who is attacking you don't count.

## You and the police
- If you are chased for a crime and get away, the crime stays on your police record. Petty charges lapse after 3 days without a new one, a warrant after 7.
- Assault, escaping, or 800 crows of unpaid fines means a warrant. Enforcers on duty then chase you on sight.
- Taken down with charges against you, you wake up in a locked room at an enforcer office in City Hall. Lockpicks are gone and weapons are left in the enforcers' office.
- F6 in the cell: serve the time, pay bail, or say nothing and try to break out.
- F6 while an enforcer is chasing you: give yourself up, for a third off the sentence.
- F6 otherwise: read your record. Fines can be paid inside City Hall.
- On a controller, the first entry of the shoulder button menu does what F6 does.
- Killers keep going while you serve your time.

## Suspects
- Put somebody on your case board, or cuff them, and you can ask where they were at the time of the murder. People who were there can confirm or deny it. Killers lie, and so do some innocent people. A lover may cover for them.
- Confront a killer whose alibi you broke: they confess, run or fight. In handcuffs they confess, and usually say where the weapon is.
- A killer who is awake may break out of your cuffs once.
- Having an innocent person arrested costs 500 crows and a charge. So does cuffing somebody who is on none of your boards, without the 500.

## Notes
- Only murders that happen after the mod is installed have alibis.
- Off during the story's opening chapter. Jail is off with permadeath.
- Settings: `BepInEx/config/RainyDay.HardTime.cfg`.

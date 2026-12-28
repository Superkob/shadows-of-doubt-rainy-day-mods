# RainyDayCaseFixes 0.1.7

Repairs game bugs that make murders and side jobs impossible to finish.

## What it repairs
- SideJobsKeepComing: the culprit of a finished side job was never picked again until the game was restarted, so jobs could run out.
- PayphonesFreed: a payphone used for a job's call stayed "in use" for ever.
- PhoneCallTiming: a job got stuck if no payphone was open when it began, and the phone rang at once if no route to it was found.
- ReuseExistingItems: a job that wanted to use an item already in the city ended in an error.
- PhotoEvidence: a photo of the killer at the crime scene was never accepted as proof.
- ProtectMurderItems: a murder weapon or clue could be cleaned up as litter while the case was open.
- BriefcaseJob: the case could have no carrier, the meeting place could be out of reach, the handover could stall, and the case could be seen but not taken after a knockout.
- StolenItemPlaced: the stolen item could stay with its owner.
- ProtectJobPeople: a person in a job you accepted could be murdered or become the killer.
- MurdersKeepComing: a killer with no possible victim stopped all new murders.
- AttacksEnd: a murder could get stuck during the attack for ever, and then no other murder started.
- BrokenJobsContained: one broken side job could leave a save half loaded or freeze the other jobs.
- NoDuplicateQuestions: the same question could be listed more than once.
- AutoTravelFreed: Auto Travel got stuck for good behind a door that somebody else had left open, or in a lift cabin. After 3 seconds without progress it may walk through open doors close by, then walks straight on if nothing is in the way, then steps back and aside, and from the fourth try goes on from the next free spot of the route. It stops after 7 failed tries.
- ModTalkKept: talk lines and sync disks from mods that use SOD.Common disappeared when a second save was loaded without restarting the game. They are now kept in memory.
- OpenDoorsLetThrough: the game lets you walk through the leaf of an open door, but not when the door was opened out of sight or was already open when its room appeared. Now it does for every open door.
- StuckPeopleFreed: some people stood still for hours or days, for example in the back room of a police office. After 1 game hour without moving, a door that holds them lets them out, but never into the home or workplace of others. After 2 hours they are moved home, or to where they were going if they are at home, at work, answering a call as an officer, or the killer. That only happens while you can't see them.
- VictimsComeHome: a killer who strikes at home waited for ever when the victim never got home. After 12 game hours the victim is moved home, while you can't see it.

## Settings
Each repair has a switch in `BepInEx/config/RainyDay.CaseFixes.cfg`. `PhotoHours`, `MeetingHours`, `AttackHours`, `StuckHours` and `WaitHours` are there too.

Repairs are written to `BepInEx/LogOutput.log` under "Rainy Day Case Fixes".

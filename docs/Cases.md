# RainyDayCases 0.3.2

Eighteen murder cases, two side jobs and 78 street conversations.

## What is inside
Murder cases: QuietHours, OneStar, TheUnderstudy, TheConfessor, RentStrike, PerfectRecord, TheCollector, NobodysFault.
Since 0.3.0: SecondOpinion, Checkmate, TheMatchmaker, MadeToMeasure, TheGardener, TheProofreader, TheFortuneTeller, TheRelocation, HouseRules, LastOrders.
Side jobs: TheGhostTenant, TheQuietPartner.

## Test one case
Start a new city. In the CommunityCaseLoader config, set "Force specific MurderMO" to a case name and look in `BepInEx/LogOutput.log` for errors. Clear the setting afterwards, or no other murder type will appear.

## Turn things on or off
A case or job: set `enabled` in its `murdermanifest.sodso.json`. Street conversations are on: to stop them, set `enabled` to false in `StreetTalk/DDSContent/ddsmanifest.json`.

# Coding Pitfalls related to project

## WorldEditor

- WorldEditor can bug out and save position off screen, in that case you can edit the config where it saves it's last window locations.

## FOQUEST.MSG / Pip-Boy

- Since revision 4.12 adding CR LF instead of just LF at line endings can bug certain code parts. Last time I had issue with was in FOQUEST.MSG, one CR before an entry made that variable part bugged and it's hard to spot.
- Variable can have a maximum value, it will cap the value and can quest progress errors which is hard to detect. If variable marked as quest, setting 0 will not remove maximum cap, so set to 99.

## Dialogs

- Don't forget to add new dialogs to dialogs.cfg and run the WorldEditor and generate dialogs again.

## Scripts

- When adding script to a scenery the parameters may not match depending on the scenery parameter count shown in mapper. For example at billboards at NCR I had to remove extra parameters on already present billboards to match signature.

## New location or map object

- When adding new location to world, either the worldsaves need to be deleted in order to refresh or the GM command "createlocation (location pid) -legit" (Rado) needs to be used.
- When adding new map objects or changing ones, the map needs to be refreshed with ~regenmap, which will cause all NPC's to freeze so and airstrike and reviveall might also be needed.

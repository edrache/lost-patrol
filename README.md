# Zaginiony Patrol

Browser-based survival/tactical RPG prototype inspired by the structure of *The Lost Patrol* and set in a Twilight: 2000-style Krakow campaign.

## Project Source

The primary design source is:

- `docs/Zaginiony_Patrol_Design_Doc_v2_Krakow.docx`

The game should adapt the document into an actual playable browser experience rather than a static design artifact.

## Core Direction

The player controls a broken, isolated unit trying to survive hostile territory and reach Krakow. The intended game loop combines:

- hex-map travel and route planning;
- squad condition management: wounds, stress, morale, hunger, water, sleep, ammo, medicine, fuel, and encumbrance;
- dangerous encounters, scouting, forced marches, rest, foraging, and navigation risk;
- morally costly civilian and prisoner interactions;
- Krakow as a city hub with districts, checkpoints, faction reputation, dialogue, quests, trade, black market contacts, and multiple endings.

The tone should stay bleak, grounded, and human. This is not a heroic power fantasy; survival and compromise are the point.

## Early Implementation Target

A good first playable slice should include:

1. A browser game shell.
2. A small hex travel map on the route toward Krakow.
3. A squad roster with survival stats and roles.
4. A shift-based travel loop.
5. Seeded procedural encounters.
6. A first Krakow checkpoint scene introducing ORMO, papers, bribes, and reputation.

## Agent Guidance

Development agents should read:

- `AGENTS.md`
- `CLAUDE.md`

These files define the project tone, mechanics priorities, content boundaries, browser-game direction, and engineering expectations.

## Status

Initial repository setup. No game scaffold has been added yet.


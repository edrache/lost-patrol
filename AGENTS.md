# Zaginiony Patrol - Agent Instructions

## Project Identity

This repository is for a browser-based computer game based on:

- `docs/Zaginiony_Patrol_Design_Doc_v2_Krakow.docx`

Working title: **Zaginiony Patrol**.

The game adapts the survival march structure of *The Lost Patrol* into a Twilight: 2000-inspired Poland/Krakow 2000 setting. Treat the design document as the primary product source, especially Part II, which reframes the material for a computer game rather than a tabletop scenario.

## Core Experience

Build toward a gritty survival/tactical RPG playable in the browser:

- A broken, isolated unit must survive hostile territory and reach Krakow.
- The player manages squad members, injuries, stress, morale, hunger, water, sleep, ammunition, medicine, fuel, and trade goods.
- Travel happens on a hex map with terrain, time-of-day shifts, weather, navigation risk, encounters, scouting, resting, foraging, and forced march decisions.
- Combat should be dangerous, readable, and consequential. Permanent loss, wounds, trauma, surrender, capture, and retreat are valid outcomes.
- Krakow is not just an endpoint. It is a full city hub with districts, gates, patrols, black market economy, faction reputation, dialogue, quests, and multiple endings.

The tone is bleak, grounded, human, and morally uncomfortable. Avoid power fantasy, loot treadmill excess, jokey military spectacle, or heroic glamour.

## Source Design Pillars

Preserve these pillars from the design doc:

- **Survival pressure:** food, water, fatigue, wounds, disease, weather, encumbrance, and time matter.
- **Squad vulnerability:** soldiers are people, not disposable hit points. Death and trauma should change the campaign.
- **Moral ambiguity:** coercing civilians, killing prisoners, selling documents, betraying factions, and choosing who gets rescued should have mechanical and narrative cost.
- **Procedural uncertainty:** road and city encounters should be data-driven, district-aware, and affected by day/night, reputation, noise, and player choices.
- **Krakow as hub:** implement districts, checkpoints, Wawel, Rynek/Ratusz, Na Zdrowie, Kopiec Kosciuszki, Dworzec Glowny, Collegium Juridicum, and Stacja Grzegorzki as key locations over time.
- **Faction politics:** ORMO, Warta, Rada, KGB, DIA, CIA, Guz Stanislaw's black market, Najezdzcie Warsawskie, Partyzanci, Zbiegi/Robotnicy, and local gangs should react to the player.
- **Operation Reset:** use the documents/MCCS material as a quest item and faction catalyst, not as a simple power upgrade.
- **Multiple act endings:** possible finales include KGB HQ assault, defending or undermining Kutrzeba, helicopter escape from Wawel, selling/handing over Reset, or leaving Krakow for the next march.

## Browser Game Direction

Unless the repository already establishes a stack, prefer:

- TypeScript for gameplay code.
- Vite or another small modern dev server/bundler.
- Phaser 3, PixiJS, or Canvas for a 2D game surface. Prefer an established rendering/game library once actual gameplay begins.
- Plain JSON or TypeScript data modules for content tables, items, factions, districts, NPCs, encounters, and dialogue.
- Deterministic seeded RNG for encounters, travel events, loot, weather, and campaign simulations.

Do not build a marketing landing page as the primary artifact. The first screen should move toward the actual game experience: map, squad, travel, encounter, dialogue, or tactical scene.

## Implementation Priorities

When starting from an empty repo, a sensible first playable slice is:

1. Project scaffold with a browser game canvas and responsive UI shell.
2. Hex travel map prototype for the march to Krakow.
3. Squad roster with wounds, stress, fatigue, morale, hunger, water, ammo, and roles.
4. Shift-based travel loop: morning/day/evening/night actions, movement, rest, watch, scouting, foraging, and forced march.
5. Encounter system with seeded tables and simple resolution screens.
6. Krakow gate/checkpoint scene introducing papers, bribes, ORMO, and reputation.
7. City hub district navigation with day/night encounter tables.
8. Dialogue/quest prototype around Schaeffer, Cutler, Na Zdrowie, and Operation Reset.

Prefer thin, playable vertical slices over broad static menus. Every new system should be exercised by at least one visible interaction.

## Data Model Guidance

Keep game content data-driven where practical:

- `factions`: id, display name, reputation, allies, enemies, services, hostility thresholds.
- `districts`: id, name, safety, controlling faction, day/night encounter tables, key locations.
- `squadMembers`: identity, role, attributes, skills, wounds, stress, trauma, hunger/thirst/sleep states, morale modifiers, inventory.
- `items`: category, weight/encumbrance, trade value, condition, ammo/fuel/medical properties.
- `encounters`: trigger conditions, participants, choices, checks, rewards, reputation changes, follow-up flags.
- `quests`: stages, flags, locations, faction impacts, fail states, ending hooks.
- `dialogue`: node graph with conditions, consequences, skill checks, and reputation gates.

Use stable ids in English/ASCII for code and filenames. Polish display names are fine in content fields.

## Mechanics Notes

The design doc maps tabletop mechanics into computer-game systems. Implement them as game systems, not as a literal tabletop UI:

- Attribute/skill ratings A-D may become dice tiers or numeric probabilities, but the player should understand risk before committing.
- "Push" mechanics should offer a meaningful second chance at the cost of injury, stress, fatigue, equipment degradation, or noise.
- Unit morale should respond to survival state, casualties, victory, helping others, betrayal, starvation, and dehydration.
- Lead/Scout/Medic/Technician roles should affect travel, traps, encounters, medical recovery, repairs, and options in events.
- Violence against civilians or prisoners should carry stress, reputation, and long-term consequence.

## UI And UX Expectations

- The UI should be quiet, dense, readable, and operational, with a wartime field-interface feel.
- Use strong information hierarchy: map, squad condition, current shift, supplies, threat, reputation, and active objective should be visible when relevant.
- Avoid decorative card piles, generic fantasy RPG styling, bright toy-like colors, or large empty hero sections.
- Controls should be predictable: tabs for views, icon buttons for tools, toggles for modes, sliders/steppers for quantities, and clear command buttons for irreversible choices.
- Always design for mobile and desktop widths, even if the game is primarily desktop-first.
- Text must not overflow buttons, panels, cards, or combat/action rows.

## Content And IP Boundaries

The design doc references existing works and user-supplied material. Do not copy large protected text, maps, tables, art, or stat blocks into public-facing game assets unless the user confirms licensing/permission. For implementation:

- Use the design doc as internal direction.
- Create original wording, UI text, encounter prose, and art unless provided assets are explicitly cleared for use.
- Keep trademarked or licensed names under review before any public release.
- It is acceptable to preserve working names in internal prototypes when the user has asked for this specific adaptation, but flag release-risky names/assets when preparing anything publishable.

## Engineering Standards

- Read existing code before changing it.
- Keep changes scoped and playable.
- Prefer existing repo patterns once they exist.
- Use `rg` for searching.
- Use `apply_patch` for manual file edits.
- Do not overwrite user changes.
- Do not run destructive commands unless explicitly requested.
- If adding dependencies, explain why they are needed and keep them minimal.
- Start a local dev server after building a browser app and share the URL.
- For web-game changes, verify with a browser smoke test or Playwright when feasible.

## Testing Expectations

As the project grows, add checks around:

- Seeded RNG determinism.
- Encounter table selection.
- Reputation deltas and faction hostility thresholds.
- Resource consumption per shift/day.
- Hunger, thirst, sleep deprivation, wounds, stress, and morale effects.
- Save/load compatibility for campaign state.
- UI smoke tests for desktop and mobile viewports.

## Useful Source Anchors

Important design doc sections:

- 0-1: concept and design goals.
- 3-6: core mechanics, travel, resources, squad roles.
- 7-9: civilians, combat mapping, consequences.
- 14-16: why Krakow, Operation Reset, Krakow hub.
- 17-20: factions, NPCs, encounters, economy.
- 21-22: helicopter questline and recommended Krakow act structure.
- 23-24: visual references and updated system mapping.


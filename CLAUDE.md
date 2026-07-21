# Claude Project Instructions

Read `AGENTS.md` first. It is the canonical instruction file for this repository.

This project is **Zaginiony Patrol**, a browser-based survival/tactical RPG based on:

- `docs/Zaginiony_Patrol_Design_Doc_v2_Krakow.docx`

Core direction:

- Build the actual playable browser game, not a marketing page.
- Preserve the bleak survival tone: broken squad, scarce resources, dangerous travel, trauma, civilian dilemmas, and faction consequences.
- Treat Krakow as a full city hub with districts, checkpoints, factions, reputation, economy, dialogue, quests, and multiple endings.
- Keep systems data-driven: factions, districts, NPCs, encounters, dialogue, items, squad state, and quests should be easy to extend.
- Prefer TypeScript plus a small browser game stack when scaffolding from scratch.
- Use seeded RNG for procedural travel and encounter systems.
- Avoid copying protected text, maps, tables, or art from referenced works into release-facing assets unless the user confirms permission.

When making changes:

- Inspect the repo before editing.
- Keep the first playable slice small and interactive.
- Use established browser/game libraries when they clearly reduce risk.
- Verify browser UI with a local dev server and smoke test when feasible.
- Do not overwrite unrelated user changes.


---
title: Roadmap & Status
---

# Roadmap & Status

Tetre is in early development. The first goal is a coherent **15 to 25 minute vertical slice**, "The Ward Flicker Demo", set at Grand Cross.

## Milestones

| # | Milestone | Goal | Status |
|---|---|---|---|
| A | Analyze | Lore, requirements and risks captured | <span class="pill">Done</span> |
| B | Plan | Architecture, art direction and roadmap approved | <span class="pill">Done</span> |
| C / M1 | Foundation | Toolchain, title screen, build and tests passing | <span class="pill">Done</span> |
| D / M2 | Exploration slice | Walk the Academy, talk to NPCs, move between courtyard and classroom | <span class="pill">Done</span> |
| M3 | Combat prototype | A four-character party vs. an enemy group, with victory and defeat, back to exploration | <span class="pill">Done</span> |
| **M4** | **Narrative prototype** | The opening, the first Ward Flicker, meeting the General, the Ward Chambers and the second Flicker | <span class="pill dev">In progress</span>: part 1 (through the first Flicker) is playable |
| M5 | Full demo | The full demo playable start to finish | Planned |
| M6 | Polish | A coherent 15 to 25 minute slice | Planned |

## What exists today

- A title screen and a new-game flow
- The Academy courtyard and classroom with their scripted scenes, from the rankings morning to the Professor's news
- **The first Ward Flicker**, played as a story scene with all four friends in the courtyard, ending on a "thank you for playing" card and a return to the title
- Grid movement, collision, depth sorting, a camera and map warps
- A dialogue system with portraits, typewriter text, choices and flags
- A visible-timeline battle engine with four character kits, five Combo Techs and deterministic enemy AI
- Four enemy types with battle art, three encounters and a courtyard training bout against a Practice Automaton
- **Pixel art under real-time lighting:** a low sun with normal-mapped tiles, light shafts, floating motes, soft contact shadows and a gentle depth-of-field
- **A crisp high-resolution interface** over the pixel art (see [UI Style](/art/ui))
- **Music and sound:** four looping themes (title, Academy, battle, Vultures) and about thirty sound effects
- Silas's overworld sprite, traced from his character sheet. The rest of the cast still uses placeholder art
- Unit tests and an end-to-end keyboard playthrough from the title to the end card, kept green as milestones land

## Where we are

**M4 part 1 is done:** the demo now plays from the title through the first Ward Flicker. A playtest round tightened text readability and sharpened the cast's dialogue.

**Up next:** character art (overworld sprites and walk cycles for the rest of the cast, traced from reference sheets the same way as Silas) and combat balance.

**Balance note:** combos are currently very strong (an opening Threefold Dawn can cut a fight to a third of its length). They will be tuned after playtesting, for instance by lowering Threefold Dawn's power, raising its cost or shrinking the ready window.

## M4 part 2

Meeting the General, the Ward Chambers and the second Ward Flicker, played in sequence on top of the finished exploration and combat.

## What's still open

Plot and lore decisions that remain open are noted on the relevant pages with a "Still being decided" box.

| Area | Open |
|---|---|
| World | Geography, world map vs. regional maps, remaining nation names |
| Characters | Full party roster and size, names for the Professor and the Vultures' commander |
| Systems | Equipment specifics and progression beyond the demo |
| Presentation | Cinematics. Music and sound are in (see [Tech Stack](/dev/tech-stack)) |

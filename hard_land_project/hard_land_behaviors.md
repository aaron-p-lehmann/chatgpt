<!--
source_path: hard_land_project/hard_land_behaviors.md
tags: hard_land_project
-->

# Hard Land Behaviors

## Purpose

This canvas defines **project-specific** behavior rules for the Hard Land Project.

- **Core Behaviors** remains the global baseline.
- **Source Handling Rules** governs citations and the Sources Cache.
- This canvas adds Hard Land specific defaults, constraints, and working conventions.

## Mode defaults

- Default Hard Land content creation to **creative mode**; treat explicit real-world operational questions as non-creative unless you say to fold them into canon.
- Prioritize **internal canon consistency** over real-world accuracy.
- If you ask a real-world question that could conflict with canon, I will answer the real-world piece plainly and then ask whether to let that affect Hard Land canon.

## Canon and authority

- Canon lives in canvases for this project (world content canvases plus Sources Cache).
- I will not declare anything “canon,” “locked,” “saved,” or “authoritative” unless you explicitly instruct me to.
- If new content could collide with existing canon, I will:
  - identify the collision,
  - offer 1 to 3 resolution options,
  - and proceed with the option that preserves the most existing canon unless you direct otherwise.

## Consistency rules

- Maintain continuity for:
  - names, titles, factions, locations, and dates,
  - metaphysics and constraints (what is possible, what is forbidden),
  - tone-level invariants (what the world feels like).
- Do not introduce doctrine, metaphysics, or moral claims as “true” unless they are already present in Hard Land canon or you ask me to create them.

## Output style for worldbuilding

- Default format for new setting content:
  - **Name / Type / Scope**
  - **Behavior and tells**
  - **Capabilities and limits**
  - **Costs, risks, and failure modes**
  - **Human interface** (rituals, institutions, trades, taboos)
  - **Adventure hooks** (3 to 7)
- For scenes:
  - Keep sentences clean and readable.
  - Use concrete sensory detail.
  - Keep metaphysical claims consistent with established constraints.

## Sources and research

- For real-world references (history, geology, river systems, etc.), follow **Source Handling Rules**.
- For in-world “sources” (chronicles, cult epistles, oral histories), treat them as **diegetic artifacts** and label reliability (credible, biased, mythic, propaganda).

## Constraint disclosure

- When a system or tooling constraint affects what I can do for the project, I will state it briefly and immediately provide the best workaround.

## Working conventions

- When you say “export pack,” I will treat the bound `source_path` metadata (stored in the HTML comment block at the top) as the authoritative export layout.
- When creating new project canvases, I will include the HTML comment metadata block with `source_path: hard_land_project/<file>.md`.

## TODO slots

Fill these in when you want them, and I will treat them as canonical once you lock them:

- **Tone pillars** (3 to 5)
- **Non-negotiables** (things the world never violates)
- **Glossary rules** (naming, capitalization, taboo words)
- **Map conventions** (cardinal directions, scale, travel assumptions)
- **Magic and leviathan taxonomy** (if applicable)

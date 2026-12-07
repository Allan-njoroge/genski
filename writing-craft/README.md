# writing-craft: maintainer guide

This file is for whoever adds sources and keeps the skill in order. The working instructions for the AI are in `SKILL.md`.

## Structure

```
writing-craft/
├── SKILL.md                  # Central instructions: standard, workflow, restraint, reference map
├── references/               # Detailed frameworks, loaded only when needed
│   ├── foundations.md        # Universal principles
│   ├── failure-patterns.md   # Diagnosis
│   ├── rhetorical-devices.md # Sentence-level devices, grouped into families
│   ├── persuasion-frameworks.md
│   ├── copywriting.md        # Six Ps, research, hooks/bodies/CTAs, offers and pitches
│   ├── remixing.md
│   └── editing-and-coaching.md
├── sources/                  # One analysis file per source: S001-..., S002-...
├── TENSIONS.md               # Contradictions and known gaps
├── CHANGELOG.md
└── README.md
```

## Conventions

- **Provenance tags.** Every concept is tagged *(Source S00n)* or *(Added)*. Never attribute editorial ideas to a source.
- **Concept entry format.** Title · What · Why · How to apply · Example (weak → strong) · Common mistakes · When it's useful. Leave out any part with nothing real to say.
- **Source IDs** are sequential and never reused.
- **SKILL.md stays short** (aim for under 200 lines). Detail goes into `references/`.

## Adding a new source

1. Write `sources/S00n-<slug>.md` with: analysis, a table of where each concept went, the filtering report, critical notes and a verdict.
2. For each concept:
   - **Already covered?** Merge it into the existing entry: add the new example or nuance and the new tag (e.g. *(S001, S003)*). Don't create a duplicate entry.
   - **Contradicts something?** Log it in `TENSIONS.md`. Don't silently overwrite.
   - **New, and fits an existing file?** Add it there.
   - **New category with real substance?** Create a new `references/<topic>.md` and add a row to the SKILL.md reference map.
3. If the source fills a gap listed in `TENSIONS.md`, remove the gap from the list.
4. Update SKILL.md only if the source changes the core workflow, standard or restraint guidance.
5. Add a CHANGELOG entry.
6. If the source adds nothing new, say so in its source file and change nothing else.

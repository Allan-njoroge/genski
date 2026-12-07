# search-optimization: maintainer guide

This file is for whoever adds sources and keeps the skill in order. The working instructions for the AI are in `SKILL.md`.

## Structure

```
search-optimization/
├── SKILL.md                      # Core model, four pillars, guardrails, reference map
├── references/                   # Detailed guidance, loaded only when needed
│   ├── content.md                # Writing citable content
│   ├── technical.md              # Rendering, crawling, robots.txt, sitemaps, structure
│   ├── structured-data.md        # Schema markup and JSON-LD
│   ├── off-site-authority.md     # Communities, listings, knowledge bases, digital PR
│   └── measurement.md            # Mentions, citations, prompt tracking, reporting
├── sources/                      # One analysis file per source: S001-..., S002-...
├── TENSIONS.md                   # Contradictions and known gaps
├── CHANGELOG.md
└── README.md
```

## Conventions

- **Provenance tags.** Every concept is tagged *(Source S00n)* or *(Added)*. Never attribute editorial ideas to a source.
- **Concept entry format.** What · Why · How to apply · Example · Common mistakes. Leave out any part with nothing real to say.
- **Source IDs** are sequential and never reused.
- **Statistics** from sources are flagged as the source's claim unless verified. Platform-specific facts (crawler names, Google features) date quickly; note them as *(Added)* and recheck them when adding a source.
- **SKILL.md stays short** (aim for under 200 lines). Detail goes into `references/`.
- **Self-contained.** Never link to files outside this folder. Mention other genski skills by name only (for example the `frontend-accessibility` skill).

## Adding a new source

1. Write `sources/S00n-<slug>.md` with: analysis, a table of where each concept went, the filtering report, critical notes and a verdict.
2. For each concept:
   - **Already covered?** Merge it into the existing entry: add the new example or nuance and the new tag (e.g. *(S001, S003)*). Don't create a duplicate entry.
   - **Contradicts something?** Log it in `TENSIONS.md`. Don't silently overwrite.
   - **New, and fits an existing file?** Add it there.
   - **New category with real substance** (for example local SEO or keyword research)? Create a new `references/<topic>.md` and add a row to the SKILL.md reference map.
3. If the source fills a gap listed in `TENSIONS.md`, remove the gap from the list.
4. Update SKILL.md only if the source changes the core model, the pillars or the guardrails.
5. Add a CHANGELOG entry.
6. If the source adds nothing new, say so in its source file and change nothing else.

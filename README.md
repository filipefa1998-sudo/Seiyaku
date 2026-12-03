# Seiyaku

Seiyaku (Japanese for "closing a deal") is a sales training app. Learners study lessons and a catalog of real objections, compare how different sales experts handle the same moment, practice against AI buyers in text role-plays, and get a score and coaching against one shared skill model. Managers see their team's skills and assign practice.

This repository holds the **build specification** and the **content** the app runs on. There is no application code here yet.

## See it

Open [`index.html`](index.html) in a browser for the clickable prototype of the app's look and flow: the dojo home, the road to shogun, lessons and kata, text duels, the scrolls of objections with experts side by side, and the manager council. It starts in solo mode; the demo clan code is `CLAN-DEMO-2026`. All data in it is the fictional FlowDesk team. With GitHub Pages turned on for this repository, the same file is the site's home page. The design rules behind it are in [`docs/spec/12-design-system.md`](docs/spec/12-design-system.md).

## What's where

| Folder | What it holds | Format |
| --- | --- | --- |
| [`docs/spec/`](docs/spec/) | The build spec, one file per section (start with [`00-how-to-read.md`](docs/spec/00-how-to-read.md)) | Markdown, Mermaid diagrams |
| [`index.html`](index.html) | Clickable prototype (single file, no build step) | HTML |
| [`docs/design/`](docs/design/) | Design mockups, including the three directions considered | HTML |
| [`docs/decisions/`](docs/decisions/) | Decisions Filipe has made, with dates | Markdown |
| [`docs/content-format.md`](docs/content-format.md) | How to add or edit content files | Markdown |
| [`content/ontology/`](content/ontology/) | The only allowed values: stages, skills, frictions, triggers, MEDDPICC, enums | YAML |
| [`content/scenarios/`](content/scenarios/) | Role-play scenarios and AI buyer personas, one file each | YAML |
| [`content/objections/`](content/objections/) | Objection catalog, one file per root friction | YAML |
| [`content/insights/`](content/insights/) | Insight cards, one file each | YAML |
| [`content/experts/`](content/experts/) | One file per expert, with their approach to each topic | YAML |
| [`content/cadences/`](content/cadences/) | Outreach cadences with templates | YAML |
| [`content/curriculum/`](content/curriculum/) | Tracks, modules and lessons | YAML |
| [`content/sample-data/`](content/sample-data/) | The fictional FlowDesk sales team used for pipeline and MEDDPICC practice | YAML |
| [`schemas/`](schemas/) | JSON Schemas for every content type and every AI output | JSON Schema 2020-12 |
| [`api/openapi.yaml`](api/openapi.yaml) | API endpoint list | OpenAPI 3.1 |

## Rules

- IDs never change once published (`INS-015`, `OBJ-ECON-01`, `T2.1`, `RP-03`, skill slugs). Retire content with `status`, don't renumber it.
- Every content file must validate against its schema in `schemas/`, and every skill, stage, friction or expert it names must exist in `content/ontology/` or `content/experts/`.
- Content carries a `marker`: `research` (from Filipe's research), `guess` (drafted, not yet confirmed), `filipe`, `expert`, or `flag`.
- Experts are credited by name, and their approaches are kept separate rather than blended into one method.

## Status

Spec v1, December 2026. MVP = Seiyaku training with scored text role-play (see [`10-mvp-scope-and-roadmap.md`](docs/spec/10-mvp-scope-and-roadmap.md)).

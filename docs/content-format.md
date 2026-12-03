# Content format

All content is YAML, one file per item unless noted. Each folder has one schema; check a file against it before committing.

| Folder | File name | Schema | ID pattern |
| --- | --- | --- | --- |
| `content/scenarios/` | `<code>.yaml` | `schemas/scenario.schema.json` | `RP-01`, `BG-01`, `CERT-01`, `M-CERT-01` |
| `content/objections/` | `<FRICTION>.yaml` (one per root friction) | `schemas/objection_catalog.schema.json` | `OBJ-ECON-01` |
| `content/insights/` | `<code>.yaml` | `schemas/insight.schema.json` | `INS-001` |
| `content/experts/` | `<expert_id>.yaml` | `schemas/expert.schema.json` | `jeremy_miner` (snake_case) |
| `content/cadences/` | `<code>.yaml` | `schemas/cadence.schema.json` | `CAD-01` |
| `content/curriculum/` | `<track>.yaml` | `schemas/curriculum_track.schema.json` | modules `B1`, `R7`, `M3`, `O2` |
| `content/ontology/` | fixed files | (structure in the spec, section 4) | see each file |

## Cross-references that must resolve

- `skill_id`, `skills_tested`, `skill_ids` → `content/ontology/skills.yaml`
- `stage`, `stage_id`, `stage_scope` → `content/ontology/stages.yaml`
- `friction_code` → `content/ontology/frictions.yaml`
- `trigger_codes` → `content/ontology/triggers.yaml`
- `expert_id`, `expert_ids`, `expert_lenses` → a file in `content/experts/`
- `objection_entry_code` → an entry in `content/objections/`
- `cadence_ref.cadence_code` → a file in `content/cadences/`

## Writing style

- Write what a rep would actually say, in plain words.
- Keep each expert's version in that expert's own approach; don't merge two experts into one reply.
- Mark anything not taken from research or from Filipe as `marker: guess`.
- Never use outside company or product names in learner-facing text. The sample product is FlowDesk.

## Expert attribution

Every `expert_replies` item sets `attribution`. Use `sourced` only for an expert's own published words or a close paraphrase, and fill `source_ref`. Use `illustrative` for lines Seiyaku wrote in the style of that expert's method. The app shows illustrative lines as "in the style of <expert>", never as a quote.

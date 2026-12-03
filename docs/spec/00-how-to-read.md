# Seiyaku Build Specification v1: how to read it

Dec 2, 2026 · @Filipe

Seiyaku is a standalone sales training app: learners study lessons and a catalog of real objections, practice against AI buyers in text role-plays, and get a score and coaching against one shared skill model. Managers and sales leaders see the results rolled up for their teams. This spec is v1 for developers: it fixes the names, data shapes, events, formulas and MVP so engineering builds Filipe's system and not its own reading of it. No code.

## How to read this spec

- **Status:** first draft for developer review. Every term in Canonical Definitions is the only allowed spelling; other sections use those IDs and enum values.
- **[SOURCE: …]** means the rule comes from Filipe's research or an existing project doc. **[GUESS]** means Claude filled a gap; developers may treat it as a default, and Filipe confirms or changes it. **[DECISION]** marks a choice Claude made between two conflicting versions in the research. **[CONFIGURABLE]** means admins must be able to change the value without a deploy.
- **Decided by Filipe (2026-12-02):** the app is solely Seiyaku, with no other product names in it. Role-play is text first. This repository is now the source of truth: spec sections in `docs/spec/`, content in `content/` (YAML), schemas in `schemas/`.

**Where each part came from**

| Research area | Source in this project | Feeds sections |
| --- | --- | --- |
| Conversation intelligence (call structure, buyer signals, language) | Upload `1d3efcd9…` (8 batches); [Curriculum map](https://claude.ai/artifact/F2Ux3PtHDrRmHAkBoXsS18) | Canonical Definitions, Event Model, AI Logic |
| Objection intelligence (8 root frictions, catalog, framework) | Upload `29b9f533…`; [Objection library](https://claude.ai/artifact/ABGz8aejCoySoDxNQP8yxw) | Canonical Definitions, Data Model, AI Logic |
| Coaching and scoring (score model v1, trigger library, progression) | Uploads `0097a0c4…` and `eb8247a0…` lines 4200 to 8370; [Role-play design](https://claude.ai/artifact/S2qkZ1Edu6TTwDjY16j82e) | AI Logic, UI Workflows |
| CRO operating system (pipeline, forecast, diagnostics) | Upload `a9841d25…`, including its completed dev-spec extraction (lines 3295 to 3675) | Data Model, AI Logic, API |
| Knowledge ingestion (insight schema, tags, retrieval) | Upload `eb8247a0…`, including its completed dev-spec extraction (lines 8994 to 9429); [Insight library](https://claude.ai/artifact/McAkVmZJsGf9PHur3bGaC4) | Canonical Definitions, Data Model, AI Logic |

The five extraction prompts are not needed. The CRO and ingestion chats already contain completed extractions, and the other three areas were already structured in the project docs above, so this spec consolidates and normalizes them directly.

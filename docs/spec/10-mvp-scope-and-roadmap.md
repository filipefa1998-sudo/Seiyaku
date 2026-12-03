# 10. MVP scope and roadmap

MVP (confirmed by Filipe, 2026-12-02): Seiyaku training with scored text role-play, running on the full scoring engine. Role-play gives the engine clean transcripts with known speakers, no CRM or recording integrations, and a buyer whose hidden profile is known, which makes calibration easier. Real calls and the CRO OS reuse the same engine later instead of being rebuilt.

```mermaid
flowchart LR
  subgraph P1["Phase 1: Seiyaku MVP"]
    direction TB
    a1["ontology and content editor"] --- a2["objection catalog (120), insights, experts side by side"] --- a3["Beginner and Rep tracks, email cadence"] --- a4["text role-play, 8 scenarios, multi-persona"] --- a5["scoring, debrief, coaching, skill levels"] --- a6["manager heatmap, assignments"] --- a7["certifications 1 and 3, sample data"]
  end
  subgraph P2["Phase 2: Real calls"]
    direction TB
    b1["call upload, transcription"] --- b2["voice role-play"] --- b3["rep-pattern triggers CR-001+"] --- b4["certifications 2, 4, 5; Manager and Org tracks"]
  end
  subgraph P3["Phase 3: Leader dashboards"]
    direction TB
    c1["CRM sync"] --- c2["deal risk"] --- c3["pipeline and forecast boards"] --- c4["constraint diagnosis"]
  end
  P1 -- "Gate 1" --> P2 -- "Gate 2" --> P3
```

**Gate 1:** scores within 10 points of Filipe's own scoring on 80% of 50 calibration conversations, and one pilot team using it weekly for 4 weeks. **Gate 2:** real-call skill levels agree with role-play levels for the same reps. Gate numbers are [GUESS].

### 10.1 In the MVP

- **Knowledge layer:** all section 4 enums; content editor for insights (58 cards), the objection catalog (120 entries at launch, Filipe's target; 37 are drafted today, plus hidden signals), scenarios and lessons; content versions; retrieval index.
- **Training:** Beginner and Rep tracks; lessons with insight cards; objection catalog browse, search and "drill this".
- **Role-play:** 8 starter scenarios with 2 to 3 persona variants each, text mode, multi-persona sessions (2 to 4 AI buyers, for scenario 6 and the committee call), guided, standard and tough difficulty, hints, replay from a moment, hang-ups.
- **Engine:** analysis passes 1 to 6 (7.1), conversation score (7.2), triggers T1.1 to T10.2 (T8.1 to T8.3 keep their IDs with the text definitions from the role-play design), root-cause coaching, focus-skill cap, skill levels.
- **Manager:** heatmap, coaching queue, rep detail, transcript comments, assignments, trigger override.
- **Certifications:** Cert 1 (discovery) and Cert 3 (objection intelligence), the two that need only role-play.
- **Platform:** orgs, teams, roles, weight configs, model versions, re-score job, audit log; email notifications for assignments.

**Sample data, not CRM** (decided by Filipe, 2026-12-02): the MVP ships one fictional sales team selling FlowDesk, with accounts, deals, stage history, forecasts and MEDDPICC fields, all flagged `is_sample`. Pipeline, forecast and MEDDPICC lessons and manager exercises run on it. CRM integration comes later.

**Also in the MVP** (decided by Filipe, 2026-12-02): expert perspectives side by side, and the email cadence as a lesson, a template library and a written-outreach drill. The buying-group pack stays as drafted and is discussed later.

### 10.2 Not in the MVP

Voice and the delivery layer, real-call upload, CRM integration, deal risk, CRO dashboards, live in-call guidance, CR rep-pattern triggers (need many conversations per rep), Manager and Org tracks, industry weight packs, non-English content, mobile apps, public API and webhooks. [GUESS]

### 10.3 Build order inside phase 1

1. Ontology tables and seed data from section 4; content editor; load the existing insight, catalog, curriculum and scenario docs.
2. Conversation storage and analysis passes 1 to 5 on hand-written test transcripts; JSON schema validation.
3. Scoring and coaching (pass 6); calibration harness that compares with human scores.
4. Role-play engine (AI buyer, buyer state, objection triggers) and the session UI.
5. Debrief, transcript, skills profile, learner home.
6. Manager views and assignments; certifications 1 and 3.
7. Calibration run on 50 conversations, weight tuning, pilot with one team.

### 10.4 What developers need from Filipe before step 3

- 50 to 100 labeled conversations (won, lost, no decision), or role-play transcripts he scores by hand, for calibration.
- A 0 to 5 rubric per skill (the research gives level descriptions for all 47; a per-skill rubric pass is needed).
- Answers to the open questions below that block scoring: framework choice, text vs voice first.

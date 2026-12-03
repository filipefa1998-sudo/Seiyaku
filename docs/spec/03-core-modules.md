# 3. Core modules

Seiyaku has six modules. Four are engines in one pipeline (a conversation goes in, a scored and coached conversation comes out); the training area and the leader dashboards (CRO OS) are what users see on top. Role-play and real calls run through the same pipeline, so a rep's skill level counts both.

```mermaid
flowchart TD
  RP["AI role-play (text)"] --> ING["Ingestion<br/>transcript, speaker turns, source type"]
  RC["Real call upload (phase 2)"]:::later --> ING
  ING --> CI["Conversation Intelligence<br/>stage segments, events, signals, buyer state, sequence rules"]
  CI --> OI["Objection Intelligence<br/>detect, map to 8 root frictions, track state"]
  OI --> CS["Coaching and Scoring<br/>score 0-100, triggers, skill levels, root cause"]
  KN["Knowledge layer<br/>ontology, insights, objection catalog, experts,<br/>cadences, scenarios, lessons, drills"] -.reads.-> CI
  KN -.reads.-> OI
  KN -.reads.-> CS
  CS --> DEB["Learner debrief<br/>score, fixes, drills"]
  CS --> MGR["Manager view<br/>heatmap, assignments"]
  CS --> CRO["Leader dashboards (CRO OS)<br/>pipeline, forecast, risk"]:::later
  CRM["CRM deals (later; sample data first)"]:::later --> CRO
  classDef later stroke-dasharray: 5 5
```

Dashed boxes arrive after the MVP.

| Module (code) | Job | Converted from (research chat) | Owns |
| --- | --- | --- | --- |
| Knowledge layer (`KN`) | Stores the ontology and all teachable content | Sales intelligence / ingestion | Stages, skills, frictions, triggers, insight cards, catalog, scenarios, lessons, drills; tag vocabulary; retrieval index |
| Conversation Intelligence (`CI`) | Turns a transcript into stage segments, events, signals and buyer-state changes | Conversation intelligence engine | Stage definitions, buyer signal taxonomy, language patterns, sequence rules |
| Objection Intelligence (`OI`) | Detects objections, maps each to a root friction, tracks it to resolution | Objection intelligence system | Objection taxonomy, detection rules, response strategies, objection state machine |
| Coaching and Scoring (`CS`) | Scores the conversation, fires coaching triggers, updates skill levels | Coaching and scoring engine | Score model v1, trigger library, progression model, drills |
| Seiyaku training (`TR`) | Where learners learn and practice | Curriculum, role-play, objection and insight docs | Tracks and lessons, AI buyer role-play, certifications, assignments |
| CRO OS (`CRO`) | Pipeline, forecast and team diagnostics for leaders | CRO operating system | Metric definitions, forecast health rules, constraint diagnosis, manager workflows |

**Processing order for one conversation** [SOURCE: event schema, section 15]: transcript → utterance segmentation → event classification → signal extraction → skill mapping → sequence validation → buyer state inference → objection analysis → coaching trigger detection → score calculation → progression update → dashboards. Each step writes its own records and emits events (section 6), so steps can be re-run when a model version changes.

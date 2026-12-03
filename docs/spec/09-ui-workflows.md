# 9. UI workflows

Each screen answers one question for one role. Every score on screen links to its reason and the transcript moment behind it. [SOURCE: principle "observable or it does not exist"; screen list GUESS]

### 9.1 Learner

**Home ("What should I practice today?")**: this week's 2 focus skills, assignments with due dates, next lesson in the track, last score and trend line, a "practice now" button for the top recommended scenario.

**Role-play session** (one scenario run):

1. **Brief** (1 to 2 min): persona card (who, company, what you know, goal of the call), the 2 to 3 skills tested, difficulty picker, voice or text.
2. **Conversation** (5 to 15 min): transcript or voice view, timer, hint button (shows the cost), end button. On `guided`, a live buyer-state meter and commitment stage. Buyer may hang up.
3. **Debrief** (target: shown within 60 s of ending): score and band, outcome (commitment stage reached), one win quoted, top 2 priorities each with reason, better line and drill, weakest stage with missing signals, trend line.
4. **Annotated transcript**: lines tagged by event (discovery, objection, commitment), objections labeled by friction with a link to the catalog entry, manager comments.
5. **Replay or move on**: restart, replay from a tagged moment with the buyer in the same state, or start the assigned drill.

**Objection catalog**: browse by friction (8 tabs) or search a phrase; each entry shows buyer says (with variations), ask first, example reply, mistakes and resolved-when. "Drill this" starts a short role-play where the buyer raises that objection in different wordings. Learners can save entries and write their own version. [SOURCE: catalog-first learning, Filipe]

**Expert perspectives**: on any skill, stage, objection entry or cadence step, a side-by-side view shows each expert's approach: name, method in one line, sample phrasing, and where it differs from the others. Learners can filter lessons and the catalog by expert and save the approaches they want to try. [Filipe, 2026-12-02]

**Email cadence**: a day-by-day view of the 14-touch, 21-day cadence with the channel and template for each touch; "write this one" opens the written-outreach drill and returns a score and a better version.

**Lessons**: track and module map with progress; a lesson shows its insight cards ("sounds like" phrases first), a short check, and a linked practice scenario.

**Skills profile**: 10 domains, each skill with level (beginner to elite), behaviors that describe the current and next level, and the evidence count behind it.

**Certification**: locked until prerequisites pass; exam brief lists auto-fail rules up front; result shows pass or fail with the exact rules failed.

**My calls** (phase 2): upload a recording or transcript, see processing status, then the same debrief as role-play.

### 9.2 Manager

**Team home ("Who needs me this week?")**: coaching queue ranked by priority (7.4), skill heatmap (reps × domains, level colors), top recurring frictions across the team, overdue assignments.

**Rep detail**: skill profile, trend, active triggers with evidence, scored conversations; open any transcript and comment on a line.

**Assign**: pick a scenario, drill or lesson; pick a rep or team; due date. Creates `assignment.created`.

**Coaching session note**: record the agreed root cause, the 2-week plan and the check-in date (mirrors the manager role-play's must-hit moments). [SOURCE: role-play scenario 8]

**Override**: suppress or re-rank a fired trigger with a reason (logged).

### 9.3 Org leader (CRO, VP, founder)

MVP: org-wide skill heatmap by team, certification status, weight and threshold settings. Phase 3: the CRO OS dashboards, each answering one decision question [SOURCE: CRO OS level 2]: Revenue movement (why is revenue moving?), Pipeline health (which deals are closable?), Forecast confidence (can we trust the number?), Rep performance stability, Process compliance, Coaching impact (is coaching working?), Scaling readiness; plus the constraint diagnosis panel ("primary constraint: conversion; root cause: shallow discovery; evidence: 67% of deals lack quantified impact").

### 9.4 Content editor

Editor for insight cards, catalog entries, scenarios with personas, lessons and drills; every item shows its marker (research, guess, flag, Filipe, expert), review status and version. Expert contributions arrive as suggestions and need approval. Publishing creates a new content version and re-indexes retrieval.

### 9.5 Platform admin

Orgs and users, model versions with calibration metrics, re-score jobs, global weights, audit log.

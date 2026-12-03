# 8. API requirements

A versioned REST API (`/v1`) with JSON bodies, used by the web app and later by integrations. Analysis is asynchronous: uploading or ending a session returns `202 Accepted` and a status URL, and results arrive by polling or a webhook carrying the section 6 events. [GUESS: REST plus webhooks; the dev team may prefer GraphQL for the app]

**Rules for every endpoint**

- Auth: bearer token (OAuth 2 / OIDC); every request is scoped to the caller's `org_id` and checked against section 2 roles.
- Validation: enums must be section 4 values; unknown fields rejected; IDs are UUIDs except human codes (`INS-015`, `T2.1`, `ECON`).
- Pagination: `?limit=` (max 100) and `?cursor=`. Filtering by documented fields only.
- Idempotency: `POST` that creates work accepts an `Idempotency-Key` header.
- Errors: one shape, `{"error": {"code": "validation_failed", "message": "…", "field": "stage_id", "request_id": "…"}}`. Codes: `validation_failed` 400, `unauthenticated` 401, `forbidden` 403, `not_found` 404, `conflict` 409 (e.g. session already ended), `unprocessable_media` 422 (audio or transcript unusable), `rate_limited` 429, `analysis_failed` 500 with the failing pass named.

### 8.1 Endpoint list

| Area | Method and path | Purpose | Roles | Phase |
| --- | --- | --- | --- | --- |
| Ontology | `GET /v1/ontology` | All canonical enums of section 4 for the current content version | all | MVP |
|  | `GET /v1/skills`, `GET /v1/skills/{skill_id}` | Skills with definitions, rubric levels, dependencies | all | MVP |
| Content | `GET /v1/objections?friction=ECON&stage=` | Human catalog: entries, phrases, ask-first, example reply | all | MVP |
|  | `GET /v1/insights?stage=&skill=&friction=&level=` | Insight cards | all | MVP |
|  | `POST /v1/insights/search` | Retrieval with a context object; returns `insight_retrieval` (7.10.5) | all | MVP |
|  | `POST/PATCH /v1/content/{type}`, `POST /v1/content/versions/{id}/publish` | Create, edit, approve and publish content | content_editor | MVP |
| Curriculum | `GET /v1/tracks`, `GET /v1/modules/{code}`, `GET /v1/lessons/{id}` | Tracks, modules, lessons | all | MVP |
|  | `POST /v1/lessons/{id}/progress` | Mark progress or quiz result | learner | MVP |
| Role-play | `GET /v1/scenarios`, `GET /v1/scenarios/{code}` | Scenario list, persona public briefs (never hidden profiles) | all | MVP |
|  | `POST /v1/roleplay/sessions` | Start: scenario, difficulty, mode. Returns session_id and a realtime connection URL for voice | learner | MVP |
|  | `POST /v1/roleplay/sessions/{id}/turns` | Text mode: send a learner turn, get the buyer reply (from `buyer_turn` 7.10.4, buyer state stripped unless `guided`) | learner | MVP |
|  | `POST /v1/roleplay/sessions/{id}/hint` | One nudge; logs a hint | learner | MVP |
|  | `POST /v1/roleplay/sessions/{id}/end` | End and queue scoring; returns conversation_id | learner | MVP |
|  | `POST /v1/roleplay/sessions/{id}/replay` | Restart from an event_ref with the buyer state at that moment | learner | MVP |
| Conversations | `POST /v1/conversations` | Upload a real call (audio or transcript) with metadata; 202 | learner, manager | phase 2 |
|  | `GET /v1/conversations/{id}` | Status, transcript, segments, events | owner, their managers | MVP |
|  | `GET /v1/conversations/{id}/score` | `conversation_score` (7.10.3) | owner, their managers | MVP |
|  | `GET /v1/conversations/{id}/objections` | `objection_analysis` (7.10.2) | owner, their managers | MVP |
|  | `POST /v1/conversations/{id}/comments` | Manager comment on a transcript line | manager | MVP |
|  | `POST /v1/conversations/{id}/rescore` | Re-run under a model version | platform_admin | MVP |
| Learner | `GET /v1/users/{id}/skills` | Skill levels, rolling scores, trend | self, managers | MVP |
|  | `GET /v1/users/{id}/coaching` | Active focus skills, queued triggers, recommended drills | self, managers | MVP |
|  | `GET /v1/users/{id}/history` | Scored conversations over time | self, managers | MVP |
| Assignments | `POST /v1/assignments`, `GET /v1/assignments?assignee=` | Assign a scenario, drill or lesson to a user or team | manager | MVP |
| Certification | `GET /v1/certifications`, `POST /v1/certifications/{code}/attempts` | Exams and attempts; an attempt starts a role-play with hints and replay disabled | learner | MVP |
| Team | `GET /v1/teams/{id}/skills-heatmap` | Rep × skill levels | manager | MVP |
|  | `GET /v1/teams/{id}/coaching-queue` | Reps ranked by coaching priority (7.4) | manager | MVP |
| CRO | `POST /v1/integrations/crm/{provider}/sync` | Pull deals, contacts, stage history | org_leader | phase 3 |
|  | `GET /v1/deals/{id}/risk` | Deal risk categories and total | manager, org_leader | phase 3 |
|  | `GET /v1/cro/dashboard/{name}` | Dashboard data (pipeline_health, forecast_confidence, constraint_diagnosis, coaching_impact) | org_leader | phase 3 |
|  | `GET /v1/cro/diagnostic` | `cro_diagnostic` (7.10.6) | org_leader | phase 3 |
| Admin | `GET/PUT /v1/admin/weight-configs/{scope}` | Weights and thresholds | org_leader (org scope), platform_admin | MVP |
|  | `GET /v1/admin/model-versions` | Versions and calibration metrics | platform_admin | MVP |
| Webhooks | `POST /v1/webhooks` | Subscribe to section 6 events | org_leader, platform_admin | phase 2 |

### 8.2 Example contract: start a role-play

Request `POST /v1/roleplay/sessions`:

```json
{"scenario_code": "RP-03", "difficulty": "standard", "mode": "text"}
```

Response `201`:

```json
{
  "session_id": "uuid",
  "conversation_id": "uuid",
  "persona": {"name": "Priya", "role": "HR lead", "public_brief": "Warm and chatty. Booked this call after a webinar."},
  "goal": "Find the real pain and what it costs",
  "skills_tested": ["problem_expansion", "diagnostic_depth", "semantic_mirroring"],
  "time_limit_min": 12,
  "realtime_url": null
}
```

Errors: `forbidden` if the scenario is a certification the learner has not unlocked; `conflict` if the learner has an unfinished session on the same scenario. [GUESS]

### 8.3 Added for experts, cadences and written drills

| Area | Method and path | Purpose | Roles | Phase |
| --- | --- | --- | --- | --- |
| Experts | `GET /v1/experts`, `GET /v1/experts/{expert_id}` | Experts and their approach to each topic, for side-by-side views | all | MVP |
| Cadences | `GET /v1/cadences` | Outreach cadences with steps and templates | all | MVP |
| Drills | `POST /v1/drills/written-outreach` | Submit an email or voicemail for a cadence step; returns a score and a better version | learner | MVP |

`POST /v1/roleplay/sessions` also accepts an optional `expert_lens_id` (one of the scenario's `expert_lenses`). The full list lives in [`api/openapi.yaml`](../../api/openapi.yaml).

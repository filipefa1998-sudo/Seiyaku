# 5. Data model

The `conversation` is the hub: a role-play, a certification attempt and an uploaded real call are all one `conversation` row with a different `source_type`, so one pipeline scores all three and a rep's skill level draws on all of them. [DECISION, following Filipe's choice of one platform]

```mermaid
erDiagram
  organization ||--o{ team : has
  organization ||--o{ user : has
  team ||--o{ user : "has members"
  user ||--o{ conversation : "owns"
  user ||--o{ skill_level_record : "has"
  user ||--o{ assignment : "receives"
  scenario ||--o{ buyer_persona : "has 1-4"
  scenario ||--o{ roleplay_session : "is played in"
  roleplay_session ||--|| conversation : "creates"
  deal ||--o{ conversation : "has calls"
  conversation ||--o{ utterance : has
  conversation ||--o{ stage_segment : has
  conversation ||--o{ conversation_event : has
  conversation_event ||--o{ event_signal : has
  conversation_event ||--o{ skill_evidence : has
  conversation ||--o{ objection_event : has
  conversation ||--o{ conversation_score : "scored as"
  conversation_score ||--o{ skill_score : has
  conversation_score ||--o{ stage_score : has
  conversation ||--o{ trigger_firing : fires
  trigger_firing ||--o{ coaching_recommendation : yields
  skill_domain ||--o{ skill : contains
  skill ||--o{ micro_skill : contains
  skill ||--o{ skill_evidence : "is evidenced by"
  friction ||--o{ objection_entry : groups
  objection_entry ||--o{ objection_phrase : has
  objection_entry ||--o{ objection_event : "matches"
  expert ||--o{ expert_approach : writes
  cadence ||--o{ cadence_step : has
  coaching_trigger_def ||--o{ trigger_firing : defines
```

Read the lines as "one to many". The full field lists are in the tables below.

Arrows read "one to many". Deals own conversations (a real call can belong to a deal); conversations are scored into the scoring tables; the Knowledge layer defines the skills, frictions and triggers every score refers to.

**Conventions** [GUESS: engineering defaults to confirm with the dev team]

- Primary keys are UUIDs. Every row carries `org_id` (row-level security by org), `created_at`, `updated_at`.
- Analysis tables (`conversation_event`, `event_signal`, `skill_evidence`, `buyer_state_event`, `objection_event`, `trigger_firing`) are append-only and carry `model_version_id`. Re-scoring writes new rows under a new model version; it never edits old ones.
- Knowledge-layer content is versioned (`content_version_id`); a published version is immutable, and scores record which content version they used.
- Enum columns hold the canonical values from section 4. Content IDs that humans cite (INS-001, T2.1, CR-004, `ECON`) are stored as a stable `code` next to the UUID.
- The knowledge graph (section 4.3 links, trigger-to-drill, signal-to-skill, POSSIBLY_CAUSED_BY) lives in one relational `graph_edge` table in v1, not a graph database. [GUESS]
- Embeddings for insights, language patterns and catalog phrases sit in a vector column on those rows for retrieval. [GUESS]

### 5.1 People and org

| Entity | Key fields | Relationships |
| --- | --- | --- |
| `organization` | name, industry, sales_motion, plan, settings (JSON) | has many teams, users, weight_configs |
| `team` | org_id, name, manager_user_id | has many users through team_membership |
| `user` | org_id, email, name, roles[] (section 2), track, timezone, language | has many conversations, skill_level_records, assignments |

### 5.2 Knowledge layer

| Entity | Key fields | Relationships |
| --- | --- | --- |
| `skill_domain` | domain_id, name, definition, score_weight | has many skills |
| `skill` | skill_id, skill_code, domain_id, definition, primary_stage, secondary_stages[] | has many micro_skills; graph edges DEPENDS_ON, SUPPORTS |
| `micro_skill` | micro_skill_id, skill_id, definition, positive_signals[], negative_signals[] | evidenced by signals |
| `graph_edge` | from_type, from_id, edge_type, to_type, to_id, strength 0 to 1 | edge_type from the research list: DEPENDS_ON, SUPPORTS, INDICATES, INFLUENCES, DIAGNOSES, RECOMMENDS_DRILL, IMPROVES, POSSIBLY_CAUSED_BY, CONTRIBUTES_TO |
| `friction` | friction_code, name, worry, how_it_sounds, how_it_hides, first_move | has many objection_entries |
| `objection_entry` | code, category title, friction_code, secondary_friction, stage, ask_first, example_reply, mistakes[], resolved_when[], marker, credited_expert | has many objection_phrases; the human catalog row Filipe insists on keeping |
| `objection_phrase` | objection_entry_id, text, is_primary, embedding | detection uses these as examples |
| `insight` | code (INS-###), insight, why_it_works, sounds_like[], do_signals[], dont_signals[], stage, also_used_in[], domain_id, buyer_psychology_tags[], friction_codes[], trigger_codes[], level 1 to 4, confidence 1 to 5, priority 1 to 5, evidence_strength, source_type, expert_names[], merged_from[], industry_examples (JSON), embedding, active | the 15-field card plus ingestion fields (priority, source, embedding) [SOURCE: insight library + ingestion schema, merged] |
| `language_pattern` | code, kind (question or statement), text, intent_tag, stage, skill_ids[], buyer_state_effect, misuse_risk, embedding | linked to insights and catalog entries |
| `coaching_trigger_def` | code (T2.1 or CR-001), family, name, condition (rule JSON), severity, primary_skill_id, success_signal, retrigger_rule | RECOMMENDS_DRILL edges |
| `drill` | code, name, type (roleplay, repetition, rewrite, review), scenario_id?, instructions | IMPROVES skill edges |

**Experts (added 2026-12-02).** Filipe wants every expert's approach shown, since they differ and sometimes cross into each other's tactics. `expert`: code, name, known_for, approach_summary, signature_methods[], sources[] (books, podcasts, links). `expert_approach`: expert_id, topic_type (skill, stage, friction, objection_entry, cadence_step), topic_id, approach (how this expert handles it), sample_phrases[], contrasts_with_expert_ids[], source_ref. Insight cards and catalog entries link to experts through `expert_ids[]`, and experts are credited by name.

### 5.3 Training (Seiyaku)

| Entity | Key fields | Relationships |
| --- | --- | --- |
| `track`, `module`, `lesson` | code (B1, R7, M3, O2), title, level, skill_ids[], feature codes (L, RP, S, OH, C) | 4 tracks, 43 modules [SOURCE: curriculum map v0.2] |
| `scenario` | code, title, level, call_type, stage_scope[], goal, must_hit_moments[], scored_skill_ids[], time_limit_min, difficulty_levels[], is_certification | has 2 to 3 buyer_personas (variants) |
| `buyer_persona` | scenario_id, name, role, company, public_brief, hidden_profile (needs, pains, facts revealed only to good questions), objection_triggers[] (friction_code, fire_condition), starting buyer_state, starting commitment_stage, hang_up_threshold, buying_group_role (economic_buyer, champion, influencer, user, blocker), starting champion_score 1 to 10 |  |
| `roleplay_session` | user_id, scenario_id, persona_ids[] (1 to 4 AI buyers in one session), difficulty, mode (voice or text), hints_used, end_reason (wrapped_up, buyer_hung_up, timeout), conversation_id | one session = one conversation |
| `assignment` | assigner_user_id, assignee (user or team), target (scenario, drill, lesson), due_at, status |  |
| `certification_exam` | code (CERT-1 to CERT-5, M-CERT-1 to 3), scenario_id, pass_rules (JSON), auto_fail_rules (JSON), prerequisite_exam_id | [SOURCE: role-play design, certification rubric from the experts file] |
| `certification_attempt` | user_id, exam_id, conversation_id, result (pass, fail), failed_rules[], reviewer_user_id |  |

**Outreach cadences (added 2026-12-02).** `cadence`: code, name, audience, length_days, touch_count, expert_ids[]. `cadence_step`: cadence_id, day, order, channel (`call`, `email`, `voicemail`, `linkedin`), purpose, template_id. `message_template`: channel, subject, body, variables[], expert_id. The launch cadence is the 14-touch, 21-day multi-channel sequence ending in a breakup email, from Filipe's SOP handbook upload. A written-outreach drill has the learner write the email or voicemail for one step; the AI scores it against the `written_outreach` rubric.

### 5.4 Conversation analysis

Field lists follow the research event schema. [SOURCE: event schema sections 4 to 11]

| Entity | Key fields |
| --- | --- |
| `conversation` | source_type, user_id (rep or learner), deal_id?, scenario_id?, call_type, industry, mode, started_at, duration_s, language, transcript_uri, audio_uri?, status (received, processing, scored, failed), model_version_id |
| `participant` | conversation_id, speaker (rep, buyer, other), display_name, persona_id?, contact_id? |
| `utterance` | conversation_id, participant_id, seq, t_start_ms, t_end_ms, text |
| `stage_segment` | conversation_id, stage_id, seq, t_start_ms, t_end_ms, stage_confidence 0 to 100, stage_quality_score 0 to 100 |
| `conversation_event` | conversation_id, utterance_ids[], speaker, event_type, stage_id, intent_tag, text, confidence 0 to 100, sequence_position, parent_event_id |
| `event_signal` | event_id, signal_category, signal_code, pattern_detected, evidence_source, strength 0 to 1 |
| `skill_evidence` | event_id, skill_id, micro_skill_id?, direction, strength 0 to 1, evidence_source |
| `event_relationship` | event_id_1, event_id_2, relationship_type |
| `buyer_state_event` | conversation_id, event_id, buyer_state, value 0 to 1, commitment_stage 1 to 7 |
| `sequence_validation` | conversation_id, rule_id (SEQ-01 to 05), passed, severity 0 to 1, evidence_event_ids[] |
| `objection_event` | conversation_id, event_id, objection_entry_id?, friction_code, secondary_friction?, verbatim, stage_id, state, is_hidden, stacked_with[], resolved_at_event_id?, response_moves_used[] |
| `conversation_metrics` | talk_ratio_rep, question_count, avg_question_depth 0 to 5, follow_up_depth_max, objection_count, clarification_count, summary_count, decision_signal_count, hesitation_signal_count, silence_after_question_avg_ms, interruptions, pace_variance |

### 5.5 Scoring and coaching

| Entity | Key fields |
| --- | --- |
| `model_version` | version (semver), released_at, prompt_versions (JSON), signal_library_version, weight_config_id, calibration_metrics, change_log |
| `weight_config` | scope (global, org, industry), stage_weights, domain_weights, layer_weights, thresholds (JSON) [CONFIGURABLE] |
| `conversation_score` | conversation_id, model_version_id, total 0 to 100, band, stage_layer, skill_layer, sequencing_layer, buyer_movement_layer, delivery_layer (nullable in text mode), outcome_commitment_stage, weakest_stage_id, confidence 0 to 1, reasons[] |
| `stage_score`, `skill_score` | conversation_score_id, stage_id or skill_id, score 0 to 100, evidence_count, missing_signals[], reason |
| `trigger_firing` | trigger_code, user_id, conversation_id?, deal_id?, severity, root_cause_skill_id, evidence (JSON), status (queued, active, resolved, suppressed) |
| `coaching_recommendation` | trigger_firing_id, kind (win, priority), skill_id, quote_event_id, better_line, drill_id, replay_from_event_id |
| `focus_skill` | user_id, skill_id, week_start, source_trigger_id, status; max 2 active per user per week |
| `skill_level_record` | user_id, skill_id, rolling_score 0 to 100, level, sessions_counted, trend, computed_at |
| `coaching_session`, `transcript_comment` | manager notes on a rep and on a transcript line |

### 5.6 Deals and CRO (phase 3)

| Entity | Key fields |
| --- | --- |
| `account`, `contact` | crm_ids, name, industry, size; contact role (economic_buyer, champion, influencer, user, blocker), champion_score 1 to 10 |
| `deal` | owner_user_id, account_id, deal_stage, amount, currency, close_date, forecast_category (pipeline, best_case, commit, closed), MEDDPICC fields (one status per `meddpicc_element`: unknown, partial, confirmed, plus evidence_conversation_id), timeline_defined, is_sample, next_step_text, next_step_due_at |
| `deal_stage_transition` | deal_id, from_stage, to_stage, at, evidence_conversation_id? |
| `forecast_submission` | user_id, period, deal_id, category, probability, submitted_at |
| `deal_risk_signal` | deal_id, risk_category (clarity, trust, value, stakeholder, urgency, commitment, momentum, process), score 0 to 100, inputs (JSON) |
| `metric_snapshot` | scope (rep, team, org), metric_code, period, value; one row per metric per day |

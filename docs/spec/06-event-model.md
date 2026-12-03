# 6. Event model

System events are messages one module publishes and others consume. They are not the same as `conversation_event` rows (moments inside a call, section 5.4). Names are `domain.past_tense_verb`, lowercase. [DECISION: the research mixed `objection_unresolved`, `next_step_missing` and `next_step.missing`; all are normalized to this pattern]

**Envelope** (every event):

```json
{
  "event_id": "uuid",
  "event_name": "coaching_trigger.fired",
  "schema_version": 1,
  "occurred_at": "2026-12-02T18:00:00Z",
  "org_id": "uuid",
  "actor_user_id": "uuid or null",
  "subject": {"type": "conversation", "id": "uuid"},
  "model_version": "1.0.0",
  "payload": {}
}
```

Delivery is at-least-once; consumers dedupe on `event_id`. Events are stored for replay. [GUESS] Mode: **post-call** for everything in v1; **live** is listed for events a future in-call guidance feature would need.

| Event | Fires when | Payload (besides envelope) | Consumers | Mode |
| --- | --- | --- | --- | --- |
| `conversation.received` | Upload completes or a role-play session ends | source_type, user_id, scenario_id?, deal_id?, duration_s | Ingestion | post-call |
| `conversation.transcribed` | Utterances stored with speakers and timestamps | utterance_count, rep_talk_ratio | CI | post-call |
| `conversation.stage_detected` | A stage segment is closed | stage_id, seq, t_start_ms, t_end_ms, stage_confidence | CS, UI timeline | live later |
| `buyer_signal.detected` | A buyer signal is above its confidence threshold | signal_category, signal_code, event_id, strength, stage_id | OI, CS | live later |
| `buyer_state.updated` | A tracked buyer state changes by 0.1 or more, or commitment_stage changes | buyer_state, from, to, commitment_stage, event_id | CS, role-play engine | live |
| `objection.detected` | Objection event classified | objection_event_id, friction_code, objection_entry_id?, verbatim, stage_id, is_hidden | CS, CRO, UI | live later |
| `objection_stack.detected` | Two or more objections within one buyer turn or 2 turns | objection_event_ids[], friction_codes[] | CS | post-call |
| `objection.resolved` / `objection.unresolved` | Resolution signal seen / conversation ends without one | objection_event_id, friction_code, moves_used[] | CS, CRO | post-call |
| `objection.recurring` | Same friction in an earlier conversation of the same deal or learner | friction_code, prior_conversation_ids[] | CS (trigger T5.2) | post-call |
| `sequence_rule.violated` | A SEQ rule fails | rule_id, severity, evidence_event_ids[] | CS | post-call |
| `anti_pattern.detected` | An anti-pattern from 4.11 matches | anti_pattern_id, evidence_event_ids[], measured_value | CS | post-call |
| `next_step.missing` | Conversation ends with no dated next step | last_stage_id | CS (T1.3), CRO | post-call |
| `conversation_score.calculated` | Score written | conversation_score_id, total, band, layers{}, weakest_stage_id, confidence | Seiyaku debrief, manager view, progression | post-call |
| `coaching_trigger.fired` | A trigger condition is met | trigger_code, family, severity, root_cause_skill_id, evidence{} | Coaching queue, manager view | post-call |
| `skill_gap.detected` | A skill's rolling score is below the learner's target level | skill_id, rolling_score, target_level | Focus-skill planner | post-call |
| `skill_level.updated` | A rolling level changes | skill_id, from_level, to_level, sessions_counted | Learner, manager | post-call |
| `focus_skill.assigned` | Planner picks this week's 2 focus skills | skill_ids[], source_trigger_codes[] | Learner home | daily |
| `assignment.created` / `assignment.completed` | Manager assigns, learner finishes | assignment_id, target, due_at, result | Notifications | instant |
| `roleplay.session_started` / `roleplay.session_ended` | Learner starts or ends a session | session_id, scenario_id, persona_id, difficulty, mode, end_reason, hints_used | Ingestion, analytics | instant |
| `certification.attempt_completed` | Exam scored | exam_code, result, failed_rules[] | Learner, manager, org gates | post-call |
| `insight.published` | content_editor publishes a card or catalog entry | code, content_version_id | Retrieval index | instant |
| `deal_risk.updated` (phase 3) | Deal risk recalculated after a call or CRM change | deal_id, risk_categories{}, total | CRO | daily |
| `pipeline_health.updated` (phase 3) | Pipeline metrics recalculated | pipeline_health_score, coverage_ratio, stage_distribution | CRO dashboards | daily |
| `forecast_risk.detected` (phase 3) | forecast_confidence_score below threshold | risk_signals[], deal_ids[], confidence_score | CRO | daily |
| `conversion_drop.detected` (phase 3) | Stage conversion falls beyond allowed variance | stage, conversion_rate, baseline, root_cause_signals[] | CRO | daily |

[SOURCE: event names from the five research extraction prompts and the completed CRO extraction; payloads GUESS where the research gave only names]

# 7. AI intelligence logic

The language model reads and labels; deterministic code scores. LLM calls turn a transcript into stage segments, events, signals, evidence and objection labels as strict JSON (7.10); every number in sections 7.2 to 7.9 is then computed by versioned code from those labels. That keeps scores reproducible, explainable and re-runnable when weights change. [DECISION]

### 7.1 Analysis passes

| Pass | Input | Output (schema) | Method |
| --- | --- | --- | --- |
| 1. Segment and classify | Utterances | `conversation_event[]`, `stage_segment[]` | LLM, one idea and one intent per event [SOURCE: event schema rule 14] |
| 2. Signals and evidence | Events + skill signal definitions | `event_signal[]`, `skill_evidence[]` | LLM with the skill-to-signal matrix in context; delivery features from audio (voice only) |
| 3. Buyer state | Events | `buyer_state_event[]` | LLM, per buyer turn |
| 4. Objections | Buyer events + catalog phrases | `objection_analysis` (7.10.2) | Embedding similarity to `objection_phrase` + LLM classification to friction |
| 5. Rules | All of the above | `sequence_validation[]`, anti-patterns, metrics | Deterministic code |
| 6. Score and coach | All of the above | `conversation_score`, `trigger_firing[]`, `coaching_recommendation[]` | Deterministic code; LLM only writes the "better line" and the plain-language reason text |

### 7.2 Conversation score

Five layers, each 0 to 100. [SOURCE: Conversation Score Model v1]

```latex
\text{ConversationScore} = 0.30\,S_{stage} + 0.30\,S_{skill} + 0.15\,S_{seq} + 0.15\,S_{buyer} + 0.10\,S_{delivery}
```

Role-play is text (decided 2026-12-02), so the delivery layer measures written delivery: message length, hedging words, question stacking and over-promising. It keeps its 0.10 weight. [SOURCE: role-play design, text version]

**Stage layer.** Weighted mean over the stages the conversation (or scenario) contains, with weights re-normalized to 1 over those stages. [SOURCE: stage weights; re-normalization GUESS]

| Stage | opening | discovery | problem_expansion | qualification | value_positioning | objection_handling | closing | next_step |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Weight | 0.05 | 0.15 | 0.15 | 0.10 | 0.15 | 0.15 | 0.15 | 0.10 |

For `cold_call` conversations, a separate stage profile applies: prospecting 0.50, opening 0.20, discovery 0.15, next_step 0.15 (the goal is a booked meeting). [GUESS]

A stage score is the share of its required signals present, scaled by quality: for example closing = alignment summary 40% + decision readiness test 30% + next step clarity 30%. Discovery = situation clarity 20% + problem identification 30% + diagnostic depth 50%. Value positioning = buyer language reuse 25% + relevance confirmation 25% + decision criteria alignment 30% + cognitive simplicity 20%. [SOURCE: score model section 16] Other stages: equal weights over their listed signals until calibrated. [GUESS]

**Skill layer.** Each skill with at least one evidence event gets a 0 to 5 rating against its rubric, times 20. A skill with no evidence is "not observed" (null), not zero. Domain score = mean of its observed skills. Skill layer = weighted mean of domains with weights re-normalized over observed domains. [DECIDED 2026-12-02 with the role-play design: anchored 0 to 5 levels are what the experts' calibration rules need, the research batches and the SOP handbook scorecards already use 0 to 5, and × 20 keeps Score Model v1 unchanged]

| Domain | Weight |
| --- | --- |
| discovery_diagnosis | 0.20 |
| buyer_psychology | 0.15 |
| value_communication | 0.15 |
| objection_intelligence | 0.15 |
| conversation_control | 0.10 |
| commitment_progression | 0.10 |
| active_listening | 0.10 |
| delivery_mechanics | 0.05 |
| sequencing_call_architecture | 0 (scored in the sequencing layer) |
| stakeholder_navigation | 0 in v1, scored and shown, weight to set after calibration |

[SOURCE: domain weights v1] Industry adjustments (SaaS: raise stakeholder_navigation and diagnostic_depth; fintech: raise risk_perception_shaping and proof_alignment; home services: raise delivery and trust) are stored as `weight_config` overrides, values to calibrate. [SOURCE: score model section 13; values GUESS]

**Sequencing layer.**

```latex
S_{seq} = \max\Big(0,\ 100 - \sum_{r \in \text{failed}} p_r \cdot severity_r\Big)
```

Penalties p: SEQ-01 25, SEQ-02 20, SEQ-03 15, SEQ-04 15, SEQ-05 25; severity 0 to 1 from the rule. [GUESS: values]

**Buyer movement layer.** For the six scored states (trust, problem_ownership, urgency, clarity, decision_confidence, and risk_perception inverted), take the change from the first third to the last third of the call, each in −1 to 1. [GUESS]

```latex
S_{buyer} = 50 + 50 \cdot \frac{1}{6}\sum_{k} \Delta_k
```

Polite agreement without a behavioral commitment adds 0. Hesitation rising after value presentation subtracts. [SOURCE: score model section 8]

**Delivery layer** (text mode): mean of four 0 to 100 sub-scores for message length, hedging words, question stacking and over-promising. Later, in voice mode: mean of pace_stability, silence_use, tonal_certainty, emphasis_control, tempo_alignment sub-scores, minus 5 points per interruption of the buyer beyond the first, floor 0. [GUESS: penalty]

**Bands** [SOURCE]

| Score | Band (`band`) | Shown to the learner |
| --- | --- | --- |
| 90 to 100 | `elite` | Elite execution |
| 80 to 89 | `strong` | Strong execution |
| 70 to 79 | `competent` | Competent, with clear room to improve |
| 60 to 69 | `inconsistent` | Inconsistent, the deal is at risk |
| below 60 | `breakdown` | Breakdown, coaching required |

**Weakest stage** = the stage with the largest weight × (100 − stage score); the debrief names it and its missing signals. [SOURCE: stage breakdown diagnostics]

**Outcome** (how far the buyer committed, `commitment_stage` 1 to 7 at the end) is stored and shown next to the score, never inside it. [SOURCE: role-play design]

### 7.3 Rep behavior metrics and thresholds

| Metric | Good | Warning | Critical | Source |
| --- | --- | --- | --- | --- |
| Rep talk share, whole call | 30% to 50% | 50% to 70% | above 70% (`over_talking`) | role-play design; 50% is the Cert 1 fail line for discovery |
| Follow-up depth on one problem | 3 or more layers | 2 | 0 to 1 (T2.1) | trigger library |
| Problem expansion depth before pitching | 3 or more | 2 | below 2 (`premature_pitch`) | role-play design |
| Pause after a question | 1.5 to 3 s | 0.8 to 1.5 s | under 0.8 s or interrupts (T8.2) | role-play design; lower bands GUESS |
| Question depth (buyer answer depth 0 to 5) | average 3 or more | 2 to 3 | below 2 | question impact model; bands GUESS |
| Next step | dated, owner named | vague ("I'll follow up") | none (SEQ-05, T1.3) | research |
| Questions stacked in one turn | 1 | 2 | 3 or more | GUESS |

All thresholds are `weight_config` values. [CONFIGURABLE]

### 7.4 Coaching logic

1. **Evaluate triggers.** After each scored conversation, evaluate every T-trigger's rule against that conversation. Weekly, evaluate CR-triggers against the last 30 days (rep pattern over at least 5 conversations). [GUESS: windows]
2. **Find the root cause.** For each fired trigger, walk `DEPENDS_ON` edges upstream from its primary skill and pick the earliest skill whose rolling level is below proficient. A fumbled price objection with a low quantification score is coached as impact questioning, not objection scripts. [SOURCE: role-play design]
3. **Prioritize.** priority = severity (1 to 3) × tier weight (tier 1 = 3: discovery depth, objection navigation, commitment advancement, process adherence; tier 2 = 2: value communication, conversation control, question precision; tier 3 = 1: tonality, storytelling, polish) × recurrence (1 + 0.5 per repeat in 30 days). [SOURCE: CRO coaching tiers; multiplier GUESS]
4. **Cap focus.** At most 2 active `focus_skill` per learner per week; the rest queue. [SOURCE]
5. **Re-fire and clear.** A skill below proficient in 3 scored conversations in a row re-fires its trigger. A trigger clears when its success signal holds for 3 conversations (T8.2 clears on longer pauses after questions). [GUESS: 3; SOURCE: success signals]
6. **Debrief content.** Score, band, one win (quoted), top 2 priorities each with a plain reason, a better line and a drill, a deal-risk flag, the trend line, and replay-from-moment links. Reasons cite evidence: "Your discovery score is 62 because you asked impact questions but never quantified them." [SOURCE: role-play design]
7. **Low confidence.** If conversation confidence is below 0.6, coaching wording turns exploratory ("it looks like…") and no level changes are made. [SOURCE: research confidence model idea; threshold GUESS]

### 7.5 Skill progression

- Rolling skill score = mean of the last 10 conversations in which the skill was observed (role-play, certification and real calls together, per Filipe's one-platform choice). Fewer than 3 observations = level not shown yet. [SOURCE: rolling 10; min 3 DECIDED 2026-12-02]
- Level mapping: below 40 beginner, 40 to 59 developing, 60 to 74 proficient, 75 to 89 advanced, 90 and up elite. [DECIDED 2026-12-02, same as the role-play design]
- Regression: a negative trend over 3 consecutive weeks raises `skill_gap.detected`. Plateau: no level change in 6 weeks with at least 10 observations. [SOURCE: CRO rep predictability; windows GUESS]
- Next scenario difficulty unlocks at a session score of 70. [GUESS, from role-play design]

### 7.6 Objection detection

- Candidate: any buyer event with an `objection_signal` or `hesitation_signal` above 0.5.
- Match: cosine similarity to catalog `objection_phrase` embeddings (top 5) plus an LLM call that returns friction_code, objection_entry_id (or none) and confidence.
- Thresholds: confidence 0.6 or more creates an `objection_event`; 0.8 or more is shown to the learner as a named objection; below 0.6 is stored as `latent`. [GUESS]
- Hidden objections: polite exits ("just send info", "we'll review internally", "interesting idea") and false agreement ("makes sense" with no next step) are tagged `is_hidden = true`. [SOURCE: objection library]
- Resolution: resolved when the buyer shows that friction's resolution signals (for ECON: talks about ROI or implementation, compares outcomes instead of prices). [SOURCE: catalog "resolved when"]
- Upstream diagnosis: late objections map to the earlier miss (price → value never quantified; "need to think" → decision criteria unclear; "send me something" → no urgency or relevance; "too busy" → consequences unexplored; "talk to my team" → stakeholders unmapped). Stored as POSSIBLY_CAUSED_BY edges and used in 7.4 step 2. [SOURCE]

### 7.7 AI buyer (role-play engine)

- The buyer is an LLM persona with a hidden state: the persona's hidden profile, the 7 buyer states, commitment_stage, and six certainty gaps (problem, solution, outcome, trust, decision, risk). [SOURCE: role-play design]
- After every learner turn the engine runs a fast classification of that turn (question depth 0 to 5, intent, anti-patterns), updates the buyer state, then generates the buyer's reply from the new state. Hidden facts are revealed only after a question of depth 3 or more on that topic. [GUESS: depth 3]
- Objections fire from open gaps and from each persona's `objection_triggers` (a price mention before value, a pushy close, a weak answer). Skipping quantification makes a price objection more likely. [SOURCE]
- The buyer hangs up when trust falls below 0.2 or after 3 consecutive pressure moves. [GUESS] A hang-up is a valid outcome.
- Buyer state is hidden by default and visible on `guided` difficulty. Each hint lowers the session score by 2 points. [SOURCE: hints lower score; 2 points GUESS]
- Response latency target: buyer reply starts within 1.5 s in voice mode. [GUESS]

**Multi-persona sessions (in v1).** A session can hold 1 to 4 AI buyers: core scenario 6 uses 2 (champion and CFO), and the buying-group pack's committee call uses 3 to 4. [SOURCE: role-play design, "Buying-group pack (Elite)"]

- Each persona keeps its own hidden facts, buyer states, commitment stage, trust and `champion_score` (1 to 10, shown next to the 0 to 5 skill scale and never mixed into it).
- After each learner turn, a turn manager picks who speaks next: the persona the learner addressed, or else the one with the strongest pending reaction. Personas who are ignored for several turns lose trust. [GUESS: selection rule]
- `buyer_turn` (7.10.4) then returns `speaker_persona_id` and a `personas[]` array with each persona's state, plus the reply of the persona who speaks.
- Scoring adds `stakeholder_navigation` evidence per persona: addressed by name, brought in with a question, recap for a late joiner.

### 7.8 Knowledge retrieval

Used for the "better line", lesson recommendations and (later) live guidance. [SOURCE: ingestion extraction, ranking weights]

```latex
relevance = 0.30\,stage + 0.25\,skill + 0.15\,buyer_state + 0.15\,objection + 0.10\,confidence + 0.05\,effectiveness
```

Each term is a 0 to 1 match between the retrieval context and the card. Filters: objection detected → objection-specific cards first; weak trust signals → trust cards; unclear decision criteria → clarity cards; weak urgency → problem expansion cards. Cards marked `field_tested` get +0.05 (Filipe or his contacts confirmed them). [GUESS: the bonus] Insight `priority` 1 to 5 follows the research's training priority model (5 = seen in top performers and tied to win rate; 1 = situational).

### 7.9 CRO formulas (phase 3)

[SOURCE: completed CRO dev-spec extraction, metrics 001 to 006 and signals 001 to 005]

| Metric | Formula | Read as |
| --- | --- | --- |
| Pipeline coverage | total_pipeline_value / revenue_target | under 2.5 insufficient; 2.5 to 3.5 healthy; over 3.5 qualification may be loose |
| Stage conversion | deals_entering_stage(n+1) / deals_entering_stage(n) | falling = skill or qualification breakdown |
| Stage duration | avg(stage_exit − stage_entry) | rising = velocity constraint |
| Pipeline velocity | (opportunities × avg deal value × win rate) / avg cycle length |  |
| Qualification score | qualification signals present / required signals | low = inflated pipeline |
| Pipeline distribution | std_dev(deal_count_by_stage) | high = congestion |

Composite scores (each 0 to 100, weights GUESS at equal until calibrated):

- **Forecast confidence** = pipeline health, buyer commitment strength (next meeting scheduled and confirmed), rep calibration accuracy (predicted vs actual), stakeholder completeness (economic buyer, champion), timeline stability (close-date changes). Commit deals missing multi-threading, criteria, economic buyer, timeline or next meeting downgrade it automatically.
- **Rep predictability** = skill score average, skill score variance (inverted), trend direction, forecast accuracy history, process adherence.
- **Constraint diagnosis**: coverage below threshold → `pipeline_problem`; else conversion below benchmark → `conversion_problem`; else stage duration above benchmark → `velocity_problem`; rep performance variance above range → `execution_problem`. Root causes: late-stage losses with high objection frequency → `value_communication_gap`; stalls with missing next steps → `commitment_advancement_gap`.
- **Constraint severity** = revenue impact × frequency × stage influence breadth × forecast risk correlation × variance contribution, each normalized 0 to 1.

### 7.10 AI output JSON schemas

All LLM outputs are validated against these JSON Schemas before anything is stored; a failed validation retries once, then marks the conversation `failed` with the validation error. Field names and enums are exactly those of section 4. [DECISION]

**7.10.1 `conversation_analysis`** (passes 1 to 3)

```json
{
  "conversation_id": "uuid",
  "model_version": "1.0.0",
  "segments": [
    {"stage_id": "problem_expansion", "seq": 3, "t_start_ms": 182000, "t_end_ms": 305000, "stage_confidence": 86}
  ],
  "events": [
    {
      "event_ref": "e14",
      "utterance_ids": ["u31"],
      "speaker": "rep",
      "event_type": "question",
      "stage_id": "problem_expansion",
      "intent_tag": "quantify",
      "text": "How is that affecting revenue?",
      "confidence": 90,
      "parent_event_ref": "e12",
      "signals": [{"signal_category": "question_signal", "signal_code": "impact_question", "evidence_source": "language", "strength": 0.92}],
      "skill_evidence": [{"skill_id": "problem_expansion", "micro_skill_id": "impact_questioning", "direction": "positive", "strength": 0.88}]
    }
  ],
  "relationships": [{"from": "e14", "to": "e12", "relationship_type": "deepens"}],
  "buyer_states": [
    {"event_ref": "e15", "buyer_state": "urgency", "value": 0.55, "commitment_stage": 3}
  ],
  "confidence": 0.84
}
```

**7.10.2 `objection_analysis`** (pass 4; one object per conversation)

```json
{
  "detected_objections": [
    {
      "event_ref": "e41",
      "verbatim": "Honestly the price seems high for what it is.",
      "friction_code": "ECON",
      "secondary_friction": "CONF",
      "objection_entry_code": "OBJ-ECON-01",
      "is_hidden": false,
      "stage_id": "value_positioning",
      "state": "unresolved",
      "likely_upstream_miss": "value_not_quantified",
      "response_moves_used": ["acknowledge", "reframe"],
      "moves_missing": ["clarify", "isolate"],
      "confidence": 0.87
    }
  ],
  "primary_objection_ref": "e41",
  "stacked_groups": [],
  "recommended_followup_questions": ["Compared to what?"],
  "recommended_catalog_entry_codes": ["OBJ-ECON-01"],
  "confidence": 0.85
}
```

**7.10.3 `conversation_score`** (pass 6, computed; the LLM only fills `reason`, `better_line` and `win.why`)

```json
{
  "conversation_id": "uuid",
  "model_version": "1.0.0",
  "total": 74,
  "band": "competent",
  "layers": {"stage": 76, "skill": 71, "sequencing": 75, "buyer_movement": 68, "delivery": null},
  "stage_scores": [{"stage_id": "discovery", "score": 80, "missing_signals": []}],
  "skill_scores": [{"skill_id": "problem_expansion", "score": 60, "evidence_count": 4, "reason": "Asked impact questions but never quantified them."}],
  "weakest_stage": {"stage_id": "value_positioning", "missing_signals": ["buyer_language_reuse", "decision_criteria_alignment"]},
  "sequence_violations": [{"rule_id": "SEQ-01", "severity": 0.6, "evidence_event_refs": ["e22"]}],
  "anti_patterns": [{"anti_pattern_id": "over_talking", "measured_value": 0.72}],
  "outcome": {"commitment_stage": 4, "next_step": {"defined": true, "date": "2026-12-09"}},
  "win": {"event_ref": "e09", "quote": "What made you look at this now?", "why": "Opened discovery with a trigger question."},
  "coaching_priorities": [
    {
      "rank": 1,
      "trigger_code": "T4.2",
      "root_cause_skill_id": "problem_expansion",
      "reason": "Price came up before the cost of the problem was clear.",
      "moment_event_ref": "e41",
      "better_line": "Before we talk numbers, what is this costing you each month today?",
      "drill_code": "DRL-IMPACT-01"
    }
  ],
  "confidence": 0.82
}
```

**7.10.4 `buyer_turn`** (role-play engine, every learner turn)

```json
{
  "session_id": "uuid",
  "turn": 12,
  "learner_turn_eval": {"question_depth": 2, "intent_tag": "diagnose", "anti_patterns": []},
  "buyer_state": {"trust": 0.58, "problem_ownership": 0.40, "urgency": 0.30, "clarity": 0.50, "risk_perception": 0.45, "decision_confidence": 0.35, "commitment_readiness": 0.25},
  "commitment_stage": 3,
  "revealed_facts": ["overtime_up_18_percent"],
  "objection_fired": {"friction_code": "PRI", "text": "This isn't really urgent for us."},
  "buyer_reply": "I mean, overtime has crept up a bit this year.",
  "end_session": {"end": false, "reason": null}
}
```

**7.10.5 `insight_retrieval`**

```json
{
  "context": {"retrieval_context": "post_call_coaching", "stage_id": "problem_expansion", "skill_id": "problem_expansion", "friction_code": null, "buyer_states": ["urgency"]},
  "results": [
    {"code": "INS-015", "insight": "Expand pain through consequences before offering the solution", "sounds_like": ["What happens if this stays the same for the next 6 months?"], "relevance": 0.91, "confidence": 5}
  ]
}
```

**7.10.6 `cro_diagnostic`** (phase 3) follows the completed CRO extraction: pipeline_health_score, forecast_confidence_score, rep_predictability_score, process_integrity_score, performance_risk_signals[] (signal_name, risk_level, affected_metric, recommended_action), recommended_actions[] (priority_rank, constraint_category, recommended_intervention, expected_revenue_impact, confidence_score), diagnostic_summary (primary_constraint, root_cause, supporting_signals[]).

### 7.11 Calibration and versioning

- Before launch, score 50 to 100 labeled conversations (won, lost, no decision) and compare with Filipe's hand scores; adjust weights by correlation with outcome. [SOURCE: score calibration strategy]
- Every prompt, weight set and signal library is part of a `model_version`. Changing any of them bumps the version; old scores stay, and a re-score job can recompute history under the new version.
- Track per model version: agreement with human scores, score stability on the same transcript (re-run variance under 3 points), and JSON validation failure rate. [GUESS: 3 points]

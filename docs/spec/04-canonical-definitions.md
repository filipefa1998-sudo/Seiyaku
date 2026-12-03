# 4. Canonical definitions (ontology)

These enums are the only allowed values in the database, APIs and AI outputs. The research used up to five different stage lists and three psychology lists; each table below is the one normalized version, with the variants it replaces mapped in. All enums are versioned content in the Knowledge layer, not hard-coded. [CONFIGURABLE: content_editor can add values; renames need a migration]

### 4.1 Conversation stages (`conversation_stage`)

Eight stages, in call order, plus the `prospecting` stage 0 added below. These are where a behavior happens inside one conversation; deal stages (4.2) are a different thing. [SOURCE: score model v1 stage weights] [DECISION: score model names kept, other lists mapped in]

| Order | `stage_id` | What happens | Exit when | Also accepted from research (map on ingest) |
| --- | --- | --- | --- | --- |
| 1 | `opening` | Agenda, permission, low-pressure frame | Buyer accepts the agenda | `rapport`, `agenda_setting` |
| 2 | `discovery` | Trigger event, current situation, real problem | A specific problem is named | `problem_identification` |
| 3 | `problem_expansion` | Impact, cost of inaction, emotional consequence | Buyer states the impact in their own words | `consequence_expansion` |
| 4 | `qualification` | Desired state, priority, decision criteria, who decides | Criteria and decision process are known | `desired_state`, `decision_criteria` |
| 5 | `value_positioning` | Selective solution tied to the buyer's words, proof, price | Buyer confirms relevance | `solution_framing`, `solution_introduction` (insight library) |
| 6 | `objection_handling` | Surfacing and resolving resistance | Objection resolved or parked with a plan | `risk_resolution` |
| 7 | `closing` | Alignment recap, decision readiness, incremental commitment | Buyer agrees to a commitment | `alignment_confirmation`, `commitment` |
| 8 | `next_step` | Dated, specific next action agreed before the call ends | Next step has owner and date | `next_step_definition`, `follow_up` (in-call part only) |

- Stages can repeat and interleave in one call; segmentation records every instance. [SOURCE: event schema, mistake 1]
- Trust, value, authority, decision clarity, emotional control and delivery are **dimensions** that run through all stages, never stages. [SOURCE: insight library]

**Added 2026-12-02: stage 0, `prospecting`.** It covers first contact before a meeting exists: cold call opener, voicemail, cold email, social message and follow-up cadence touches. It exits when the prospect agrees to a meeting or conversation. It is used for `call_type = cold_call` and outreach drills, and appears in the insight library. [SOURCE: insight library, from Filipe's sales SOP handbook upload]

### 4.2 Deal stages (`deal_stage`)

`prospect`, `discovery`, `evaluation`, `proposal`, `negotiation`, `closed_won`, `closed_lost`, `no_decision`. Each org can rename and add stages, mapped to these 8. Stage entry requires buyer evidence, not rep opinion. [GUESS: list] [SOURCE: CRO OS process control layer for the evidence rule]

### 4.3 Skill domains and skills

11 domains and 54 skills (10 and 47 from the research ontology, plus prospecting below), IDs fixed forever. A skill's `skill_id` is its slug; `skill_code` is the research number. [SOURCE: master skill ontology, upload `eb8247a0…` lines 4239 to 4970]

| `domain_id` | Domain | Skills (`skill_code` `skill_id`) |
| --- | --- | --- |
| `conversation_control` | Conversation control | 1.1 `agenda_framing`, 1.2 `transition_control`, 1.3 `momentum_preservation` |
| `discovery_diagnosis` | Discovery and diagnosis | 2.1 `situation_discovery`, 2.2 `problem_identification`, 2.3 `problem_expansion`, 2.4 `diagnostic_depth`, 2.5 `desired_state_clarification` |
| `buyer_psychology` | Buyer psychology navigation | 3.1 `problem_ownership_creation`, 3.2 `risk_perception_shaping`, 3.3 `psychological_safety_creation`, 3.4 `buyer_led_reasoning` |
| `value_communication` | Value communication | 4.1 `value_alignment`, 4.2 `differentiation_framing`, 4.3 `price_framing`, 4.4 `proof_alignment`, 4.5 `cognitive_simplicity` |
| `objection_intelligence` | Objection intelligence | 5.1 `objection_detection`, 5.2 `objection_isolation`, 5.3 `objection_clarification`, 5.4 `objection_reframing`, 5.5 `conditional_commitment_testing` |
| `commitment_progression` | Commitment progression | 6.1 `next_step_conversion`, 6.2 `alignment_based_closing`, 6.3 `decision_readiness_testing`, 6.4 `implementation_confidence_building`, 6.5 `progressive_commitment` |
| `active_listening` | Active listening and response intelligence | 7.1 `semantic_mirroring`, 7.2 `meaning_extraction`, 7.3 `clarification_loops`, 7.4 `pattern_recognition`, 7.5 `priority_detection`, 7.6 `response_adaptation` |
| `delivery_mechanics` | Delivery mechanics (written delivery in text mode) | 8.1 `pace_stability`, 8.2 `silence_use`, 8.3 `tonal_certainty`, 8.4 `emotional_regulation_tone`, 8.5 `emphasis_control`, 8.6 `tempo_alignment` |
| `sequencing_call_architecture` | Sequencing and call architecture | 9.1 `stage_integrity`, 9.2 `diagnostic_ordering`, 9.3 `evaluation_sequencing`, 9.4 `solution_timing`, 9.5 `objection_timing_awareness`, 9.6 `close_timing` |
| `stakeholder_navigation` | Stakeholder and decision process navigation | 10.1 `decision_process_mapping`, 10.2 `stakeholder_mapping`, 10.3 `priority_landscape_mapping`, 10.4 `internal_buy_in_preparation` |

**Added 2026-12-02: 11th domain, `prospecting_outreach` (Prospecting and outreach).** Its seven skills, from the insight library's prospecting cards (from Filipe's sales SOP handbook upload), are: 11.1 `prospecting_discipline`, 11.2 `account_targeting`, 11.3 `cold_call_opening`, 11.4 `gatekeeper_navigation`, 11.5 `written_outreach`, 11.6 `multi_touch_cadence`, 11.7 `early_brush_off_handling`. That makes 54 skills in total. Cadence details may be refined by the prospecting playbook work. Score weight 0 for meeting conversations, because Score Model v1 has no prospecting weight; cold-call scenarios score it through a prospecting weight profile (`weight_config` scope `call_type`). [GUESS: weighting]

Each skill has micro-skills (`micro_skill_id`, e.g. `impact_questioning`, `alignment_recap`) and `depends_on` links to upstream skills; both are stored in the graph (section 5). Upstream chain used for root-cause coaching: `question_precision` → `problem_identification` → `problem_expansion` → `value_alignment` → `next_step_conversion`. [SOURCE: role-play design; research names `question_precision` as a micro-skill of 2.4]

**Added 2026-12-02 from the role-play scenarios:** 3.5 `urgency_calibration`, 4.6 `tailored_value`, 6.6 `mutual_plan`, 8.7 `question_pacing`, 10.5 `economic_buyer_access`, 10.6 `champion_testing`, 10.7 `opponent_handling`, and a 12th domain `manager_coaching` (12.1 `coaching_diagnostic_accuracy`, 12.2 `coaching_specificity`, 12.3 `behavior_change_activation`, 12.4 `coaching_follow_up`), scored only in manager coaching scenarios. That makes 12 domains and 65 skills. The full list, with codes and weights, is [`content/ontology/skills.yaml`](../../content/ontology/skills.yaml); the file wins if the two differ.

### 4.4 Skill levels (`skill_level`)

| Level | `level_id` | Description | Coaching focus |
| --- | --- | --- | --- |
| 1 | `beginner` | Mechanical, rushes stages | Awareness and structure |
| 2 | `developing` | Right behaviors, inconsistently | Consistency |
| 3 | `proficient` | Correct most of the time | Adaptation |
| 4 | `advanced` | Adapts to complex situations | Multi-stakeholder, pressure |
| 5 | `elite` | Prevents objections upstream, shapes buyer criteria | Optimization |

Certification gates: Beginner track = level 2, Rep track = level 3. [SOURCE: skill progression model v1; curriculum map]

### 4.5 Root frictions (`friction_code`)

Every objection maps to exactly one primary friction (optional secondary). [SOURCE: objection library diagnostic layer]

| Code | Friction | Buyer worry | First move |
| --- | --- | --- | --- |
| `ECON` | Economic risk | Return may not justify cost | Diagnose the value gap before defending price |
| `CONF` | Decision confidence | Making the wrong call | Find the one unclear part |
| `PRI` | Priority | Not important enough yet | Make the cost of waiting visible |
| `SAFE` | Status quo safety | Change feels riskier than staying | Surface what they would improve today |
| `TRU` | Trust and credibility | You or the product won't deliver | Add proof without overselling |
| `CMP` | Option comparison | Can't tell options apart | Shape the decision criteria |
| `AUT` | Decision authority | Not their call alone | Map the decision process, arm the champion |
| `EFF` | Effort and implementation | Change will be hard | Simplify, lower perceived effort |

Ingestion's `objection_type` tags map to frictions: `price_resistance`→ECON, `timing_resistance`→PRI, `priority_resistance`→PRI, `authority_resistance`→AUT, `internal_alignment_resistance`→AUT, `trust_resistance`→TRU, `status_quo_resistance`→SAFE, `risk_resistance`→CONF, `competitor_comparison`→CMP. Add `effort_resistance`→EFF. [DECISION]

### 4.6 Objection state (`objection_state`)

`latent` → `surfaced` → `clarified` → `isolated` → `reframed` → `resolved`, plus `unresolved`, `recurring` (same friction seen in an earlier conversation of the same deal or learner) and `disqualifying`. [SOURCE: objection research prompt 2 state list]

### 4.7 Response moves (`response_move`)

`acknowledge`, `clarify`, `expand`, `isolate`, `reframe`, `guide`, plus `label` and `reduce_risk` from the 5-step playbook framework so either framework can be tagged. [SOURCE: objection library] Which framework is canonical is an open question (section 11).

### 4.8 Buyer states

**Tracked and scored** (`buyer_state`, 0 to 1 strength): `trust`, `problem_ownership`, `urgency`, `clarity`, `risk_perception`, `decision_confidence`, `commitment_readiness`. [SOURCE: score model buyer movement + event schema]

**Tag-only** (`buyer_psychology_tag`, for insight cards): the 7 above plus `uncertainty`, `status_quo_bias`, `cognitive_load`, `loss_aversion`, `skepticism`, `motivation`, `autonomy`, `psychological_safety`, `ego_protection`, `self_persuasion`, `social_proof`. [SOURCE: insight library + ingestion tags, merged]

**Buyer commitment stage** (`commitment_stage`, 1 to 7): 1 attention, 2 participation, 3 problem ownership, 4 solution alignment, 5 evaluation, 6 decision, 7 implementation. Polite agreement never moves it; only behavioral agreement does. [SOURCE: role-play design]

### 4.9 Conversation events and signals

- `speaker`: `rep`, `buyer`, `other`.
- `event_type`: `question`, `statement`, `buyer_response`, `objection`, `commitment`, `transition`, `summary`, `clarification`, `delivery`.
- `intent_tag`: `diagnose`, `clarify`, `expand`, `quantify`, `confirm`, `persuade`, `test_commitment`, `transition`, `reduce_risk`. [SOURCE: event schema; `quantify` added because impact quantification is scored separately]
- `signal_category`: `question_signal`, `reframe_signal`, `validation_signal`, `clarification_signal`, `commitment_signal`, `hesitation_signal`, `objection_signal`, `urgency_signal`, `trust_signal`, `alignment_signal`, `risk_signal`. [SOURCE: ingestion tags]
- `evidence_direction`: `positive`, `negative`. `evidence_source`: `language`, `sequence`, `tone`, `timing`, `semantic`.
- `relationship_type`: `follow_up_to`, `clarifies`, `contradicts`, `supports`, `deepens`, `transitions_from`, `transitions_to`.

### 4.10 Sequence rules (`sequence_rule_id`)

| ID | Rule (fails when) |
| --- | --- |
| `SEQ-01` | Solution introduced before problem impact was clarified |
| `SEQ-02` | Close attempted without an alignment summary |
| `SEQ-03` | Objection appears before any value-clarity signal |
| `SEQ-04` | Decision criteria never defined |
| `SEQ-05` | Call ends without a next step |

[SOURCE: event schema section 9; score model section 7]

### 4.11 Anti-patterns (`anti_pattern_id`)

`over_talking` (rep talk share above 70%), `premature_pitch` (pitch before problem expansion reaches depth 3), `question_stacking`, `feature_clustering`, `premature_rebuttal` ("actually…", correcting the buyer), `over_promising` ("always", "guaranteed", "no risk"), `close_before_value`, `no_next_step`, `discount_reflex`. [SOURCE: role-play design; objection library mistakes]

### 4.12 Coaching triggers

Two families, kept apart because they fire at different grains. IDs are stable; the insight cards already cite the T-codes.

**Conversation triggers** (`T1.1` to `T10.2`, from Coaching Trigger Library v1; fire on one or more scored conversations):

| ID | Trigger | ID | Trigger |
| --- | --- | --- | --- |
| T1.1 | Premature pitch | T5.3 | Objection resolved, deal doesn't advance |
| T1.2 | Abrupt topic shifts | T6.1 | Interest but no decision movement |
| T1.3 | Call ends with no next step | T6.2 | Abrupt close |
| T2.1 | Shallow discovery (fewer than 3 follow-ups) | T6.3 | Buyer hesitates late |
| T2.2 | Vague problem language accepted | T7.1 | Ignores buyer keywords |
| T2.3 | No consequence exploration | T7.2 | Misreads buyer meaning |
| T2.4 | No desired state clarified | T7.3 | Priority signal not explored |
| T3.1 | Interest but no urgency | T8.1 | Speeds up during objections (voice) |
| T3.2 | Buyer turns defensive | T8.2 | Interrupts the buyer |
| T3.3 | Buyer passive during value talk | T8.3 | Hesitant price delivery (voice) |
| T4.1 | Generic value presentation | T9.1 | Solution too early |
| T4.2 | Price resistance appears early | T9.2 | Objections before value |
| T4.3 | Buyer confused by explanation | T9.3 | Close before alignment |
| T5.1 | Answers objection without clarifying | T10.1 | No stakeholder questions |
| T5.2 | Same objection across sessions | T10.2 | "Need to think about it" |

**Rep pattern triggers** (`CR-001` to `CR-010`, from CRO OS batch 7; fire on trends across many conversations and deals): CR-001 shallow discovery pattern, CR-002 weak question precision, CR-003 conversation drift, CR-004 objection escalation pattern, CR-005 weak value translation, CR-006 commitment avoidance, CR-007 follow-up inconsistency, CR-008 process deviation frequency, CR-009 low buyer engagement, CR-010 performance variability trend. [DECISION: renumbered from TRIGGER 001 to 010 so they never collide with T-codes]

### 4.13 Content and context enums

- `source_type` (where a conversation came from): `roleplay`, `certification`, `real_call`.
- `insight_source_type`: `podcast`, `book`, `sales_call`, `role_play`, `training_material`, `win_loss_analysis`, `behavioral_research`, `internal_top_rep_pattern`, `expert_contribution`.
- `evidence_strength` (insights): `consensus` (3+ experts), `single_expert`, `field_tested` (confirmed by Filipe or his contacts).
- `content_marker`: `research`, `guess`, `flag`, `filipe`, `expert`. Shown to editors, hidden from learners.
- `industry`: `saas`, `fintech`, `services`, `home_services`, `other`. `sales_motion`: `transactional`, `consultative`, `enterprise`, `renewal`, `upsell`. `call_type`: `cold_call`, `discovery`, `demo`, `negotiation`, `coaching`, `deal_review`.
- `difficulty`: `guided`, `standard`, `tough`. `track`: `beginner`, `rep`, `manager`, `org`.

### 4.14 Qualification method (`meddpicc_element`)

MEDDPICC is Seiyaku's default qualification method (decided by Filipe, 2026-12-02). Its eight elements are an enum used by lessons, the `qualification` stage score, Cert 2, and deal qualification fields:

| Element | `meddpicc_element` | Evidence the rep has it |
| --- | --- | --- |
| Metrics | `metrics` | Buyer stated the quantified impact (cost, time, revenue) |
| Economic buyer | `economic_buyer` | Person with budget authority named and engaged |
| Decision criteria | `decision_criteria` | Buyer listed how options will be judged |
| Decision process | `decision_process` | Steps, people and dates to a decision are known |
| Paper process | `paper_process` | Legal, procurement and signature steps are known |
| Identify pain | `identified_pain` | Specific pain confirmed in the buyer's words |
| Champion | `champion` | Someone inside sells for you and has influence |
| Competition | `competition` | Alternatives, including doing nothing, are known |

The `qualification` stage score uses the share of elements with evidence in the conversation; elements carry across conversations of the same deal. [GUESS: scoring rule]

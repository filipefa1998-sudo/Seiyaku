# 11. Open questions

The first four block MVP engineering; the rest can be answered while building. Tick one when it is answered, and write the answer under it.

**For Filipe**

- [ ] **MVP order.** Training plus role-play first (section 10), or real-call scoring first? Answered 2026-12-02: training and role-play first.
- [ ] **Text or voice first.** Text is faster to ship; voice brings the delivery layer and triggers T8.1 and T8.3. Answered 2026-12-02: text first.
- [ ] **Canonical objection framework.** Six moves (acknowledge, clarify, expand, isolate, reframe, guide) or the 5-step playbook (isolate, label, re-anchor, reduce risk, controlled close)? Scoring of `moves_missing` depends on it. Both are tagged in v1.
- [ ] **Calibration set.** Can your sales contacts provide 50 to 100 labeled calls or written-up summaries, or will you hand-score role-plays instead?
- [ ] **Stage list.** OK with the 8 conversation stages in 4.1 (insight library's `solution_framing` becomes `value_positioning`, `follow_up` becomes `next_step`)?
- [ ] **Two weighting schemes.** Earlier batches shift 6 dimension weights by deal stage (early, mid, late); score model v1 uses fixed weights. Spec uses v1 only. Add the shift later?
- [ ] **Stakeholder navigation weight.** It is weighted 0 in v1 because the score model left it out. Give it weight now (the research says it matters most in SaaS and fintech)?
- [ ] **Deal stages.** Use the 8 default deal stages in 4.2, or your own stage definitions with exit criteria?
- [ ] **Expert credit.** Show expert names on insight cards and catalog entries, or keep them unnamed? Answered 2026-12-02: credit experts by name. Learners see `expert_names` on cards and `credited_expert` on catalog entries.
- [ ] **Learner audience.** B2B only for v1, or also B2C and one-call sales?
- [ ] **Language and product.** English only, and the fictional product FlowDesk for all scenarios, or let companies load their own product?

**For the dev team**

- [ ] Confirm the conventions in section 5 (Postgres with row-level security, append-only analysis tables, `graph_edge` table instead of a graph database, vector column for retrieval).
- [ ] REST plus webhooks, or GraphQL for the app with REST for integrations?
- [ ] LLM provider and model per pass, latency budget for the AI buyer (target 1.5 s to first word in voice), and cost per scored conversation.
- [ ] Transcription and diarization provider for phase 2.
- [ ] Data retention and consent rules for real-call recordings (phase 2) before any client data is stored.

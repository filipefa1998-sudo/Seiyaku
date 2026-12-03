# 1. Product overview (PRD)

Seiyaku measures decision movement, not activity: it scores what reps do in conversations that moves a buyer toward a decision, coaches the root-cause skill, and shows leaders where revenue is leaking. [SOURCE: score model v1, CRO OS]

**Who it serves**

| Audience | What they get | Primary module |
| --- | --- | --- |
| Beginners learning to sell | Lessons, objection catalog, AI role-play with a score and a better line to say | Seiyaku |
| Sales reps on a team | Practice plus scored real calls, 2 focus skills per week, certifications | Seiyaku, Coaching & Scoring |
| Sales managers | Team skill heatmap, assignments, transcript review, coaching queue | Coaching & Scoring |
| CROs and sales leaders | Pipeline health, forecast confidence, constraint diagnosis | CRO OS |
| Sales coaches and trainers | The same tools, used to train the teams they work with [GUESS] | All |

**Problems it solves** [SOURCE: CRO OS, coaching research]

1. Training is generic and is not tied to what reps actually do on calls.
2. Coaching treats the visible symptom ("handle price better") instead of the upstream cause (value never quantified).
3. Pipeline and forecasts reflect rep optimism, not buyer evidence.
4. Revenue depends on a few top reps; performance varies too much to predict.

**Product principles** (these constrain design decisions)

- **One ontology everywhere.** Role-play, real calls, lessons, insights and dashboards share the same stages, skills, frictions and triggers. [SOURCE: skill ontology rule 6]
- **Observable or it does not exist.** Every skill and score must trace back to evidence in the transcript, and every score shown to a user comes with a reason. [SOURCE: skill ontology rule 1]
- **Coach upstream.** When a downstream skill fails, check its dependencies first. [SOURCE: insight library master rule 6]
- **Score behavior, report outcome separately.** How far the buyer committed is shown next to the score, never folded into it. [SOURCE: role-play design]
- **Keep the human catalog.** Reps learn from concrete phrases and model replies they can read, memorize and adapt; the diagnostic layer sits beside it, never instead of it. [SOURCE: Filipe's instruction on the objection library]
- **Focus beats volume.** At most 2 active focus skills per learner per week. [SOURCE: coaching research]

**Goals for v1** [GUESS: targets to confirm]

- A learner finishes a role-play and sees a score, one win and two root-cause priorities within 60 seconds of ending.
- Score agreement with Filipe's own hand-scoring within 10 points on 80% of a 50-call calibration set.
- Managers can see every rep's skill levels and assign a drill in under 2 minutes.

**Out of scope for v1:** live in-call guidance, CRM write-back, compensation, territory planning, non-English languages. [GUESS]

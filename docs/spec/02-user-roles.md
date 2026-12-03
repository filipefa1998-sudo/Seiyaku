# 2. User roles

Five roles, scoped to an organization; a user can hold more than one. Permissions are role-based and checked server-side on every endpoint. [GUESS: role set and permissions]

| Role (`role` enum) | Who | Can see | Can do |
| --- | --- | --- | --- |
| `learner` | A beginner or a rep | Own sessions, scores, levels, assignments, the catalog and lessons | Take lessons, run role-plays, upload own calls, attempt certifications |
| `manager` | Leads a team | Everything of reps in their teams, team dashboards | Assign scenarios and drills, comment on transcript lines, run coaching sessions, override a trigger |
| `org_leader` | CRO, VP Sales, founder | All teams in the org, CRO OS dashboards | Set org weights and thresholds [CONFIGURABLE], set certification gates |
| `content_editor` | Filipe and approved experts | All content, across orgs | Create and approve insights, catalog entries, scenarios, lessons, drills; publish versions |
| `platform_admin` | Seiyaku staff | Everything, audit logs | Manage orgs, users, model versions and global weights |

- **Two modes** (Filipe, 2026-12-02): **solo** (one learner, no team) and **clan** (a team in an org). Every account starts solo; clan mode unlocks only when the learner enters a valid clan code, which adds them to that org's team as a `learner`. A solo learner gets a personal org of one, so every record still has an `org_id`; they hold only `learner`, and steps that need a manager or leader in clan mode (battle approval, the shogun appointment) are done by the system instead. A solo learner who wants to found a clan gets an org and its clan code from Seiyaku, becomes its first `manager`, and keeps all history. See [section 12](12-design-system.md) for what each mode shows. [GUESS: org-of-one model]
- **Steward** (clan mode only): a `learner` whom a manager appoints to coach peers on one skill. It is an assignment on the learner, not a new role: stewards can see the named peers' duels for that skill and comment on them. [GUESS]
- Outside coaches are `manager` or `org_leader` inside each org they serve, not a separate role. [GUESS]
- Expert contributions (the [EXPERT] slots in the objection library) go through `content_editor` approval before learners see them. [SOURCE: objection library]

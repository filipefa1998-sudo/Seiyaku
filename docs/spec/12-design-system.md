# 12. Design system: Dojo

Status: draft for Filipe's approval. Direction chosen by Filipe on 2026-12-02 ("Dojo"). Values marked [GUESS] are defaults Claude chose where Filipe has not decided yet. Reference mockups: [`docs/design/dojo-mockup.html`](../design/dojo-mockup.html) is the full dojo experience (open it in a browser); [`docs/design/look-and-feel-mockup.html`](../design/look-and-feel-mockup.html) shows the three directions Filipe chose between.

Filipe, 2026-12-02: "I want the dojo, Japanese samurai feel to it. So its functionalities, animations, movement and use to be of that theme." Then: no belts, since belts belong to karate, not samurai; progress follows how a samurai became shogun. Section 12.10 turns that into features.

## 12.1 The idea

Seiyaku feels like a quiet, well-run training hall: paper, ink and one red seal. The screens are calm so the learner's attention goes to the conversation and the coaching, not the chrome. The Japanese identity shows through the 成約 seal, serif headings and restraint, not through decoration. [SOURCE: Filipe chose Dojo, 2026-12-02]

Principles:

1. **One red thing per screen.** Vermilion marks the single most important action or signal (Practice now, the learner's own chat line, the active coach note). Everything else is ink on paper.
2. **Calm, then precise.** Generous whitespace, fine 1px rules, square-ish corners. Numbers and scores are large and exact.
3. **Every score shows its reason.** Any number links to the evidence behind it (section 9 principle).
4. **Experts stand side by side, never blended.** Each expert gets their own card with name, method and phrasing.
5. **The samurai's road is how the app works, not decoration.** Practice is a ritual (bow, duel, reflect), progress is the road from foot soldier to shogun, drills are kata, managers run the shogunate. [SOURCE: Filipe, 2026-12-02]
6. **Japanese names, English meaning.** Each room has a kanji and a Japanese name, always paired with plain English (for example 試合 Duels, "Role-play"). Instructions and coaching stay in plain English. [GUESS]

## 12.2 Platform and themes

| Decision | Default | Marker |
| --- | --- | --- |
| Platform | Responsive web app. Desktop first (1280 px), fully usable on phones down to 360 px. Native apps are out of the MVP (section 10.2). | [GUESS] |
| Themes | Light ("Paper") is the default; dark ("Sumi") follows the system setting, with a manual switch in settings. | [GUESS] |
| Phone priority | Lessons, objection catalog and text role-play must work one-handed on a phone. Manager heatmap and content editor are desktop-first. | [GUESS] |

## 12.3 Colour tokens

| Token | Paper (light) | Sumi (dark) | Use |
| --- | --- | --- | --- |
| `bg` | `#fbf9f4` | `#141312` | App background |
| `side` | `#f3efe6` | `#1b1a18` | Sidebar and nav background |
| `card` | `#fffefb` | `#1e1d1b` | Cards, inputs |
| `line` | `#e2dccf` | `#34312c` | 1 px borders and rules |
| `ink` | `#1a1816` | `#efe9df` | Body text, headings |
| `muted` | `#6e675d` | `#a59d90` | Secondary text, labels |
| `soft` | `#f1ebdf` | `#2a2723` | Buyer chat bubbles, tracks, coach note ground |
| `nav-on` | `#e8e0cf` | `#2c2a26` | Selected nav item |
| `accent` (shu, vermilion) | `#d23a24` | `#d23a24` (text on dark: `#ef6a50`) | Primary buttons, learner's chat line, seal, focus rings |
| `on-accent` | `#ffffff` | `#ffffff` | Text on accent |
| `gold` | `#a97a1c` | `#d9ab4a` | Team banner progress, gold stamps only |
| `good` (matsu, pine) | `#2f6b4f` | `#5fae86` | Passed, done, must-hit moment hit, rising trust |

Heatmap and skill levels: level `n` (0 to 5) fills with `accent` mixed into `soft` at `n × 19%`. Text on levels 3 and up is white. Score bands (section 7) reuse `muted` (below 40), `ink` (40 to 74) and `good` (75 and up); red is never used for a low score, so it stays the action colour. [GUESS]

## 12.4 Type

| Role | Font | Size / weight |
| --- | --- | --- |
| Page title (`h1`) | Shippori Mincho | 26 to 36 px, 800, line-height 1.1, tracking -0.02em, 1 px rule below |
| Section title (`h2`) | Shippori Mincho | 19 px, 800 |
| Buyer quotes, "ask first" lines, expert phrasing | Shippori Mincho | 17 px, 600 |
| Big numbers (scores, levels) | Shippori Mincho | 40 px, 800, tabular figures |
| Kanji calls and room marks (礼, 始め, 一本, nav kanji) | Yuji Syuku (brush style) | 20 px in nav, 72 to 140 px for ritual calls |
| Body and UI | Zen Kaku Gothic New | 16 px (15 px in chat), 400 / 500 / 700 |
| Small labels | Zen Kaku Gothic New | 13 px; nothing smaller except 12 px pills |

Both fonts are on Google Fonts and cover Latin and Japanese. Labels are sentence case; no all-caps eyebrows.

## 12.5 Shape, space and motion

- Radius: 4 px cards and inputs, 3 px buttons, 6 px chat bubbles, 4 px seal. Pills are fully round.
- Borders, not shadows: 1 px `line` on cards; no drop shadows.
- Spacing scale: 4, 8, 12, 16, 24, 32 px. Card padding 16 px; page padding 16 to 28 px.
- Motion: see 12.11. All motion is off under `prefers-reduced-motion`; the app must be fully usable without it.
- Paper texture: a faint, static washi grain on the app background (under 6% opacity, never under text blocks' contrast).

## 12.6 Logo

The mark is a square vermilion hanko-style seal with 成約 (seiyaku) in white Shippori Mincho, next to the wordmark "Seiyaku" in Shippori Mincho 800. On small screens the seal stands alone. The seal is also the app icon and favicon. A drawn seal (slightly irregular edge, ink texture) by a designer is a later upgrade. [GUESS]

## 12.7 Components

| Component | Spec |
| --- | --- |
| Primary button | `accent` fill, white 15 px bold text, 10 × 16 px padding, 3 px radius. One per screen. |
| Secondary button | Transparent, `ink` text, 1 px `line` border. |
| Card | `card` fill, 1 px `line`, 4 px radius, 16 px padding. |
| Pill | 12 px text on `soft`; status pills use `good` at 20% for done. |
| Progress bar | 8 px tall, `soft` track, `accent` fill (or `good` when the state is positive, e.g. trust ≥ 0.5). |
| Buyer bubble | `soft` fill, left aligned, speaker line above ("Marta · Office manager"). |
| Learner bubble | `accent` fill, white text, right aligned. |
| System line | Centred, `muted`, 13 px, no bubble ("Call ended. Score 71/100."). |
| Reply option | Full-width outlined card, `accent` border on hover. Used for guided mode and quick checks. |
| Coach note | 3 px `accent` left rule on `soft`, title "Coach", one or two sentences. |
| Must-hit tick | 20 px circle, `line` outline; filled `good` with a check when hit. |
| Expert card | Initials avatar in the expert's colour, name, one-line method in `muted`, sample phrasing in Mincho quotes, "Illustrative" label, "Save to my plays". |
| Friction tabs | 8 tabs, one per root friction, in catalog order; selected tab is `ink` fill with `bg` text. |
| Heatmap cell | 34 px square, 5 px radius, 3 px gaps, level number inside. |

Expert avatar colours are muted, distinct hues assigned per expert in `content/experts/` (not the accent). [GUESS]

## 12.8 Screens (rooms of the dojo)

| Room | Kanji | Replaces | Layout |
| --- | --- | --- | --- |
| Dojo | 道 | Learner home (9.1) | "Today's practice" with the assigned duel and Step onto the mat; rank card with koku progress and the next promotion; practice log (stamp calendar); today's phrase; clan campaign banner. |
| Road | 将 | Skills profile, certification (9.1) | The road to shogun: six ranks with their stage and requirements, current rank marked, Preview promotion on the next one; beside it the learner's domain (retainers, allies, provinces, koku) and the eight rival clans. |
| Lesson | 型 | Lessons (9.1) | Lesson content on a hanging scroll (gold rods, unrolls on open); kata drill beside it; "Fight it in a duel". |
| Duels | 試 | Role-play session (9.1) | Brief (opponent card, stance, strikes to land, Bow and begin) → duel (chat, stance meter, strikes, sensei note) → reflection (enso score, koku earned, best moment, work on next, replay from a moment). |
| Scrolls | 巻 | Objection catalog, expert perspectives (9.1) | Friction tabs; entry unrolls; masters side by side with "Form an alliance". |
| Council | 評 | Manager team home (9.2) | Retainers by skill with a rank column; coaching queue with Assign kata; battles to approve and stewards to appoint; clan campaign banner. |

App shell: 210 px sidebar with each room's kanji and English name, the seal on top, the learner's rank and koku at the bottom. Below 860 px the sidebar becomes a scrolling top row.

## 12.9 Accessibility

- Every kanji has its English meaning next to it or as its accessible name.

- Text contrast at least 4.5:1 in both themes; vermilion is never used for body text on dark backgrounds (use `#ef6a50`).
- Never use colour alone: ticks carry a check mark, heatmap cells show their number, bars show their value.
- 44 px minimum touch targets on phones; visible focus ring (2 px `accent`).
- Chat transcript is a live region so screen readers announce buyer replies.

## 12.10 The dojo experience

Research on what learners like most in practice apps, and what goes wrong, shaped these choices:

- Streaks and visible daily progress are the strongest habit drivers in learning apps, but streak anxiety and "playing for the streak instead of learning" are the main complaints. So the practice log stamps days, allows a weekly rest day, and counts weeks of steady practice rather than a fragile day count. [SOURCE: [RevenueCat gamification guide](https://www.revenuecat.com/blog/growth/gamification-in-apps-complete-guide); [gamification misuse case study](https://ar5iv.labs.arxiv.org/html/2203.16175); [why streaks work and when they don't](https://dev.to/pocket_linguist/why-duolingos-gamification-works-and-when-it-doesnt-1d4)]
- In sales training, individual leaderboards motivate the top reps and discourage the rest; team goals and badges tied to real skills work better. So Seiyaku has a clan campaign banner, not a public ranking, and rank comes only from scored skills and won battles. [SOURCE: [HubSpot on sales gamification psychology](https://blog.hubspot.com/sales/the-psychology-of-sales-gamification); [Mindtickle](https://www.mindtickle.com/blog/how-gamification-and-interactive-sales-training-develop-high-performing-sales-teams/); [Hyperbound](https://hyperbound.ai/blog/sales-training-gamification)]
- Visible rank works when progress inside a long rank is shown and promotion is a rite earned by testing, not by time. [SOURCE: [Black Belt Blueprint](https://blackbeltleadership.kit.com/posts/the-black-belt-blueprint-how-the-founder-of-judo-and-videogames-can-make-you-more-successful)] The rank path itself follows how a samurai became shogun: build a base of retainers, allies and land; win decisive wars against rival clans; gain leverage at the capital; receive the imperial appointment; then establish a shogunate. [SOURCE: Filipe, 2026-12-02; [Shogun on Wikipedia](https://en.wikipedia.org/wiki/Shogun)]

### Vocabulary

| In the app | Japanese | Means | Maps to (spec) |
| --- | --- | --- | --- |
| Dojo | 道場 | Home, where practice happens | Learner home |
| Keiko | 稽古 | A day's practice | Any scored session |
| Duel (shiai) | 試合 | A role-play | `roleplay` conversation |
| Opponent | 受 | The AI buyer | Persona |
| Stance | | Buyer trust | Buyer state `trust` |
| Strike | | A must-hit moment | `must_hit_moments` |
| Ippon | 一本 | A strike landed cleanly | Moment hit event |
| Reflection (hansei) | 反省 | The debrief | Debrief (9.1 step 3) |
| Kata | 型 | A short ordered drill | Drill |
| Scrolls | 巻物 | Objection catalog | `content/objections` |
| Masters and schools (ryū) | 流派 | Experts and their approaches | `expert`, `expert_approach` |
| Sensei | 先生 | The AI coach's voice in duels | Coaching output |
| Clan | 一族 | A sales team | `team` |
| Rival clan | 敵 | One of the 8 root frictions | `friction_code` |
| Battle | 合戦 | A grading exam or the committee duel | Certification; multi-persona scenario |
| Domain | 領地 | The learner's progress | Skill levels, modules, scores |
| Retainers | 家臣 | Skills at level 3 or more | `skill` levels |
| Allies | 同盟 | Masters whose school the learner joined | Saved expert approaches |
| Provinces | 国 | Modules held | Curriculum modules |
| Koku | 石 | Points: each duel adds its score | Sum of conversation scores |
| Council (hyōjō) | 評定 | Manager view | Manager team home (9.2) |
| Steward (bugyō) | 奉行 | A rep a manager appoints to coach peers on one skill | New: steward assignment [GUESS] |
| Shogunate (bakufu) | 幕府 | The manager and leader layer | Manager and org roles |

### Ranks: the road to shogun [GUESS]

Six ranks across the five stages of a samurai's rise. Rank is never given for time; it needs skill levels (0 to 5 scale, section 7), held modules, koku and, at the gates, a won battle (grading).

| Stage | Rank | Japanese | Requirement |
| --- | --- | --- | --- |
| Enlist | Ashigaru, foot soldier | 足軽 | Finish the Beginner track basics |
| Build your base | Samurai, sworn retainer | 侍 | Five duels scored 40 or more; form a first alliance with a master |
| Build your base | Hatamoto, bannerman | 旗本 | 4 retainers (skills at level 3), 3 provinces held, 3,000 koku |
| Win decisive battles | Samurai-taishō, general | 侍大将 | Defeat 4 of the 8 rival clans; win Battle 1 (Discovery grading, Cert 1) |
| Win the court's favour | Daimyō, domain lord | 大名 | Defeat all 8 clans; win Battle 3 (Objection grading, Cert 3); 75 or more across the last 10 duels |
| Imperial appointment | Shōgun, supreme commander | 将軍 (征夷大将軍) | Win the council battle against a full buying committee (multi-persona duel); appointed by the org's sales leader |
| Establish a shogunate | (managers and leaders) | 幕府 | Run the clan: appoint stewards, approve battles, set campaigns |

- **Koku** is the progress bar inside a rank: each duel adds its score, and a clean kata adds a small fixed amount. [GUESS]
- **Rival clans:** each of the 8 root frictions is a clan with its own mon (crest). A clan is defeated when the learner handles that friction cleanly in three duels. [GUESS]
- **Provinces:** each curriculum module is a province, held by passing its lesson and its duel.
- **The appointment:** as the emperor granted the title, the final rank is granted by a person, the org's sales leader, after the learner has won everything else.
- Ranks can be switched off per org (`CONFIGURABLE`) for teams that want plain skill levels only. Later certifications (phase 2) extend the road.

### Rituals

- **Bow and begin.** Starting a duel shows 礼 (Bow) then 始め (Begin) full screen for about a second each, with an optional taiko hit. Skippable after the first time.
- **Strikes.** When a must-hit moment is detected, its box gets a vermilion brush slash and 一本 flashes beside it.
- **Stop.** The duel ends with 止め (Stop), then a katana-cut transition into reflection.
- **Enso score.** The score sits inside a brush-drawn circle that draws itself; the circle closes further the higher the score.
- **Practice log.** Each practice day gets a red hanko stamp (稽) that lands with a small bounce; a weekly rest day shows 休 and keeps the run going. When the clan's campaign banner (nobori) fills, that week's stamps turn gold.
- **Promotion.** An appointment scroll unrolls with the new rank written vertically in brush, and a 昇進 (promotion) seal stamps it; for shogun the scroll reads 征夷大将軍 and the seal 任命 (appointment). The manager is told.
- **Today's phrase.** One objection phrase from the scrolls each day, answered in 60 seconds.
- **Form an alliance.** On any master's card the learner can ally with that school; duel hints then include that expert's approach, and the master counts as an ally in the domain. Experts stay side by side and credited, never blended.
- **Replay from a moment.** Reflection lists each of the learner's moves as landed or missed; any one restarts the duel from there with the opponent in the same stance.

### Solo and clan modes

Seiyaku works for one person alone and for a team. [SOURCE: Filipe, 2026-12-02] The road, duels, kata, scrolls and ranks are the same in both; what changes is who gives orders, who approves and who grants the final title. Every account starts in **solo**. **Clan mode is locked behind a clan code**: the learner enters it (at sign-up or later, from the mode switch or "Found your own clan") and joins that clan, keeping their rank, koku and history. Without a code Seiyaku stays solo. [SOURCE: Filipe, 2026-12-02]

- **Clan code** [GUESS on format and issuing]: one code per clan, 12 characters in three groups (for example `ABCD-EFGH-JKLM`), case-insensitive. Seiyaku issues a code when an org is set up; the org's managers can see it, share it with their reps, and regenerate it, which stops the old one working. A code can carry a seat limit and an expiry.
- **Wrong code:** "That code doesn't match a clan. Check it with your manager." After 5 wrong tries in 15 minutes, entry pauses for 15 minutes.
- **Leaving a clan:** the learner returns to solo and keeps everything they earned; the clan keeps its view of their past duels.
- **Mockup:** the demo code is `CLAN-DEMO-2026`.

| | Solo: the rōnin | Clan: the team |
| --- | --- | --- |
| Who | One person with no team or manager (a rōnin is a samurai with no lord) | A sales team in an org |
| How you get it | Default for every account | Enter a clan code |
| Account | Personal org of one (section 2) | Org with teams and roles |
| Today's practice | "Your plan": Seiyaku picks the duel for the weakest skill | "Orders" from the manager, with due dates |
| Weekly goal | Personal pilgrimage banner (修行, musha shugyō), set by the learner | Clan campaign banner (中堅), set by the manager, filled by everyone |
| Battles (gradings) | Open as soon as requirements are met | Manager approves before the battle opens |
| Shōgun appointment | Granted by the Seiyaku court: pass the appointment trial, the committee duel scored 85+ with every strike landed [GUESS] | Granted by the org's sales leader after the committee duel [GUESS] |
| Stewards | Not available | Manager appoints reps as stewards of a skill |
| Council (評定) | Hidden | Manager and leader view |
| Shogunate step | "Found your own clan": invite a team and become its first daimyō | "Establish a shogunate": run the clan |

## 12.11 Motion and sound

| Moment | Motion | Duration |
| --- | --- | --- |
| Changing room | Diagonal ink "katana cut" wipe across the content area | 550 ms |
| Page title | Brush reveal, left to right | 700 ms |
| Lesson or scroll opens | Unrolls from the top between gold rods | 800 ms |
| Chat message | Rises 8 px and fades in | 300 ms |
| Strike landed | Brush slash draws in the strike box; 一本 rises and fades | 350 ms + 900 ms |
| Ritual call (礼, 始め, 止め) | Large brush kanji fades in from blur, holds, fades | about 1 s |
| Promotion | Appointment scroll unrolls; seal stamps | 900 ms + 500 ms |
| Stamp | Drops from 2× scale with a slight rotation and bounce | 450 ms |
| Enso score | Brush circle draws | 1.4 s |

Sound is off by default and turned on by the learner. All sounds are a samurai sword: short, clean and quiet, with no music. [SOURCE: Filipe, 2026-12-02: "should sound like a samurai sword slicing or being sheathed"; default off is a GUESS]

| Moment | Sound |
| --- | --- |
| Changing room | Short air swish of a blade |
| 始め (Begin), promotion | Blade drawn from the saya, ending in a steel ring |
| Strike landed (一本) | Fast slice through the air with a bright steel ring |
| 止め (Stop), turning sound on | Blade sheathed: a slide into the saya ending in the tsuba's click |
| Missed move | Low, dull swish |
| Hanko stamp | Soft wooden knock |

The mockup synthesizes these in the browser as placeholders; production should use recorded sword foley (licensed), kept under 1 second and normalized quietly.

## 12.12 Open design questions for Filipe

1. The six ranks and their requirements (12.10) are a first draft. Default: in clan mode the sales leader grants shogun; in solo mode the Seiyaku court does, after the trial.
2. Should clans see each other's campaign banners (clan against clan), or only their own? Default: only their own.
3. Should sword sounds be on by default? Default: off.
4. Stewards (a manager appoints a strong rep to coach peers on one skill) are new. Default: in the MVP, clan mode only.

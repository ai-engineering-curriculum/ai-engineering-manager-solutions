# Exercise 03 — 90-Day Entry Plan for One Team — Solution

> Reference solution for `mod-101-role-ladder-and-operating-contract/exercise-03-90-day-entry-plan-for-one-team`. The scenario below ("Team Atlas") is **local exercise context** — a plausible level-45 AI engineering team. When you adapt this to a real team, swap in real names, real surfaces, real risks, and real dates. Do not copy the hypothetical numbers or incidents.

## 1. Solution overview

The exercise asks for a **90-day entry plan** — a written artifact the new AI engineering manager produces (usually in week one) covering what they will do, learn, and change, broken into three roughly 30-day phases:

- **Days 1–30 — Learn.** Observe before changing. Finish the operating contract from exercise-01. Earn the right to decide.
- **Days 31–60 — Diagnose.** Convert observations into a prioritized list of what is working, what is broken, and what is adjacent-risk that no one is naming.
- **Days 61–90 — Commit.** Make the first irreversible decisions (people, process, portfolio) with the commitments the team and partners can hold the EM to for the next quarter.

A strong plan has three properties:

1. **It is explicit about what it will not do in each phase.** Week-one heroics are the dominant failure mode; the plan is largely a pre-commitment device.
2. **It ties outcomes to AI-specific operating surfaces**, not only generic management rituals. Eval coverage, red-team scope, incident taxonomy, model/data documentation, and release gates are the AI-specific anchors.
3. **It names the deferral contract from exercise-01 as a day-30 deliverable.** Without the role contract, the day-60 and day-90 commitments are proposed inside a vacuum of authority.

## 2. Worked answer or implementation

### 2.1 Scenario (Team Atlas — hypothetical, local exercise context)

- **Team Atlas** is a 6-person AI engineering team inside a mid-size product org (6 ICs reporting to the EM; one senior tech lead among them). The team ships a user-facing feature backed by a foundation-model API with retrieval over an internal corpus.
- The prior EM left three months ago; a tech lead has been acting as caretaker.
- There is a Security function, a Legal/Privacy function, a central SRE/platform team, and a Product partner.
- Eval coverage exists but is ad hoc — one notebook per launch, re-run manually. Incident history is thin; one near-miss involving a prompt-injection-adjacent user report is known.

All specifics above are **illustrative**. Treat them as "the team the plan was written for," not as claims about the real world.

### 2.2 The 90-day plan

#### Phase 1 — Days 1–30: Learn

**Explicit objective.** Build a defensible model of the team (what it ships, how it ships, who signs what) *before* changing anything structural.

**Explicit non-objective.** No re-orgs. No new processes. No ownership changes. No public commitments about roadmap. No interviews in anger about the previous EM. Shipping continues on the tech lead's current cadence.

**Week-by-week commitments.**

| Week | Primary activity | Artifact produced |
|---|---|---|
| 1 | 1:1s with every IC (45 min each), with the acting tech lead twice. 1:1 with the EM's own manager. Orientation with Product, Security, Legal/Privacy, and SRE partners (30 min each). | Internal "listening notes" doc — not shared publicly; captures what each person believes is going well, broken, and risky |
| 2 | Shadow one on-call rotation and one production release. Read every runbook. Read the last two quarters of eval notebooks and incident tickets. | Draft of the role ladder diagram (from exercise-01) with reporting lines and named partners |
| 3 | Read every model/data documentation artifact the team has (model cards, data cards, DPAs, red-team notes). Map coverage to NIST AI RMF (GOVERN, MAP, MEASURE, MANAGE) and OWASP ML Top 10 as a gap analysis. | Draft gap analysis (private) and a draft deferral contract (from exercise-01) |
| 4 | Review drafts with the tech lead, manager, and named partners from the deferral contract. Walk the escalation paths verbally. | **Day-30 deliverable: signed deferral contract (exercise-01) + role ladder** — this is the gate out of Phase 1 |

**What the EM is reading for.** Not opinions — observable facts: Which eval metrics exist? Which don't? Which deferral columns from exercise-01 have no real human in them yet? Which NIST AI RMF function is weakest (typically MEASURE-2 and MEASURE-3, per the gap analysis most new managers find)? Where is the biggest adversarial surface untested against OWASP ML Top 10 / MITRE ATLAS tactics?

**What the EM is *not* doing.** Opining in public. Changing the standup format. Introducing new tools. Doing other people's incident retros for them.

#### Phase 2 — Days 31–60: Diagnose

**Explicit objective.** Convert the private gap analysis into a prioritized diagnosis the team and partners agree with (even when they don't like the answer).

**Explicit non-objective.** No irreversible staffing moves. No vendor swaps. No eval-bar changes that block releases this phase.

**Week-by-week commitments.**

| Week | Primary activity | Artifact produced |
|---|---|---|
| 5 | Share the gap analysis with the team. Invite rebuttal in writing. Hold a team workshop to rank the gaps by risk × reach × remedy cost. | Ranked gap list (shared with team) |
| 6 | Walk the ranked gap list through each partner function (Security, Legal/Privacy, SRE, Product). Capture their rankings alongside the team's. | Partner-reviewed gap list |
| 7 | Choose **one** investment per operating surface for Phase 3: evaluation, release gates, incident taxonomy, and documentation. Draft a one-page proposal for each — scope, owner, exit criteria, and the NIST AI RMF function each closes. | Four one-page proposals |
| 8 | Share proposals with manager and partner functions. Harvest objections. Decide: ship, cut, or sequence. | **Day-60 deliverable: approved Phase-3 commitments** (≤4 investments, each one-page) |

**How to pick the four investments.**

- Prefer investments that close a **NIST AI RMF MEASURE** or **MANAGE** gap over investments that feel urgent but close no identified gap.
- Prefer investments where the team already has 60–80% of the artifact and needs discipline to finish over greenfield builds.
- Prefer investments that reduce blast radius on a named OWASP ML Top 10 category over investments that only improve average-case quality.
- Say no (visibly) to at least one plausible investment. The team will test whether "prioritize ruthlessly" is a slogan or a practice in Phase 2.

**What the EM is *not* doing.** Writing code themselves. Running the retros. Making the eval investments personally — the EM is funding and unblocking them, not owning them.

#### Phase 3 — Days 61–90: Commit

**Explicit objective.** Make the first irreversible decisions — people, process, portfolio — with partner-signed commitments the EM can be held to in the next quarterly review.

**Explicit non-objective.** Still no re-orgs beyond what the deferral contract implies. No new team-level OKRs invented alone — co-authored with Product and manager.

**Week-by-week commitments.**

| Week | Primary activity | Artifact produced |
|---|---|---|
| 9 | Stand up the four Phase-3 investments with named owners inside the team. Each gets a weekly check-in with the EM and a visible exit criterion. | Investment tracker |
| 10 | First real staffing decision: confirm the tech lead's status, identify any growth plans that were on hold during caretaker mode, start or close the open headcount (from the exercise-01 diagram). | Growth-plan one-pagers per IC (private between EM and IC) |
| 11 | First release-gate change: whatever the ranked-gap list surfaced (typically "eval diff is a blocking review item" or "model/data card is required at PR time"). Partner review from SRE and Security. | Updated release-gate definition; updated PR template |
| 12 | Quarterly review preparation. Draft the EM's **90-day memo**: what was learned, what was changed, what is next, what remains unresolved. Walk it with manager and partners before sharing broadly. | **Day-90 deliverable: 90-day memo + the next-quarter commitments** |

**90-day memo — required sections.**

1. **State of the team on day 1** (as the EM found it, without blame).
2. **What was changed in 90 days** (concretely — what template, runbook, gate, or role is different today than on day 1; see rows in exercise-02).
3. **What was *not* changed and why** (the explicit non-objectives are explained, not hidden).
4. **Open risks** (named against NIST AI RMF functions and OWASP ML Top 10 categories where applicable).
5. **Next-quarter commitments** (≤5, each with an owner and an exit criterion).
6. **What I still don't know** (the memo gains credibility by stating this).

### 2.3 Decision rationale (why this shape)

- **Why 30/30/30 and not 7/30/60.** New managers routinely compress "learn" to a week and over-extend "commit" because committing is visible and learning is not. The deliberate 30-day listen period is the biggest single point of leverage in the plan; compressing it is the top-ranked failure mode.
- **Why the deferral contract from exercise-01 is a day-30 deliverable.** Every Phase-2 and Phase-3 decision implies an authority claim. Without the contract, those decisions get relitigated by a partner function the moment they touch production, and the EM burns the first 90 days on avoidable collisions. The contract is not a parallel exercise; it is the gate that unlocks the rest of the plan.
- **Why four investments and not more.** More than four and the EM is personally the bottleneck on all of them. Four fits the operating surfaces (evaluation, release gates, incident taxonomy, documentation) the module identifies as highest-leverage, and matches what a six-person team can absorb without stalling the roadmap.
- **Why the 90-day memo requires a "not changed and why" section.** Without it, the memo reads as a changelog and sets the expectation that momentum == change. With it, the EM teaches partners that deliberate non-action is a managed decision.
- **Why cite NIST AI RMF and OWASP ML Top 10 in Phase 2.** Gap analyses that use only internal language ("we should do more evals") are impossible to prioritize against. Mapping to a public frame forces the EM to say which specific function or category is weakest, which makes the prioritization defensible.

## 3. Validation steps

1. **Phase-gate check.** Day 30 produces the signed deferral contract and role ladder. Day 60 produces the approved Phase-3 commitments. Day 90 produces the memo. If any of the three is missing, the plan has drifted and the EM should walk back one phase before moving forward.
2. **Non-objective audit.** Each phase has explicit non-objectives. Audit yourself at the end of each phase — did you keep them? If the standup format changed in week 2, the "no new processes" non-objective was violated and the EM should ask why.
3. **Partner-sign check.** The Phase-3 commitments must have a signed-off partner for each row that implies deferral (Security on red-team scope, SRE on release-gate changes, Legal/Privacy on data/vendor changes). Unsigned commitments are drafts, not decisions.
4. **Standards mapping check.** Every Phase-2 and Phase-3 investment names the NIST AI RMF function and, where adversarial risk is in scope, the OWASP ML Top 10 category or MITRE ATLAS tactic it addresses. Investments with no mapping are at risk of being vanity work.
5. **Reversibility check.** Before day 30, every action should be reversible. Phase 2 contains at most reversible actions. Phase 3 is where irreversible actions are allowed, and only after partner sign-off. If an irreversible action lands in Phase 1, that is a planning defect to fix, not a success to celebrate.

## 4. Rubric or review checklist

Score out of 20 (5 dimensions × 4 points each). A score below 12 is a redo.

| Dimension | 1 — Missing | 2 — Thin | 3 — Solid | 4 — Strong |
|---|---|---|---|---|
| **Phase discipline** | No phase boundaries | Three phases named, same activities in each | Three phases with distinct objectives *and* distinct non-objectives | All of 3, plus a named gate deliverable at day 30, day 60, day 90 |
| **AI-specific operating surface** | Plan is indistinguishable from a software-EM entry plan | One or two AI-specific items mentioned | Evaluation, release gates, incident taxonomy, and documentation each addressed | All of 3, plus explicit adversarial-risk coverage (OWASP ML Top 10 / MITRE ATLAS) |
| **Integration with exercise-01** | Contract never mentioned | Contract listed as "will do someday" | Contract is a day-30 gate deliverable | All of 3, plus Phase-2 and Phase-3 decisions explicitly reference the contract rows they ride on |
| **Standards grounding** | No framework cited | AI RMF mentioned once | Each phase has at least one NIST AI RMF mapping; OWASP ML Top 10 appears in the gap analysis | All of 3, plus MITRE ATLAS appears where red-teaming is in scope, and the Generative-AI Profile is referenced if the team ships GenAI |
| **Memo quality** | No day-90 memo | Memo exists but reads as a changelog | Memo contains the six required sections including "not changed and why" and "what I still don't know" | All of 3, plus next-quarter commitments are ≤5, each with owner and exit criterion |

## 5. Common mistakes

- **Treating Phase 1 as administrative overhead.** 1:1s, reading runbooks, and shadowing rotations are the entire deliverable of Phase 1. Compressing Phase 1 to "the first week" is the single most common failure mode and causes nearly every Phase-3 commitment to land in the wrong place.
- **Public changes in Phase 1.** Changing standup format, introducing new templates, or publicly critiquing the previous regime in the first 30 days burns credibility that the EM will need in Phase 3. The plan explicitly disallows this; honoring the disallow is a test the team watches.
- **No day-30 deferral contract.** Without it, every Phase-2 and Phase-3 decision runs into "wait, who approves that?" The deferral contract is not a side exercise; it is a gate.
- **Too many Phase-3 investments.** Six or eight investments mean the EM becomes the bottleneck on all of them and ships none. Four is already ambitious for a six-person team; the discipline is visible refusal.
- **Memo as changelog.** A 90-day memo that lists only what changed teaches partners that the EM equates momentum with value. Memos that also name what was deliberately not changed, and what the EM still doesn't know, are the memos that build trust for the next quarter.
- **Internal-language-only gap analysis.** "We need better evals" is not a prioritization. Mapping gaps to NIST AI RMF MEASURE-2/MEASURE-3 and to specific OWASP ML Top 10 categories lets partners rank alongside the team.
- **Skipping the "do nothing" option in Phase 2.** The gap list produced in Phase 2 will contain items that are genuinely not worth closing in the next quarter. The plan is stronger if at least one gap is explicitly deferred with a named reason, not if every gap gets an investment.
- **Numbers as commitments too early.** Committing to "reduce hallucinations by 30% in 90 days" on day 10 is an Phase-1-violation disguised as ambition. Numeric commitments belong in Phase 3, after the gap analysis is signed and the team has a measurement baseline.
- **Treating the plan as private.** The non-objectives in each phase are a commitment device *for the team and partners*. If only the EM knows what they said they wouldn't do, the plan can't hold them to it.

## 6. References

- NIST AI Risk Management Framework (AI RMF 1.0) — official U.S. standards publication. Map every investment to a GOVERN / MAP / MEASURE / MANAGE function. The AI RMF Generative-AI Profile is a published companion if the team ships GenAI. <https://www.nist.gov/itl/ai-risk-management-framework>
- OWASP Machine Learning Security Top 10 — official OWASP project. Use as the structuring taxonomy for the adversarial-risk portion of the Phase-2 gap analysis. <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS — official MITRE project. Use the ATLAS matrix when scoping red-team investment in Phase 3. <https://atlas.mitre.org/>
- Exercise 01 in this module — the role ladder and deferral contract are Phase-1 deliverables for this plan; this solution assumes exercise-01 was completed first.
- Exercise 02 in this module — the canon crosswalk names the specific operating surfaces (release gates, incident taxonomy, documentation, hiring, on-call, SLOs) that Phase 2 and Phase 3 investments draw from.
- Later modules referenced by this plan: mod-102 (hiring), mod-104 (eval-driven SDLC), mod-106 (safety and release triad), mod-107 (incident response), mod-108 (performance management), mod-111 (cross-functional partnership), mod-112 (executive communication).

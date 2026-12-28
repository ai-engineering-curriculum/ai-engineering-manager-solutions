# Exercise 02 — Team Management Canon Crosswalk to AI Engineering — Solution

> Reference solution for `mod-101-role-ladder-and-operating-contract/exercise-02-team-management-canon-crosswalk-to-ai-engineering`. The "canon" ideas named below are widely recognized in engineering-management practice; the exercise's job is to translate — not to replace — them. Where this solution gestures at specific timelines, meeting cadences, or risk categories, those are **local exercise context** that an adopter should calibrate.

## 1. Solution overview

The exercise asks the learner to **crosswalk** the standard engineering-management canon — the ideas a level-45 EM is expected to already hold — against the ways AI engineering changes the shape of those same ideas. The point is not to re-derive first principles; the point is to make visible where the classic playbook still works, where it breaks silently, and where a net-new practice is required. The deliverable is a table plus a short narrative.

A strong crosswalk does three things:

1. **Names the classic idea without strawmanning it.** The canon items below are things a software EM already does; this exercise is about *translation*, not *invention*.
2. **States the AI-engineering shift precisely.** "Non-determinism" is not a shift; "outputs that are correct on average but silently wrong on specific slices, with no deterministic repro from inputs alone" is.
3. **Points to an authoritative frame for the shift.** Where the shift maps to a published standard (NIST AI RMF, OWASP ML Top 10, MITRE ATLAS), the crosswalk cites it rather than inventing new language.

## 2. Worked answer or implementation

### 2.1 The crosswalk table

Each row names (a) the canon idea the EM already practices, (b) the specific shift when applied to AI engineering, (c) the first concrete thing that changes in the EM's week, and (d) the authoritative frame to anchor the shift.

| # | Canon idea (software EM baseline) | What shifts in AI engineering | First operational change | Authoritative frame |
|---|---|---|---|---|
| 1 | **Definition of Done** = code merged, tests pass, deploy green | Done requires a passing **evaluation suite on a held-out set** and a documented production-shadow result, not just unit/integration tests | PR checklist adds "Eval diff reviewed" as a blocking item; a green build with no eval signal does not merge | NIST AI RMF MEASURE-2: AI systems are evaluated for trustworthy characteristics |
| 2 | **Code review** catches logic errors and style | Code review catches **prompt / chain / schema / dataset regressions**, which are not visible in the diff without a side-by-side eval harness | Review template gains a "which eval slices changed and by how much?" section; the EM blocks review without it | NIST AI RMF MEASURE-2, MEASURE-3 (mechanisms to track identified AI risks) |
| 3 | **CI/CD** gates on build, lint, test | CI/CD gates additionally on eval deltas, safety tests, latency/cost regressions, and dataset lineage checks | Release pipeline grows explicit "eval gate" and "safety gate" stages before the deploy step | NIST AI RMF MANAGE-2 (strategies to maximize benefits and minimize risks) |
| 4 | **On-call** responds to pages: errors, latency, saturation | On-call also responds to **behavioral regressions** (quality dropped on a slice, jailbreak observed, toxic output seen) — pages without a stack trace | On-call rotation gains a "quality page" runbook; EM teaches ICs to triage behavioral pages the way they triage reliability pages | OWASP ML Top 10 (behavioral failures are an operational class, not only a security class); MITRE ATLAS for suspected-adversary cases |
| 5 | **Roadmap** is a sequence of features with estimates | Roadmap is a sequence of **hypotheses with eval targets**, where some items are "find out if we can reach X on metric Y" rather than "ship feature Z" | Roadmap artifact adds a "target metric" column and distinguishes capability bets from feature bets; EM resists forcing a date on items whose success is defined by a metric that doesn't yet move | NIST AI RMF MAP-1 (context established) and MAP-2 (categorization of the AI system) |
| 6 | **Incident response** classifies by severity (availability, data loss) | Adds **model / behavioral** incident classes: silent quality regressions, adversarial exploits, hallucinated outputs with user harm, data exfiltration via model inversion | Incident taxonomy document gains three classes (behavioral, safety, adversarial) with distinct ICs; EM uses this in the deferral contract from exercise-01 | OWASP ML Top 10 (e.g., ML02 Data Poisoning, ML09 Output Integrity); MITRE ATLAS tactic/technique catalog |
| 7 | **Metrics review** tracks throughput, p95 latency, error rate | Also tracks **quality metrics per slice**, **drift**, **cost per request**, and **user feedback signals**; aggregate numbers hide the slices that matter | Weekly metrics review template adds a "worst slice this week" and "cost trend" section; EM refuses to end the review until both are answered | NIST AI RMF MEASURE-2, MEASURE-3 |
| 8 | **Documentation** means API docs, runbooks, ADRs | Adds **model and data documentation** (what the model is, which data trained/evaluated it, intended use, known limits) | New project template includes a model/data card stub; EM makes shipping without one a Done-violation (see row 1) | NIST AI RMF MAP-4 and MANAGE-3 emphasize documentation; model and data cards are an industry practice popularized by Mitchell et al. (2019) and Gebru et al. (2018) |
| 9 | **Hiring bar** = algorithms + systems + collaboration | Adds a bar for **data literacy, eval design, and probabilistic-system judgment**; weakens the "unit-testable solution" signal | Interview loop gains an eval-design exercise and a dataset-reasoning question; EM reviews the rubric with the hiring committee before the first loop | Covered in-depth in mod-102 (hiring, leveling, interview loops) |
| 10 | **Performance management** rewards shipped features and reliability | Rewards **shipped capability**, **rigorous evaluation work**, and **safe degradation handling**; "didn't ship" can be the right answer if the eval told the truth | Growth framework gains explicit language for evaluation and judgment-under-uncertainty competencies | Covered in-depth in mod-108 (performance management and growth) |
| 11 | **Build vs. buy** = library, service, or in-house | Adds **model portfolio** (which base model, fine-tuned vs. prompt, vendor vs. open), each with distinct cost, latency, data-handling, and lock-in profiles | Build-vs-buy template gains "vendor terms, data-processing addendum, and exit cost" rows; EM runs decisions through Legal and Procurement, not solo | NIST AI RMF GOVERN-6 (policies for third-party risks); detailed in mod-105 and mod-110 |
| 12 | **Security review** covers auth, injection, supply chain | Adds **AI-specific attack surface**: prompt injection, model extraction, training-data poisoning, model inversion/membership inference | Security review template adds OWASP ML Top 10 and MITRE ATLAS as its checklist; EM does not sign the review alone | OWASP ML Top 10; MITRE ATLAS |
| 13 | **Reliability (SLOs)** = availability and latency targets | Adds **quality SLOs** (acceptable eval-metric regression per release) and **cost SLOs** (acceptable spend per request) alongside availability/latency | SLO dashboard gains quality and cost objectives; error budget conversation now has three axes | NIST AI RMF MEASURE-4 (feedback mechanisms for measurement effectiveness) |
| 14 | **Change management** = feature flags, canary, rollback | Adds **shadow traffic eval**, **progressive-rollout tied to live eval signal**, and **model rollback that includes prompt/dataset version** | Rollout playbook gains a shadow stage and a "roll everything back together" artifact-pinning rule | NIST AI RMF MANAGE-2 |
| 15 | **Stakeholder communication** reports progress against the roadmap | Communicates **probabilistic status** — "eval X is at 78% on slice Y, up 4 points, still 6 short of the ship bar" — rather than feature percent-complete | Weekly exec update template adds an eval-progress chart with a target line; EM resists the pressure to translate it into percent-complete | Covered in-depth in mod-112 (executive communication) |

### 2.2 Narrative — the three categories the table collapses to

Zooming out, the 15 rows cluster into three patterns an EM should internalize:

1. **The canon still works, but the *inputs* change.** Code review, CI/CD, on-call, roadmap, SLOs, change management, stakeholder comms — all remain the right practices, but each now consumes eval and behavioral signals in addition to the classic ones. The failure mode is leaving the practice intact but feeding it only the classic signals, which lets AI-specific regressions through the same door that build-breakage used to come through.
2. **New artifacts become mandatory.** Model/data cards, eval suites, red-team scopes, and safety tests are *not optional extensions*; they are artifacts the EM must make blocking somewhere in the pipeline (Definition of Done, release gate, incident taxonomy). The failure mode is treating these as nice-to-have and discovering during an incident that they don't exist.
3. **A small number of ideas require net-new frames.** Adversarial AI threats (OWASP ML Top 10, MITRE ATLAS), AI-specific governance (NIST AI RMF), and probabilistic communication of status don't have close software-EM analogues. The failure mode is forcing them into the nearest-fit software concept (treating prompt injection as "another injection bug," treating eval regressions as "flaky tests") and losing the specificity.

### 2.3 Decision rationale (why this crosswalk shape)

- **Why 15 rows and not 5.** A five-row crosswalk forces aggregation at the "software vs. AI" level and loses the operational cue. The point of the exercise is to be able to point at a concrete meeting, template, or runbook that changes on Monday. Fifteen rows is roughly the footprint of an EM's recurring operational surface area; shorter crosswalks tend to skip the on-call, hiring, and security rows, which are exactly the rows that expose silent risk.
- **Why map to NIST AI RMF, OWASP ML Top 10, and MITRE ATLAS specifically.** These are the three cited official sources for the module. They cover the three distinct framings an EM needs: lifecycle governance (NIST), threat taxonomy (OWASP), and adversary behavior (ATLAS). Mapping to all three forces coverage of the full surface instead of defaulting to whichever the EM is personally most comfortable with.
- **Why keep classic names in the left column.** Renaming "Definition of Done" to "Evaluation-driven Definition of Done" sounds crisp but costs comprehension when the EM's peers in other orgs want to compare notes. The crosswalk is a translation layer, not a rebranding.
- **Why the "First operational change" column.** Without it the table is theory. With it, the EM can hand the artifact to a tech lead and name the first thing a template, PR, or runbook should change.

## 3. Validation steps

1. **Operational-change reality check.** For each row's "First operational change," open the actual template/doc/pipeline that will change and point at the diff. A row where no artifact changes is aspirational and should be flagged `<!-- needs-research: which template does this change land in? -->`.
2. **Frame-coverage check.** Confirm that at least one row cites NIST AI RMF, at least one row cites OWASP ML Top 10, and at least one row cites MITRE ATLAS. A crosswalk missing any of the three has blind spots.
3. **Partner review.** Hand the table to a non-AI engineering peer and to a Security peer and ask: "Does any row mis-state the canon? Does any row under-state the AI-specific risk?" Both reviewers should sign off before adoption.
4. **Twelve-month test.** Pick three rows and ask: "If I follow this change for a year, which failure disappears?" If you can't name the failure in one sentence, the row isn't earning its place.
5. **No-numbers check.** Confirm no row quotes specific latency, cost, or accuracy numbers as if they were universal. Numbers in the crosswalk should be labeled as context from your team or dropped.

## 4. Rubric or review checklist

Score out of 20 (5 dimensions × 4 points each). A score below 12 is a redo.

| Dimension | 1 — Missing | 2 — Thin | 3 — Solid | 4 — Strong |
|---|---|---|---|---|
| **Canon accuracy** | Strawmans the software canon | Canon items named but imprecise | Canon items named precisely as a non-AI EM would recognize them | All of 3, plus explicit acknowledgment of what the canon continues to get right |
| **Shift specificity** | "Non-determinism" and nothing else | A few shifts, mostly about model quality | Shifts named across lifecycle, people, risk, and comms surfaces | All of 3, plus shift language that would be legible inside a model/data card, a runbook, or a release gate |
| **Operational cash-out** | No "first change" column | Half the rows have one | Every row names a concrete artifact or template that changes | All of 3, plus the changes are internally consistent (e.g., the Definition-of-Done change is reflected in the release-gate change) |
| **Standards grounding** | No external citation | AI RMF cited generically | Rows map to specific AI RMF functions and at least one row each to OWASP ML Top 10 and MITRE ATLAS | All of 3, plus the mapping is precise (named function/control/technique, not a hand-wave) |
| **Narrative quality** | Table only, no synthesis | A paragraph that restates the table | 2.2-style grouping into "canon still works / new artifacts / net-new frames" or an equivalent synthesis | All of 3, plus the narrative identifies the specific failure modes each pattern produces |

## 5. Common mistakes

- **Rewriting the canon in AI words.** Replacing "code review" with "model review" doesn't illuminate anything; it hides the shift under new vocabulary. The exercise is a crosswalk, not a rebranding.
- **Treating "non-determinism" as the whole shift.** Non-determinism is a property, not an operational prescription. The useful shift is at the level of *what the EM does differently* — what the PR checklist asks, what the on-call runbook looks like, what the release gate blocks on.
- **Skipping the people rows.** Many first-draft crosswalks cover model/data/eval/release and skip hiring, performance management, on-call, and comms. Those are the rows most likely to fail silently because they're the furthest from the model. mod-102, mod-108, and mod-112 go deep on them — a crosswalk that pretends they're unchanged is incomplete.
- **Citing frameworks as decoration.** Dropping "NIST AI RMF" into a row without naming the function (GOVERN, MAP, MEASURE, MANAGE) and the specific control signals the standard is just a vibe. The rubric rewards precision.
- **Universal numbers.** "Keep eval regressions under 2%" sounds operational but is wrong as often as it is right. The crosswalk should name the *dimension* (quality SLO per slice) and leave the calibration to the team's data.
- **Owning the crosswalk alone.** The crosswalk crosses into Product, Security, Legal, and SRE terrain. If it hasn't been reviewed by at least one peer in those functions, it will contain a row they'll reject the first time a real decision rides on it.
- **Treating it as finished.** The canon changes as practice matures (e.g., model/data cards became mainstream between 2018 and 2019; the AI RMF Generative-AI Profile was added after the 1.0 release). A crosswalk needs an owner and a review cadence.

## 6. References

- NIST AI Risk Management Framework (AI RMF 1.0) — official U.S. standards publication. Central mapping frame for lifecycle shifts. <https://www.nist.gov/itl/ai-risk-management-framework>
- OWASP Machine Learning Security Top 10 — official OWASP project. Canonical threat taxonomy for AI-specific security crosswalks. <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS — official MITRE project. Adversary tactic/technique matrix for AI systems. <https://atlas.mitre.org/>
- Local curriculum context: mod-102 (hiring), mod-104 (eval-driven SDLC and release gates), mod-105 (vendor and model portfolio), mod-106 (safety guardrails and the release triad), mod-107 (AI incident response), mod-108 (performance management), mod-110 (budget / FinOps / build vs buy), mod-111 (cross-functional partnership), mod-112 (executive communication). Each of the rows above flagged "covered in-depth in mod-XXX" is expanded there.
- Model and data documentation practice (model cards; datasheets for datasets) is an industry convention popularized by Mitchell et al., "Model Cards for Model Reporting," *Proceedings of the Conference on Fairness, Accountability, and Transparency (FAT\* '19)*, ACM, 2019 (<https://dl.acm.org/doi/10.1145/3287560.3287596>), and Gebru et al., "Datasheets for Datasets," arXiv:1803.09010, 2018; *Communications of the ACM* 64(12), 86–92, 2021 (<https://dl.acm.org/doi/10.1145/3458723>).

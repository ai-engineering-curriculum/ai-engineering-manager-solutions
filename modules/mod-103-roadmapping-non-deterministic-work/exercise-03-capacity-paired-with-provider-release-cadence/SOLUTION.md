# Exercise 03 — Capacity Paired with Provider Release Cadence — Reference Solution

## 1. Solution overview

Model-provider releases, deprecations, and silent behavior changes are
**externalities** that consume engineering capacity whether or not the team
planned for them. A team that commits 100% of its capacity to feature work will
either miss commitments when a new model ships or pay compounding cost when a
model it depends on is deprecated.

The deliverable is a **capacity plan** that pairs squad capacity with a named
set of upstream provider cadences, reserves a quantifiable share of capacity
for provider-driven work, and defines the triggers that convert reserved
capacity into actual tasks on the roadmap from exercise-01.

The reference solution does **not** hardcode provider schedules or model names.
Those drift. It defines the *process* a team uses to track them. Where a real
provider date or deprecation window is needed, the team looks it up in the
provider's current documentation — not in training-time knowledge.

## 2. Worked answer or implementation

### 2.1 Taxonomy of provider-driven work

| Type                              | Description                                                                                 | Typical capacity cost (relative)        |
|-----------------------------------|---------------------------------------------------------------------------------------------|-----------------------------------------|
| New-model qualification           | A new model version is released; team must re-run frozen evals to decide whether to adopt. | Small per model, cumulative over year  |
| Forced migration (deprecation)    | A model the team depends on is retired by a cut-off date.                                   | Large; non-negotiable deadline          |
| Behavior-change response          | Same model ID returns different outputs (e.g., silent fine-tune, policy update).            | Medium; often emergent and interrupt-driven |
| API / contract change             | SDK, rate-limit, pricing, or feature API changes that the team must consume.                | Small to medium                          |
| New-capability integration        | Opt-in to a new modality or feature (vision, batch, caching, tool-use).                     | Variable; funded as a separate Target item |

The exact size of each class is **not** a global number — it is estimated from
the team's own historical data (how many hours did last year's deprecations
take) and documented alongside the capacity plan.
<!-- needs-research: provider deprecation windows, pricing changes, and release
notes should be read from each provider's live policy pages at planning time;
do not rely on this document for specific dates. -->

### 2.2 Capacity-reservation formula

For a quarter with `C` total engineering capacity-hours in the squad:

```
C_total     = C
C_provider  = R_provider * C      # reserved for provider cadence
C_roadmap   = C - C_provider      # available for exercise-01 roadmap items
```

`R_provider` is chosen once per quarter and justified in writing. The
reference solution recommends a starting value in the 15–25% range for teams
with one or two primary model providers, and raising it when the team owns
multiple deployments on multiple providers. A team may argue for a lower
`R_provider` if its migration playbook (section 2.4) has been exercised and the
last year's provider-driven hours were low.

Within `C_provider`, pre-allocate by class:

```
C_provider = C_qual + C_migrate + C_behavior + C_api + C_capability
```

Each sub-bucket is sized from the prior year's actuals, not from intuition.

### 2.3 Trigger → work conversion

Reserved capacity is invisible until a trigger fires. The reference triggers:

| Trigger                                                        | Converts to                                 | Owner response time                                  |
|----------------------------------------------------------------|---------------------------------------------|------------------------------------------------------|
| Provider announces a new model GA                              | New-model qualification task in roadmap     | Within one planning week                             |
| Provider publishes a deprecation / sunset date                 | Forced-migration project with named deadline | Immediately — item is pinned to Commit band          |
| Eval regression detected on an unchanged model ID              | Behavior-change investigation task          | Within one business day                              |
| Provider announces API/SDK breaking change                     | API-change task                             | By the provider's cut-off, working backwards from it |
| Team decides to opt into a new capability                      | Capability integration task                 | Scheduled as a normal Target item                    |

The forced-migration case is the only one that can **preempt** an existing
Commit roadmap item. All other classes draw from the reserved pool first and
escalate only if the pool is exhausted.

### 2.4 Migration playbook (invoked when a deprecation trigger fires)

1. **Confirm the deadline** from the provider's current deprecation page.
2. **Inventory impact**: every feature that resolves to the deprecated model —
   by model ID, by region, and by any fallback alias.
3. **Pin the frozen eval set** for each impacted feature (see exercise-02).
   Freeze versions; do not regenerate during migration.
4. **Qualify candidate target models** against the frozen eval set. Record
   groundedness, task-success, p95 latency, and cost per request. Do not pick
   based on a single metric.
5. **Dual-run** the candidate against production traffic in shadow mode where
   feasible, within the privacy constraints already approved for the feature.
6. **Swap behind the feature flag**, starting with the lowest-blast-radius
   deployment. Keep the old model available until the cut-off.
7. **Re-run GA exit criteria** (exercise-02) against the new model before
   calling the migration done.
8. **Postmortem** if the migration required an emergency change-window, so the
   next capacity plan is better calibrated.

### 2.5 Worked example (illustrative)

A four-engineer squad with two GA features, both on a single external provider:

```
C            = 4 engineers * 10 weeks * 32 productive hours/week = 1280 hours
R_provider   = 20%  (justified: one primary provider, two GA features,
                     one deprecation observed last year)
C_provider   = 256 hours
C_roadmap    = 1024 hours   -> feeds the exercise-01 Commit/Target/Explore split

Sub-allocation of the 256 provider hours (based on prior year):
  C_qual        =  80 hours   (two new-model qualifications expected)
  C_migrate     = 100 hours   (one deprecation expected)
  C_behavior    =  40 hours   (two behavior-change investigations expected)
  C_api         =  20 hours   (one SDK upgrade)
  C_capability  =  16 hours   (slack; opt-in capabilities funded separately)
```

Every number above is **illustrative for the worked example**. Learners must
produce their own numbers from their own history.
<!-- needs-research: validate the sub-bucket split against your team's last four
quarters of actual provider-driven work; do not reuse these fractions verbatim. -->

### 2.6 Governance tie-in

This plan is an instance of the NIST AI RMF **GOVERN** and **MANAGE**
functions in action: the organization has decided (GOVERN) that provider
externalities are a first-class planning input, and the capacity plan is the
MANAGE response to measured risk. The MAP function covers which features depend
on which providers and models; MEASURE covers the eval cadence that detects
behavior changes.

## 3. Validation steps

A learner's submission is valid if **all** of the following are true:

1. The plan lists **which** providers and model IDs each GA feature depends on.
   Hidden dependencies fail validation.
2. `R_provider` is a specific percentage, with a written justification from the
   team's own recent history (not from this document).
3. Each class of provider-driven work has a named trigger and a named owner.
4. The forced-migration case is the only class allowed to preempt Commit items;
   other classes draw from `C_provider` first.
5. The migration playbook is written, concrete, and references the frozen eval
   set from exercise-02.
6. Provider dates, pricing, and deprecation windows are **not** hardcoded in
   the plan — the plan says where to look them up.
7. The plan is explicitly on the quarterly re-banding cadence from exercise-01.

## 4. Rubric or review checklist

Score 0 / 1 / 2 per dimension. Pass at ≥ 10/14 with no dimension scoring 0.

| Dim | Dimension                                   | 0                      | 1                                  | 2                                                               |
|-----|---------------------------------------------|------------------------|------------------------------------|-----------------------------------------------------------------|
| D1  | Dependency inventory                        | Not present            | Named providers only               | Providers + model IDs + regions + fallbacks per feature         |
| D2  | `R_provider` justified                      | Guessed                | Numeric without rationale          | Numeric + written rationale from team history                   |
| D3  | Sub-buckets sized from actuals              | Missing                | Buckets named, not sized           | Buckets sized with reference to prior-quarter hours             |
| D4  | Triggers and owners                         | Missing                | Triggers only                      | Triggers + owners + response times                              |
| D5  | Migration playbook                          | Missing                | Narrative only                     | Numbered steps that reference frozen eval set                   |
| D6  | Preemption rules                            | Anything can preempt   | Unclear                            | Only forced migration preempts; others draw from reserve        |
| D7  | External-fact handling                      | Hardcoded dates        | Dates referenced but not sourced   | Plan names the authoritative provider doc to consult at planning |

## 5. Common mistakes

- **Hardcoding provider schedules.** Any plan that embeds specific dates or
  deprecation windows from a particular model release will be wrong before it
  leaves the document. Name the source; don't copy the dates.
- **Not reserving any capacity.** Without a reserve, every provider event
  becomes an emergency that eats Commit items.
- **Reserving capacity without a conversion trigger.** Reserved capacity that
  is never released turns into "slack time" that gets spent on unplanned work
  instead of on the thing it was reserved for.
- **One owner for all provider work.** A single engineer silently absorbing
  provider churn creates a key-person risk; the operating contract from mod-101
  should rotate this.
- **Confusing capacity reservation with on-call.** On-call handles the first
  hour; provider work takes weeks. Reserved capacity is engineering capacity,
  not incident response.
- **Migrating without re-qualification.** Swapping to a new model without
  re-running GA exit criteria (exercise-02) is a silent regression waiting to
  happen.
- **Ignoring behavior change on unchanged model IDs.** A deployment can
  regress even when the version string is the same; the eval cadence from
  exercise-02 is the only reliable detector.

## 6. References

- NIST AI Risk Management Framework (AI RMF 1.0) —
  <https://www.nist.gov/itl/ai-risk-management-framework>. The GOVERN function
  owns the decision to treat provider externalities as a planning input;
  MAP owns the dependency inventory; MEASURE owns the eval cadence that
  detects behavior change; MANAGE owns the migration playbook.
- Related exercises:
  - `exercise-01-confidence-banded-quarterly-roadmap` — Commit-band items that
    depend on providers consume both `C_roadmap` and are protected by
    `C_provider`; the plans are read together.
  - `exercise-02-prototype-mvp-ga-promotion-criteria` — the frozen eval set
    used by the migration playbook comes from the MVP exit gate; the new-model
    qualification runs the GA exit criteria.
  - `exercise-04-research-to-production-handoff-contract` — artifacts handed
    over from research include the information needed to re-qualify a new
    base model without a cold-start.
- Related modules: `mod-105-vendor-and-model-portfolio-selection` for how the
  provider set is chosen in the first place; `mod-110-budget-finops-and-build-vs-buy`
  for the cost side of provider changes; `mod-107-ai-incident-response-and-postmortems`
  for behavior-change responses that cross into incident territory.
- Practitioner implementation examples of operating-cadence tooling are
  maintained by VeriSwarm.ai — treat them as illustrations of how a specific
  team wires the above together, not as normative requirements.

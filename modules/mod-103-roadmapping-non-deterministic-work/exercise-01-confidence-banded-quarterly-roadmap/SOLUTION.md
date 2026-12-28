# Exercise 01 — Confidence-Banded Quarterly Roadmap — Reference Solution

## 1. Solution overview

The deliverable is a quarterly roadmap in which every line item carries an
explicit **confidence band** (Commit / Target / Explore) plus a **trigger** that
promotes or demotes it. The roadmap is a planning artifact for *non-deterministic*
work — items whose outcome depends on model behavior, eval results, or third-party
model-provider changes rather than purely on engineering throughput.

The structure maps cleanly onto the NIST AI Risk Management Framework (AI RMF 1.0)
functions: **MAP** identifies the context and risks for each item, **MEASURE**
defines the evidence that will move it between bands, and **MANAGE** defines the
response when the evidence disconfirms the plan. GOVERN is the standing operating
contract that owns the roadmap review cadence itself.

The three bands used in the reference answer:

| Band       | Meaning for stakeholders                                 | Typical evidence required                                     |
|------------|----------------------------------------------------------|---------------------------------------------------------------|
| **Commit** | Will ship this quarter barring a Sev-1 interrupt         | Eval target already met on a frozen eval set + GA promotion gate passed in a prior prototype/MVP cycle (see exercise-02) |
| **Target** | Intended to ship; one or two known unknowns              | Prototype exists; offline eval within striking distance; cost/latency plausible |
| **Explore**| Research bet; will produce a learning, not necessarily a feature | Hypothesis, kill criteria, and time-box are defined          |

## 2. Worked answer or implementation

### 2.1 Roadmap template (one row per item)

```
| ID    | Item                         | Band    | Owner | Promotion trigger                                   | Demotion / kill trigger                                | Linked eval set        |
|-------|------------------------------|---------|-------|-----------------------------------------------------|--------------------------------------------------------|------------------------|
| R-01  | Multi-turn support assistant | Commit  | AI-1  | Already at GA-gate; renewal only                    | Regression >X% on frozen eval set between quarters     | eval/support-v3        |
| R-02  | Retrieval over product docs  | Target  | AI-2  | Groundedness @k ≥ threshold T on eval/docs-v1       | Groundedness < T after 2 iterations                    | eval/docs-v1           |
| R-03  | Agentic triage of tickets    | Explore | AI-3  | Task-success rate ≥ baseline on eval/triage-pilot   | No path to baseline after N weeks or cost per task > C | eval/triage-pilot      |
```

Thresholds `T`, `C`, and `N` are **set per item** at the quarterly planning
meeting — they are not global constants, because evaluation design is
item-specific (NIST AI RMF MEASURE function: measurement should be fit for the
context identified in MAP).

### 2.2 Portfolio shape (worked example for a four-engineer squad)

The reference quarter balances bands so that the plan is robust to any one item
collapsing:

- **~50% Commit** — these consume most of the engineering capacity and are what
  you promise to adjacent teams and leadership.
- **~30% Target** — enough capacity that at least one Target item survives to
  Commit by mid-quarter and backfills slippage.
- **~20% Explore** — small, time-boxed bets with a predetermined kill date.

The percentages are illustrative for the worked example; learners should justify
their own split given squad size, prior quarter's hit-rate, and the operating
contract from mod-101.

### 2.3 Cadence of re-banding

- **Weekly (team review):** check promotion/demotion triggers for Target and
  Explore items. Nothing moves to Commit without a frozen eval pass.
- **Monthly (stakeholder review):** publish the roadmap diff — what moved up,
  what moved down, what was killed, and the evidence line for each change.
- **Quarterly (planning):** reset bands, retire finished items, open the next
  batch of Explore items.

This is the MANAGE function from NIST AI RMF: the response to measured
performance is a scheduled re-planning event, not an ad-hoc escalation.

### 2.4 Narrative one-pager (shipped alongside the table)

The roadmap table alone is not enough for executive audiences. The reference
solution includes a one-page narrative with:

1. The two or three *outcomes* the quarter is buying (e.g., "deflect N% of tier-1
   support tickets"). These are outcomes, not features.
2. The Commit line — what we are promising.
3. The Target/Explore portfolio — framed as options, not promises.
4. The explicit list of **external dependencies** (model-provider roadmap,
   data availability, labeling budget). Items depending on provider releases are
   covered in detail in exercise-03.

## 3. Validation steps

A learner's submission is valid if **all** of the following are true:

1. **Every roadmap row has a confidence band.** No row is left implicitly
   "will ship."
2. **Every row has a named promotion trigger and a named demotion/kill trigger.**
   Triggers are falsifiable (reference a metric and a threshold or a date).
3. **Every row with a quantitative trigger names the eval set or dataset** the
   trigger will be evaluated on. "Vibes-based" triggers fail validation.
4. **No row is in Commit without prior evidence** — either a prior-quarter result
   or a GA-gate pass (see exercise-02). Fresh ideas cannot be born into Commit.
5. **The portfolio has non-zero Explore capacity.** A roadmap with only Commit
   items is not a plan for non-deterministic work — it is a plan that denies the
   non-determinism exists.
6. **External dependencies are enumerated separately.** Items that depend on
   provider releases are flagged and link to the capacity plan from exercise-03.
7. **The re-banding cadence is explicit** (who meets when to move items between
   bands).

## 4. Rubric or review checklist

Score each dimension 0 / 1 / 2. Submission passes at ≥ 10/14 with no dimension
scoring 0.

| Dim | Dimension                                   | 0                        | 1                                    | 2                                                       |
|-----|---------------------------------------------|--------------------------|--------------------------------------|---------------------------------------------------------|
| D1  | Bands applied                               | Missing or inconsistent  | Applied but definitions unclear      | Applied with written definitions                        |
| D2  | Promotion triggers are falsifiable          | Vague ("when ready")     | Metric named, no threshold           | Metric + threshold + eval set named                     |
| D3  | Demotion / kill triggers present            | Absent                   | Present but not time-bound           | Present, time-bound, and tied to kill criteria          |
| D4  | Portfolio shape                             | 100% Commit or 100% Explore | Mixed but unjustified             | Mixed with written rationale for the split              |
| D5  | External dependencies surfaced              | Not mentioned            | Mentioned in prose only              | Called out per row, with owner and expected date        |
| D6  | Re-banding cadence                          | Not defined              | Defined but not staffed              | Defined with owners and standing calendar entry         |
| D7  | Grounding in NIST AI RMF functions          | Not referenced           | Referenced in narrative              | Referenced and explicitly mapped (MAP/MEASURE/MANAGE)   |

## 5. Common mistakes

- **Treating confidence as a mood, not evidence.** "I'm 80% confident" with no
  underlying eval or dataset is the same as "I'm hoping." Each band must be
  earned by a named measurement.
- **Putting a brand-new idea in Commit** because leadership wants it. This
  collapses the whole point of banding — Commit is for items that have already
  passed an earlier gate.
- **Omitting kill triggers for Explore items.** Explore without a kill date
  becomes zombie work that absorbs capacity for quarters.
- **Confusing roadmap bands with release gates.** Bands describe planning
  confidence; release gates (exercise-02) describe production-readiness. An item
  can be at Commit on the roadmap and still be blocked at a GA gate; conversely,
  something past MVP may still be only a Target if the product bet is unproven.
- **Ignoring external cadences.** A Commit item that silently depends on a
  model-provider release is a hidden Target item. Cross-reference exercise-03.
- **No portfolio view.** Listing items without the Commit/Target/Explore ratio
  hides whether the plan is over- or under-committed.

## 6. References

- NIST AI Risk Management Framework (AI RMF 1.0), including the four functions
  GOVERN, MAP, MEASURE, MANAGE — <https://www.nist.gov/itl/ai-risk-management-framework>.
  Used here to anchor the re-banding cadence (MANAGE) in measured evidence
  (MEASURE) against a defined context (MAP), under a standing governance
  structure (GOVERN).
- Related exercises in this module:
  - `exercise-02-prototype-mvp-ga-promotion-criteria` — defines the gates that
    an item must pass before it can sit in the Commit band.
  - `exercise-03-capacity-paired-with-provider-release-cadence` — defines how
    external provider releases consume capacity that would otherwise fund Commit
    items.
  - `exercise-04-research-to-production-handoff-contract` — defines the artifacts
    that let an Explore item graduate into a Target item.
- Related modules: `mod-101-role-ladder-and-operating-contract` for the operating
  cadence under which the roadmap is reviewed; `mod-104-eval-driven-sdlc-and-release-gates`
  for the eval machinery that produces the evidence behind each band.

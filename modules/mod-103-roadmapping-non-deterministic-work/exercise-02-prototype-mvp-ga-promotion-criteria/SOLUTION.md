# Exercise 02 — Prototype → MVP → GA Promotion Criteria — Reference Solution

## 1. Solution overview

The deliverable is a **three-stage promotion contract** that any AI feature must
pass through before reaching General Availability. Each stage has written entry
criteria, exit criteria, and a named approver. The contract exists to prevent
two failure modes common in non-deterministic work:

1. **Demo-to-prod leakage** — a prototype that looked good on three handpicked
   examples is quietly rolled out and then regresses on the long tail.
2. **Perpetual beta** — a feature that never leaves "MVP" because nobody wrote
   down what GA actually requires.

The reference solution anchors each stage to three families of evidence:

- **Quality evidence** — offline evals on a frozen, versioned dataset (ties into
  the eval machinery from `mod-104-eval-driven-sdlc-and-release-gates`).
- **Operational evidence** — latency, cost, error budget, rollback readiness.
- **Safety and security evidence** — review against the threat models in the
  OWASP Machine Learning Security Top 10 and MITRE ATLAS, plus the risk
  management loop in NIST AI RMF (MAP → MEASURE → MANAGE).

## 2. Worked answer or implementation

### 2.1 The three stages and their contracts

#### Prototype

- **Purpose:** prove the core capability exists. Usually one engineer plus a
  product partner, on synthetic or hand-curated data.
- **Audience:** internal; no real-user traffic.
- **Entry criteria:**
  - A written hypothesis of the form "model + prompt + data X can achieve task
    Y to threshold Z on eval set E." If E does not exist, the first deliverable
    is E, not the prototype.
  - An explicit kill date (consistent with Explore items in exercise-01).
- **Exit criteria (to enter MVP):**
  - Eval harness exists and runs in CI; results reproducible.
  - A minimal version of the frozen eval set exists (≥ N labeled examples —
    N is justified in writing, not picked arbitrarily).
  - Baseline performance on the eval set is documented, even if it is bad.
  - A **MAP** artifact from NIST AI RMF: context, intended users, intended uses,
    known limitations, out-of-scope uses.
- **Approver:** AI engineering manager (owner of the roadmap commitment).

#### MVP

- **Purpose:** put the feature in front of a narrow, consenting audience to
  learn whether the quality bar holds outside the development set.
- **Audience:** beta cohort — opt-in, feature-flagged, bounded traffic.
- **Entry criteria (all exit criteria of Prototype, plus):**
  - **Guardrails in place** — input filters, output filters, and refusal/fallback
    behavior defined. Adversarial prompts and data-handling misuse are modeled
    using OWASP ML Top 10 categories; model-attack scenarios relevant to the
    deployment (e.g., prompt injection, model evasion, data poisoning) are
    mapped against MITRE ATLAS techniques and have at least one mitigation each.
  - **Rollback plan** written and tested — the feature flag's "off" path is
    exercised at least once in staging.
  - **Observability**: per-request inputs/outputs (subject to the privacy
    policy), eval metrics, latency p50/p95/p99, cost per request, and a thumbs
    up/down or implicit feedback signal.
  - **On-call ownership** assigned — a named oncall rotation that can
    acknowledge and roll back within the response time defined in the operating
    contract (mod-101).
- **Exit criteria (to enter GA):**
  - Frozen eval set has grown to cover the categories of real traffic observed
    during MVP (not only the synthetic slice).
  - Quality threshold on the frozen eval set has been held for a defined number
    of consecutive weekly runs (number is set per feature, justified in
    writing).
  - Cost-per-request and p95 latency meet the SLO targets defined for GA; no
    silent regressions in the last two weekly runs.
  - A postmortem has been filed for any Sev-1 or Sev-2 incident observed during
    MVP (ties into `mod-107-ai-incident-response-and-postmortems`).
  - Safety review sign-off: documented pass against the OWASP ML Top 10
    categories applicable to the deployment, with mitigations or accepted-risk
    rationale for each; MITRE ATLAS threat scenarios relevant to the system
    have at least one detection or mitigation; NIST AI RMF **MANAGE** artifact
    enumerates residual risks and owners.
- **Approver:** AI engineering manager + the product owner + a named safety or
  risk reviewer (role defined by the operating contract from mod-101).

#### GA

- **Purpose:** default-on for the intended user population, with a stable SLO
  and an ongoing eval cadence.
- **Audience:** all users in the intended segment.
- **Entry criteria (all exit criteria of MVP, plus):**
  - Weekly eval cadence is automated and posts to a durable artifact store;
    regressions page the on-call.
  - A written deprecation / model-swap plan — how a new base model is tested
    and rolled in without restarting this whole process (ties to exercise-03).
  - Cost ceiling and alert threshold agreed with finance partner
    (`mod-110-budget-finops-and-build-vs-buy`).
  - Executive communication artifact (release note, scope, limitations)
    produced per the standard in `mod-112-executive-communication-and-stakeholder-reporting`.
- **Ongoing criteria (post-GA):**
  - Standing review on the regular cadence from mod-101.
  - Any eval regression below the GA threshold auto-pages the on-call and
    demotes the item on the roadmap (exercise-01) until it recovers.
- **Approver:** AI engineering manager, product owner, safety/risk reviewer,
  and (if required by the operating contract) an engineering director.

### 2.2 Promotion flow (worked example for a retrieval feature)

```
Prototype:
  eval set = eval/docs-v0 (120 handwritten Q/A)
  baseline groundedness = 0.42 (recorded, not shipped)
  exit = eval reproducible in CI; MAP artifact written
      -> exit granted, proceed to MVP

MVP:
  cohort = internal employees, feature flag on
  guardrails = input length cap, PII scrubber, refusal if top-k retrieval
               similarity below threshold; OWASP ML Top 10 and MITRE ATLAS
               review completed
  frozen eval = eval/docs-v1 (420 examples incl. real beta queries)
  SLO = groundedness >= 0.78 and p95 latency <= 2.0 s
  observed four consecutive weeks: groundedness 0.79, 0.81, 0.80, 0.82
      -> exit granted, proceed to GA

GA:
  rollout = 100% of intended segment
  weekly eval cadence active; regression pages on-call
  cost ceiling set with finance; model-swap plan references exercise-03
      -> feature is on the operating cadence
```

The specific numeric thresholds above are **illustrative for the worked example**.
Real thresholds are set per feature and justified in the MVP entry doc.
<!-- needs-research: in your own org, confirm with safety and compliance partners
which thresholds are acceptable for the deployment context before adopting any
specific number from this worked example. -->

### 2.3 Artifacts produced at each stage

- Prototype → `prototype.md` (hypothesis, kill date, eval set pointer,
  baseline).
- MVP → `mvp-entry.md` (guardrails, rollback, observability, on-call),
  `mvp-exit.md` (SLO evidence, safety review, postmortems).
- GA → `ga-entry.md` (deprecation plan, cost ceiling, release note),
  `ga-ongoing.md` (weekly eval cadence record).

## 3. Validation steps

A learner's submission is valid if **all** of the following are true:

1. All three stages are defined with named approvers.
2. Each stage has entry **and** exit criteria written separately. "Exit" criteria
   from stage N and "entry" criteria for stage N+1 may reference each other but
   must be explicitly listed on both sides.
3. Exit criteria for MVP include an OWASP ML Top 10 review and an MITRE ATLAS
   threat scenario mapping. "Safety was reviewed" with no framework reference
   fails validation.
4. Exit criteria for MVP include a NIST AI RMF MANAGE artifact (residual risks
   and owners).
5. Exit criteria from MVP include a frozen, versioned eval set — versioned
   meaning it has an identifier that cannot drift silently.
6. GA criteria include an ongoing eval cadence and a regression response path.
7. No numeric threshold is presented as a global constant — every threshold in
   the submission is either justified for the specific feature or explicitly
   marked as illustrative.

## 4. Rubric or review checklist

Score 0 / 1 / 2 per dimension. Pass at ≥ 12/18 with no dimension scoring 0.

| Dim | Dimension                                      | 0                     | 1                           | 2                                                              |
|-----|------------------------------------------------|-----------------------|-----------------------------|----------------------------------------------------------------|
| D1  | Stage definitions distinct                     | Stages collapsed      | Stages named, criteria thin | Stages named with separate entry & exit criteria               |
| D2  | Eval evidence tied to frozen, versioned set    | No eval set           | Eval set unversioned        | Versioned eval set referenced at each stage                    |
| D3  | OWASP ML Top 10 mapping at MVP                 | Not referenced        | Referenced as a label       | Mapped per category with mitigations or accepted-risk notes    |
| D4  | MITRE ATLAS threat scenarios at MVP            | Not referenced        | Referenced generally        | Specific techniques identified with detections/mitigations     |
| D5  | NIST AI RMF MAP/MANAGE artifacts               | Not referenced        | Referenced in one stage     | Referenced at Prototype (MAP) and MVP (MANAGE)                 |
| D6  | Rollback and on-call                           | Missing               | Named but not tested        | Rollback tested + on-call rotation assigned                    |
| D7  | GA ongoing cadence                             | Missing               | Weekly eval but no response | Weekly eval + regression auto-pages + demotes on roadmap       |
| D8  | Thresholds justified or marked illustrative    | Hardcoded globally    | Mixed                       | Every number is justified or explicitly illustrative           |
| D9  | Approvers named per stage                      | Missing               | Named but overlapping       | Named with separation of duties                                |

## 5. Common mistakes

- **Collapsing MVP and GA.** "Beta == GA with a feature flag" is the single
  most common failure. GA requires an ongoing cadence; MVP is time-bounded.
- **Treating safety as a checkbox.** Writing "safety reviewed" without naming
  the framework (OWASP ML Top 10, MITRE ATLAS) and the specific categories or
  techniques reviewed is not a safety review.
- **Shipping with an unversioned eval set.** If the eval set can be edited
  without a version bump, the promotion evidence is meaningless by the time
  someone looks back at it.
- **No rollback test.** Writing a feature flag plan is not the same as
  exercising the "off" path. Exercise it in staging before MVP opens.
- **Picking thresholds from a blog post.** Numbers (quality, latency, cost) are
  set for the specific feature and user population. Copying a number from an
  external source without justification fails validation.
- **No regression response.** A weekly eval that nobody acts on is not a gate;
  it is decoration. Regressions must route to an owner.
- **Confusing promotion gates with roadmap bands.** A GA feature can still be
  demoted from Commit to Target on the roadmap (exercise-01) if a provider
  change or regression breaks the SLO — the two models interact but are not
  the same artifact.

## 6. References

- OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>. Used at the
  MVP exit gate to ensure each applicable category is either mitigated or
  explicitly accepted as residual risk.
- MITRE ATLAS (Adversarial Threat Landscape for Artificial-Intelligence
  Systems) — <https://atlas.mitre.org/>. Used at the MVP exit gate to map
  realistic adversary techniques (e.g., prompt injection, model evasion,
  training-data poisoning) against the deployment and require at least one
  detection or mitigation per in-scope technique.
- NIST AI Risk Management Framework (AI RMF 1.0) —
  <https://www.nist.gov/itl/ai-risk-management-framework>. The Prototype stage
  produces the MAP artifact (context, intended uses, limitations); the MVP
  stage produces the MANAGE artifact (residual risks and owners); the ongoing
  GA cadence is the MEASURE loop.
- Related exercises:
  - `exercise-01-confidence-banded-quarterly-roadmap` — items in the Commit
    band must have passed the GA gate here; items in Target must be between
    MVP entry and GA exit.
  - `exercise-03-capacity-paired-with-provider-release-cadence` — the GA
    "deprecation / model-swap plan" lives there.
  - `exercise-04-research-to-production-handoff-contract` — defines the
    artifacts a research team must hand over so that a prototype can enter the
    MVP stage at all.
- Related modules: `mod-104-eval-driven-sdlc-and-release-gates` (eval machinery
  that produces the quality evidence); `mod-106-safety-guardrails-and-the-release-triad`
  (guardrail design patterns referenced at MVP entry);
  `mod-107-ai-incident-response-and-postmortems` (response path for GA
  regressions).

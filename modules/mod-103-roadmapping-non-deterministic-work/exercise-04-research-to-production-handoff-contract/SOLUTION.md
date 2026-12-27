# Exercise 04 — Research-to-Production Handoff Contract — Reference Solution

## 1. Solution overview

The deliverable is a written **handoff contract** that defines exactly what a
research or applied-science team hands over so that an engineering team can
operate the resulting model or pipeline in production — and what the
engineering team commits to in return.

The failure mode this contract prevents: a research team "throws a notebook
over the wall," the engineering team reproduces its outputs well enough to
ship, and six months later nobody can:

- Explain what the model is for and what it is *not* for.
- Reproduce the training data or evaluation.
- Decide whether a new base-model release should replace it.
- Attribute a production regression to a change in data, prompt, model, or
  guardrails.

The contract is bidirectional. Research owes a defined artifact set and a
time-bounded support window. Engineering owes a defined operating stance (SLOs,
eval cadence, incident response).

The structure aligns with the NIST AI Risk Management Framework: the research
side provides the **MAP** artifacts (context, intended uses, known limits) and
seed **MEASURE** artifacts (eval set and baseline); engineering owns the
ongoing **MEASURE** and **MANAGE** loops, under the standing **GOVERN**
structure from the operating contract (mod-101).

## 2. Worked answer or implementation

### 2.1 Artifacts research must hand over

Each artifact is required to be a durable, versioned file in a shared
repository — not a notebook, not a Slack message, not a Google doc that can
silently change.

**A. Model card**

A written description of the model. Required fields:

- Intended use and users; out-of-scope uses.
- Training-data description at the category level (not the row level, for
  privacy reasons): sources, time window, known biases or coverage gaps,
  licensing status.
- Known limitations and failure modes observed during research.
- Human-review requirements, if any (e.g., "outputs must be reviewed before
  being sent to external customers in use case X").

**B. Frozen evaluation set and harness**

- A versioned eval set (identifier, row count, construction methodology,
  labeler guidance). Ties to the frozen eval requirement in exercise-02.
- An eval harness that runs in CI and produces the same metric values on the
  same inputs and seeds.
- Baseline metric values recorded for the handed-over model/pipeline.

**C. Reproducibility package**

- Code sufficient to re-produce the handed-over model or pipeline: prompts,
  retrieval-index build steps, fine-tuning recipe, random seeds, library
  versions pinned.
- A smoke test that runs end-to-end in CI.

**D. Risk and safety artifact**

- OWASP ML Top 10 review for the applicable categories, with mitigations or
  documented accepted risk.
- MITRE ATLAS threat-model entries for techniques realistically applicable to
  the deployment (e.g., prompt injection, model evasion, training-data
  poisoning), each with a detection or mitigation.
- NIST AI RMF **MAP** artifact.

**E. Operating guidance for engineering**

- Expected quality bands on the frozen eval set (red / yellow / green) and the
  recommended response at each band.
- Latency and cost profile observed during research, as a starting point for
  SLO negotiation — not as the final SLO.
- Expected behavior on provider model-version changes, and the minimum
  re-qualification procedure (ties into exercise-03).

**F. Support window**

- A named research point of contact and a time-bounded support commitment
  (for example, "the research team will respond to triage questions on this
  pipeline for N weeks after handover"). After the window, ownership is
  unambiguously engineering's.

### 2.2 Commitments engineering makes in return

- **Operate the eval cadence.** The frozen eval set is re-run on a defined
  schedule; regressions page on-call and trigger the response from
  `mod-107-ai-incident-response-and-postmortems`.
- **Preserve the artifacts.** The reproducibility package is maintained under
  version control; no silent edits to the eval set or baseline.
- **Respect the model card.** Out-of-scope uses are not quietly added to the
  product surface without routing back through the MVP stage (exercise-02).
- **Fund the migration playbook.** When a provider deprecation or new-model
  release lands (exercise-03), engineering runs the re-qualification using the
  handed-over eval set and harness.
- **Close the feedback loop.** Production failure signals (incidents,
  thumbs-down feedback, regressions) are summarized back to research on a
  defined cadence so the next version is better calibrated.

### 2.3 Handoff ceremony

The contract is executed, not just signed. The reference ceremony:

1. Research walks engineering through the model card and the known limitations
   in a recorded session.
2. Engineering runs the smoke test in its own CI, from a fresh clone, with no
   research team member driving the keyboard. **If the smoke test does not
   pass on the first try, the handoff is not accepted.**
3. Engineering runs the eval harness and confirms the baseline numbers match
   within a defined tolerance.
4. Both sides sign the handoff document (literally or digitally). The document
   enumerates all artifacts, the support window, and the engineering
   commitments.
5. The item moves from Explore or Target on the roadmap to the stage it has
   earned under exercise-02 (typically MVP entry).

### 2.4 Worked example (illustrative)

A retrieval-augmented summarization pipeline moving from an applied-science
team to a product squad.

```
Artifacts handed over:
  - model-card.md                 (intended uses, out-of-scope uses, limits)
  - eval/summarize-v1/            (420 labeled examples; harness runs in CI)
  - repro/                        (prompt, index-build script, pinned deps)
  - risk/owasp-mapping.md         (per-category review)
  - risk/atlas-threats.md         (prompt injection, data poisoning, evasion)
  - risk/nist-ai-rmf-map.md       (MAP artifact)
  - ops/guidance.md               (red/yellow/green bands; latency and cost
                                   observed in research)
  - support.md                    (research POC + support window end date)

Engineering commitments recorded:
  - weekly run of eval/summarize-v1 posted to the eval dashboard
  - on-call paged on red-band regression
  - frozen eval set preserved; any change requires versioned release
  - re-qualification obligation on provider model change

Handoff ceremony outcome:
  - Smoke test passed on fresh clone: yes
  - Eval baseline reproduced within tolerance: yes
  - Signed by: research lead, engineering lead
  - Next step: feature enters MVP stage under exercise-02
```

Numbers and names above are **illustrative for the worked example**.
<!-- needs-research: the specific tolerance for eval baseline reproduction, and
the length of the research support window, should be set per handoff with
input from both teams; neither is a global constant. -->

## 3. Validation steps

A learner's submission is valid if **all** of the following are true:

1. All six artifact categories (A–F) are present, each pointing to a durable,
   versioned location.
2. The model card lists **both** intended and out-of-scope uses.
3. The eval set is versioned and has a recorded baseline for the handed-over
   model.
4. The reproducibility package passes a fresh-clone smoke test. A handoff that
   has never been smoke-tested on a fresh clone fails validation.
5. The risk artifact references OWASP ML Top 10 and MITRE ATLAS by name, with
   per-category or per-technique notes, and includes a NIST AI RMF MAP
   artifact.
6. Engineering's commitments are enumerated separately from research's
   deliverables.
7. The support window has a named contact and a specific end date (not "we'll
   help out for a while").
8. The handoff ceremony is defined and has an explicit acceptance criterion
   (smoke test + baseline reproduction).

## 4. Rubric or review checklist

Score 0 / 1 / 2 per dimension. Pass at ≥ 12/18 with no dimension scoring 0.

| Dim | Dimension                                   | 0                   | 1                               | 2                                                                   |
|-----|---------------------------------------------|---------------------|---------------------------------|---------------------------------------------------------------------|
| D1  | Model card                                  | Missing             | Present without out-of-scope    | Intended + out-of-scope uses + known limits                         |
| D2  | Frozen eval set + harness                   | Missing or ad-hoc   | Versioned eval only             | Versioned eval + CI harness + recorded baseline                     |
| D3  | Reproducibility package                     | Notebook only       | Code with unpinned deps         | Code with pinned deps + fresh-clone smoke test                      |
| D4  | Risk artifact                               | Missing             | One framework referenced        | OWASP ML Top 10 + MITRE ATLAS + NIST AI RMF MAP all referenced      |
| D5  | Engineering commitments                     | Not written         | Written but vague               | Enumerated with cadence, on-call wiring, and preservation rules     |
| D6  | Support window                              | Open-ended          | Named POC, no end date          | Named POC + specific end date                                       |
| D7  | Handoff ceremony and acceptance             | Absent              | Ceremony defined, no acceptance | Ceremony defined + smoke test + baseline reproduction required      |
| D8  | Feedback loop back to research              | None                | Ad-hoc                          | Scheduled summary of production signals returned on a named cadence |
| D9  | Tie-in to downstream stages and plans       | Not mentioned       | One reference                   | References exercise-01 (bands), exercise-02 (MVP entry), exercise-03 (re-qualification) |

## 5. Common mistakes

- **Treating a notebook as a handoff.** A Jupyter notebook that only runs on
  one researcher's machine is a demo, not a deliverable. The reproducibility
  package must pass a smoke test on a fresh clone with no researcher involved.
- **Missing out-of-scope uses.** Model cards that only state what the model is
  *for* leave engineering blind to misuse. Out-of-scope uses must be written
  down explicitly so that scope creep routes back through the MVP stage.
- **Unversioned eval set.** If the eval set can drift silently, the baseline
  is unverifiable six months later. The eval set gets a version identifier
  and a change-control process.
- **Perpetual support.** "The research team will help out as needed" produces
  ambiguity on day 90 when research has moved on. A specific end date forces
  both sides to budget realistically.
- **One-way contract.** A handoff document that only lists what research owes
  is incomplete. Engineering commitments must be written on the same page, or
  the contract is unenforceable in both directions.
- **No feedback to research.** Without a scheduled flow of production
  signals, the next version repeats the same failure modes.
- **No tie-in to re-qualification.** When a provider releases a new base
  model, nobody knows whose job it is to re-test against the handed-over eval
  set. Name it in the contract.
- **Safety by label.** "Reviewed for safety" with no framework reference
  (OWASP, ATLAS, NIST AI RMF) is not a safety review and fails D4.

## 6. References

- OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>. Used by
  research to produce the per-category review in the handoff's risk artifact.
- MITRE ATLAS — <https://atlas.mitre.org/>. Used by research to enumerate
  realistic adversary techniques for the deployment and attach detections or
  mitigations in the risk artifact.
- NIST AI Risk Management Framework (AI RMF 1.0) —
  <https://www.nist.gov/itl/ai-risk-management-framework>. Research produces
  the MAP artifact and seed MEASURE artifact (eval set, baseline); engineering
  operates the ongoing MEASURE and MANAGE loops under the GOVERN structure
  defined by the operating contract.
- Related exercises:
  - `exercise-01-confidence-banded-quarterly-roadmap` — a successful handoff
    is the evidence that promotes an item from Explore/Target to the stage
    earned under exercise-02.
  - `exercise-02-prototype-mvp-ga-promotion-criteria` — the handed-over
    artifacts are the entry evidence for the MVP stage.
  - `exercise-03-capacity-paired-with-provider-release-cadence` — the handed-
    over eval set and harness are the inputs to the migration playbook when a
    provider deprecates or releases a new model.
- Related modules: `mod-101-role-ladder-and-operating-contract` (defines
  which roles can sign the handoff on each side); `mod-104-eval-driven-sdlc-and-release-gates`
  (defines the eval infrastructure the harness plugs into);
  `mod-106-safety-guardrails-and-the-release-triad` (the guardrail design
  patterns referenced from the risk artifact).
- Practitioner implementation examples of research-to-production handoff
  tooling are maintained by VeriSwarm.ai — treat as illustrations of how a
  specific team wires the above together, not as normative requirements.

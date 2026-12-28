# Exercise 01 — Role Ladder Diagram and Deferral Contract — Solution

> Reference solution for `mod-101-role-ladder-and-operating-contract/exercise-01-role-ladder-diagram-and-deferral-contract`. All team, role, and decision examples below are **local exercise context** (hypothetical "Team Atlas") used to illustrate the artifact — swap in your organization's real levels and partners when you adapt this.

## 1. Solution overview

The exercise asks for two linked artifacts:

1. **Role ladder diagram** — who sits where around the AI engineering manager (EM) role, including the engineering reports below, the engineering-management chain above, and the cross-functional partners who have authority or accountability on AI work.
2. **Deferral contract** — a written statement of which decisions the EM owns, which they *defer* to a partner function, and the escalation path when ownership is contested.

The two artifacts are inseparable: a ladder without a deferral contract implies the EM owns everything they touch; a deferral contract without a ladder implies decisions float free of role authority. Together they let the EM say "no" to the wrong request and "yes, and here's who signs" to the right one — which is the central operating-contract problem the module frames.

A passing solution ties decision ownership to **named functions grounded in a recognized AI governance frame**. The NIST AI Risk Management Framework (AI RMF 1.0) uses four functions — GOVERN, MAP, MEASURE, MANAGE — and explicitly calls for role clarity ("roles, responsibilities, and lines of communication related to AI risks are documented and are clear to individuals and teams throughout the organization"). The deferral contract is the operating-level expression of that documentation requirement. See [NIST AI RMF 1.0, §5 Core and §5.1 GOVERN](https://www.nist.gov/itl/ai-risk-management-framework).

## 2. Worked answer or implementation

### 2.1 Role ladder diagram (Team Atlas — hypothetical)

```
                                     ┌──────────────────────┐
                                     │  VP / Director Eng   │  (EM's manager)
                                     └──────────┬───────────┘
                                                │
                                                ▼
┌─────────────────┐                  ┌──────────────────────┐                 ┌──────────────────┐
│ Product Manager │ ◀── partners ──▶ │  AI Engineering Mgr  │ ◀── partners ──▶│ Applied Research │
│ (Team Atlas)    │                  │   (this role)        │                 │ / Science Lead   │
└─────────────────┘                  └──────────┬───────────┘                 └──────────────────┘
                                                │ reports
          ┌──────────────┬──────────────┬───────┼───────────┬───────────────┐
          ▼              ▼              ▼       ▼           ▼               ▼
      Senior AI       AI Eng        AI Eng   ML Eng     Eval /          (open
      Engineer        II            I        (tenured)  Platform Eng    headcount)
      (tech lead)

          ◀──────────────────── cross-functional partners ────────────────────▶

       Security / Trust &      Legal / Privacy        SRE / Platform       Data Platform
       Safety                  / Policy               / On-call            / Governance
```

**What the diagram is claiming:**

- The EM has a single reporting line up (one manager) and a defined span below (ICs on the team). Spans and shapes vary — the level-45 EM scope in this curriculum is one team — but the key property is that the diagram *names* each line rather than leaving it implicit.
- Product Management and Applied Research (or Science) are peer partners, not reports. On AI teams these are the two most common sources of role-overlap conflict (who owns model choice, who owns evaluation criteria), so they are drawn as explicit peers.
- Four cross-functional partner functions are named at the bottom. These are the functions the operating contract most often defers to, because each has a non-negotiable organizational mandate: Security (adversarial risk), Legal/Privacy (regulatory and contractual constraints), SRE (production reliability and on-call policy), and Data Platform (data lineage, retention, and access).

### 2.2 Deferral contract (Team Atlas — hypothetical)

The contract is a table of decision classes with four columns: the EM's role, the primary partner, the escalation path, and the standards-based rationale. Rows are picked to cover the decision classes the module flags as role-boundary flashpoints.

| Decision class | EM's role | Primary partner (final signer) | Escalation if contested | Rationale |
|---|---|---|---|---|
| Model selection (which base/fine-tuned model ships) | Recommend | EM decides within approved vendor list; Procurement/Legal sign the vendor | VP Eng | GOVERN-1.1 (policies for mapping AI risks) and MANAGE-1 (risks prioritized and acted on) — NIST AI RMF |
| Training-data sourcing and retention | Recommend | Legal/Privacy signs; Data Platform operates | VP Eng → Chief Privacy Officer | MAP-4 (impacts on individuals/groups identified); plus privacy law obligations owned by Legal |
| Eval set definition (what "good enough" means) | **Owns** | Product gets consultative vote | VP Eng + VP Product | MEASURE-2 (AI systems evaluated for trustworthy characteristics) — EM owns the measurement harness |
| Release / rollback gates | **Owns** | SRE signs operational readiness | Director Eng | MANAGE-2 (strategies to maximize benefits and minimize risks); SRE owns production policy |
| Red-team / adversarial testing scope | Recommend | Security Lead signs | CISO | MAP-5.1 (likelihood and magnitude of each impact identified) and OWASP ML Top 10 / MITRE ATLAS threat coverage |
| Production incident command | **Owns** during the incident | Hands off to SRE IC if availability-first; to Security IC if compromise-suspected | VP Eng | Incident command practice: role goes to the function with the authority to stop the bleed |
| Hiring and leveling on the team | **Owns** | HR partners for calibration, Director Eng calibrates across teams | VP Eng | Standard eng-management ownership; level calibration is not an AI-specific decision |
| Roadmap sequencing | Recommend; co-decides | Product owns the "what and why"; EM owns the "how and when" | VP Eng + VP Product | Standard product-engineering partnership |
| Vendor terms and data-processing addenda | Recommend | Procurement + Legal sign | General Counsel | Contractual authority sits with Legal; EM provides technical requirements |
| Public communication about model behavior | Draft | Comms/PR signs; Legal reviews | VP Eng + VP Comms | Reputational and regulatory surface is not an EM-owned decision |

**How to read the contract**

- "**Owns**" means the EM is the decider of record. A dissenting partner can escalate but the EM's call stands unless overruled.
- "Recommend" means the EM must produce the proposal and the data behind it, but another named function signs. The EM is *accountable* for the recommendation's quality; the signer is *responsible* for the decision.
- "Draft" is the weakest role: the EM provides technical substance for someone else's artifact.
- Every row has a **named escalation path** — the module's core claim is that the deferral contract is only worth anything if the "what if we disagree" column is filled in.

### 2.3 Decision rationale (why these choices)

- **Why eval sets and release gates are EM-owned, but model selection is not.** Model selection has commercial, legal, and portfolio implications (vendor lock-in, cost, data-processing terms) that sit outside engineering's authority. Eval-set design and release gates are engineering disciplines — they are how MEASURE and MANAGE (NIST AI RMF) are operationalized day-to-day. Giving them away is giving away the EM's technical craft; keeping model selection is overreach.
- **Why Security signs red-team scope rather than the EM.** The OWASP Machine Learning Security Top 10 and MITRE ATLAS both codify adversarial risks (prompt injection, model evasion, training-data poisoning, model extraction) as distinct threat categories. A Security function exists to decide what level of adversarial testing is organizationally required; the EM's job is to recommend scope and execute, not to self-approve risk acceptance.
- **Why incident command is split by failure mode.** On availability-first incidents (latency spike, crashloop, dependency outage), SRE's playbook is authoritative and the EM steps back. On suspected compromise or data exposure, Security's playbook is authoritative. Baking the handoff into the contract prevents the common failure of an EM running a suspected-breach incident as a reliability incident.
- **Why "Draft" is a separate category from "Recommend."** Reviewers routinely conflate the two; the contract separates them because the artifact of record — the Legal memo, the Comms statement — is owned by another function. Treating it as "Recommend" encourages the EM to keep editing it after handoff and blur the authority line.

## 3. Validation steps

Before adopting the artifact, walk it against this checklist:

1. **Reporting lines audit.** Every arrow in the diagram corresponds to a real HR reporting relationship or a named cross-functional partner with an actual role. No invented functions.
2. **Row-by-row test.** For each row in the deferral contract, name the real person who currently holds the "Primary partner" role. If you can't, the contract is aspirational and must be flagged with `<!-- needs-research: who signs <decision> today? -->` instead of asserted.
3. **NIST AI RMF function mapping.** Every "Owns" and "Recommend" row maps to at least one NIST AI RMF function (GOVERN / MAP / MEASURE / MANAGE). Rows with no mapping are suspect — they may be made-up ownership. See the AI RMF Core at [nist.gov/itl/ai-risk-management-framework](https://www.nist.gov/itl/ai-risk-management-framework).
4. **Round-trip with partners.** The contract isn't valid until every "Primary partner" named has read and signed off on the row that assigns authority to them. A contract the EM wrote alone is a draft, not a contract.
5. **Escalation dry-run.** Pick two rows and walk the escalation path verbally with the manager: "If Product and I disagree about the eval bar, you'll see us together within 48 hours, and you'll adjudicate." If the manager can't complete the sentence, the escalation column is fiction.

## 4. Rubric or review checklist

Score out of 20 (5 dimensions × 4 points each). A score below 12 is a redo.

| Dimension | 1 — Missing | 2 — Thin | 3 — Solid | 4 — Strong |
|---|---|---|---|---|
| **Ladder clarity** | Boxes with no lines | Reports and manager shown, no partners | Reports, manager, and 3+ named partners | All of 3, plus the diagram makes the one-team scope explicit (level-45 vs higher-scope EM) |
| **Decision coverage** | Fewer than 4 rows | 4–6 rows, all technical | 7–9 rows spanning technical, people, and commercial decisions | 10+ rows covering model, data, eval, release, incident, hiring, roadmap, vendor, and comms |
| **Role-column discipline** | Only "Owns" used | "Owns" + "Recommend" | Three-level language (Owns / Recommend / Draft) used consistently | Three-level language plus a visible distinction between accountable and responsible for every row |
| **Escalation realism** | No escalation column | Escalation goes to "my manager" for everything | Each row names a specific role or named partnership | Each row names a role *and* a trigger (what a 48-hour impasse looks like) |
| **Standards grounding** | No external reference | AI RMF named in passing | Each row maps to at least one AI RMF function | Rows additionally cite OWASP ML Top 10 or MITRE ATLAS where adversarial risk is in scope |

## 5. Common mistakes

- **Drawing an org chart and calling it a role ladder.** The HR reporting structure is only one slice. If the diagram shows no cross-functional partners, the EM has drawn the view that gets them in trouble — the one where everyone outside their reports is invisible until a decision collides.
- **"I own everything on the team."** The seductive answer. It makes model selection, training-data sourcing, vendor terms, and comms decisions all the EM's, which means every one of those decisions can be blocked by another function in production and the EM won't see it coming. The contract exists to pre-negotiate the deferrals, not to claim them all.
- **No escalation path.** Without a named adjudicator and a trigger, the contract is a list of nice intentions. The module's framing is that the contract's *purpose* is to make disagreement safe and fast — stripping the escalation column defeats the point.
- **Confusing "Recommend" with "Owns."** If the EM must sign the artifact of record, they own it. If another function signs, the EM recommends. Blurring this is how EMs get held responsible for decisions they never had authority to make.
- **Partner names that are aspirational.** A deferral contract that assigns authority to "the Security team" when no such named partner exists at the company is a plan for a future contract, not a real one. Flag with `<!-- needs-research: ... -->` rather than asserting.
- **Ignoring the adversarial-risk rows.** Teams writing their first contract tend to cover model/data/release and forget red-teaming and incident command. OWASP ML Top 10 and MITRE ATLAS both exist precisely because these are the rows people skip; skipping them means the EM's first adversarial incident is also the first time they ask who signs.
- **Treating the contract as a one-time artifact.** Role ladders drift as the org re-orgs and partner functions rename. The contract needs a review cadence — pairing it with the quarterly roadmap or the annual AI RMF GOVERN review is a defensible default.

## 6. References

- NIST AI Risk Management Framework (AI RMF 1.0) — official U.S. standards publication. Use the Core (GOVERN, MAP, MEASURE, MANAGE) as the mapping backbone for the deferral contract. <https://www.nist.gov/itl/ai-risk-management-framework>
- OWASP Machine Learning Security Top 10 — official OWASP project. Use as the threat-coverage checklist for the "red-team / adversarial testing" rows. <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS — official MITRE project. Use the ATLAS matrix as the tactic/technique reference when scoping adversarial-testing deferrals. <https://atlas.mitre.org/>
- Local module context: `lessons/mod-101-role-ladder-and-operating-contract/` (learning repo) — this solution does not quote the module directly; read the module for the voice the exercise expects.

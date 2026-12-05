# Conformance checklist — ContextOps 1.0.0

Version: 1.0.0 (2026-12-05). Pairs with `CONFORMANCE.md` 1.0.0. Released with ContextOps 1.0.0 (`RELEASES.md`).

This is the checklist an adopter declares against under `CONFORMANCE.md` §3. Mark every **core** item, and every item of each practice or overlay you declare, `implemented`, `not_implemented` or `not_applicable` (with a one-line reason). Items of a practice or overlay you do not declare are left out. **A declaration is self-reported and not independently verified**, and the claim says so (`CONFORMANCE.md` §4).

**Derivation.** Generated from the BCP 14 requirements in `FRAMEWORK.md` and `agent-authority.md` 1.0.0 (text unchanged from 0.2.0), one item per requirement sentence, in document order. The text of each item is the sentence itself; the cited section governs.

## Core (every adopter)

| ID | Requirement | Source |
|---|---|---|
| C-001 | The delivery team MUST declare the canonical source of every declared Context Asset. | FRAMEWORK §The Spine: Capture → Curate → Supply → Renew |
| C-002 | The adopting organization MUST assign a named Context Owner per asset or domain and declare the accountable owner of every declared Context Asset. | FRAMEWORK §The Spine: Capture → Curate → Supply → Renew |
| C-003 | The Context Owner MUST declare the validity and re-verification rule for every declared Context Asset. | FRAMEWORK §The Spine: Capture → Curate → Supply → Renew |
| C-004 | The delivery team MUST declare the conflict rule for every declared Context Asset. | FRAMEWORK §The Spine: Capture → Curate → Supply → Renew |
| C-005 | The delivery team MUST declare approved consumers of every declared Context Asset. | FRAMEWORK §The Spine: Capture → Curate → Supply → Renew |
| C-006 | The delivery team MUST declare the shape constraint for every declared Context Asset before Supply. | FRAMEWORK §The Spine: Capture → Curate → Supply → Renew |
| C-007 | The delivery team MUST declare downstream consumers dependent on every declared Context Asset. | FRAMEWORK §The Spine: Capture → Curate → Supply → Renew |
| C-008 | **Gate rule:** The adopting organization MUST NOT declare a Named Practice below Maturity Level 2, except as allowed on the Level 1 foundation path. | FRAMEWORK §Maturity Model |
| C-009 | The adopting organization MAY run the Problem Statement Test once on one candidate initiative before Level 2 as part of the foundation path. | FRAMEWORK §Level 1 Foundation Path |
| C-010 | The adopting organization MUST complete the five foundation steps before entering Level 2 and starting Capture. | FRAMEWORK §Level 1 Foundation Path |
| C-011 | The adopting organization MUST ensure each of the four agent-authority governance responsibilities exists and is owned. | agent-authority §The four responsibilities |
| C-012 | The adopting organization MUST assign every agent a single named accountable human owner role. | agent-authority §A1 — Accountability |
| C-013 | The agent owner MUST record each agent, its owner, purpose and Autonomy Tier at creation. | agent-authority §A1 — Accountability |
| C-014 | The agent owner MUST assign an Autonomy Tier to every agent. | agent-authority §A2 — Autonomy Tier |
| C-015 | The agent owner MUST grant only the minimum Autonomy Tier sufficient for the agent's purpose. | agent-authority §A3 — Least Agency |
| C-016 | The agent owner MUST grant the minimum tool surface sufficient for the agent's purpose. | agent-authority §A3 — Least Agency |
| C-017 | The agent owner MUST make every escalation explicit, owned and time-bound; require re-ownership after expiry. | agent-authority §A3 — Least Agency |
| C-018 | The agent owner MUST review Autonomy Tier and tool surface against the agent's purpose. | agent-authority §A3 — Least Agency |
| C-019 | The agent owner MUST remove unused capability under Least Agency. | agent-authority §A3 — Least Agency |
| C-020 | The agent owner MUST re-review autonomy on a defined cadence. | agent-authority §A3 — Least Agency |
| C-021 | The agent owner MUST govern each agent-connected tool or MCP source as a supply chain with an assigned trust classification. | agent-authority §A4 — Tool Supply Policy |
| C-022 | The agent owner MUST NOT permit consumption of untrusted tool or MCP sources, regardless of capability. | agent-authority §A4 — Tool Supply Policy |

## AMS / Run Overlay

*Declared overlay only.*

| ID | Requirement | Source |
|---|---|---|
| C-023 | The receiving operations team MUST audit Context Asset completeness before operations accepts an AI-enabled service. | FRAMEWORK §AMS / Run Overlay |
| C-024 | The receiving operations team MUST verify named Context Owners before operations accepts the service. | FRAMEWORK §AMS / Run Overlay |
| C-025 | The receiving operations team MUST verify renewal triggers exist before operations accepts the service. | FRAMEWORK §AMS / Run Overlay |
| C-026 | The receiving operations team MUST verify escalation paths survive handover before operations accepts the service. | FRAMEWORK §AMS / Run Overlay |

## Waterfall / Project Overlay

*Declared overlay only.*

| ID | Requirement | Source |
|---|---|---|
| C-027 | The delivery team MUST create a Context Baseline of approved assets, owners and assumptions at requirements sign-off. | FRAMEWORK §Waterfall / Project Overlay |
| C-028 | The delivery team MUST run Context Delta Review before UAT to identify changes since baseline. | FRAMEWORK §Waterfall / Project Overlay |
| C-029 | The delivery team MUST conduct Transition Context Audit before go-live to verify current receiving-team context. | FRAMEWORK §Waterfall / Project Overlay |

## Agile / Product Overlay

*Declared overlay only.*

| ID | Requirement | Source |
|---|---|---|
| C-030 | The delivery team SHOULD identify context source and owner for AI-relevant work in Definition of Ready. | FRAMEWORK §Agile / Product Overlay |
| C-031 | The delivery team SHOULD include required updates to affected Context Assets in Definition of Done. | FRAMEWORK §Agile / Product Overlay |
| C-032 | The delivery team SHOULD include Release Context Audit in release readiness before production promotion. | FRAMEWORK §Agile / Product Overlay |

## Platform / Engineering Overlay

*Declared overlay only.*

| ID | Requirement | Source |
|---|---|---|
| C-033 | The delivery team MUST verify parity at the shape actually served before publishing a platform default. | FRAMEWORK §Platform / Engineering Overlay |
| C-034 | The delivery team MUST name precedence between the platform default, team override and policy repository. | FRAMEWORK §Platform / Engineering Overlay |
| C-035 | The agent MUST NOT silently resolve disagreements between platform context sources. | FRAMEWORK §Platform / Engineering Overlay |
| C-036 | The delivery team MUST name an owner for every published default. | FRAMEWORK §Platform / Engineering Overlay |
| C-037 | The Context Owner MUST assign a re-verification budget to each published default. | FRAMEWORK §Platform / Engineering Overlay |

## Named Practice 1: Problem Statement Test

*Declared practice only.*

| ID | Requirement | Source |
|---|---|---|
| C-038 | The delivery team MUST classify the use case as tame or wicked before any context design begins. | FRAMEWORK §Named Practice 1: Problem Statement Test |

## Named Practice 2: Mental Model Calibration

*Declared practice only.*

| ID | Requirement | Source |
|---|---|---|
| C-039 | The delivery team MUST document the actual mental model each stakeholder type holds about the agent. | FRAMEWORK §Named Practice 2: Mental Model Calibration |
| C-040 | The delivery team MUST gap-analyze stakeholder mental models against the deployed capability. | FRAMEWORK §Named Practice 2: Mental Model Calibration |
| C-041 | The delivery team MUST define enablement required to close each mental-model gap. | FRAMEWORK §Named Practice 2: Mental Model Calibration |

## Named Practice 3: Downstream Task Tracing

*Declared practice only.*

| ID | Requirement | Source |
|---|---|---|
| C-042 | The delivery team MUST map what happens to the agent's output, including who acts on it. | FRAMEWORK §Named Practice 3: Downstream Task Tracing |
| C-043 | The delivery team MUST identify which decision the output drives. | FRAMEWORK §Named Practice 3: Downstream Task Tracing |
| C-044 | The delivery team MUST identify what breaks if the output is wrong. | FRAMEWORK §Named Practice 3: Downstream Task Tracing |

## Named Practice 4: Transition Context Audit

*Declared practice only.*

| ID | Requirement | Source |
|---|---|---|
| C-045 | The receiving operations team MUST verify inventory completeness before any Build-to-Run handover. | FRAMEWORK §Named Practice 4: Transition Context Audit |
| C-046 | The receiving operations team MUST verify explicitly named ownership transfers before handover. | FRAMEWORK §Named Practice 4: Transition Context Audit |
| C-047 | The receiving operations team MUST verify identified renewal triggers before handover. | FRAMEWORK §Named Practice 4: Transition Context Audit |
| C-048 | The receiving operations team MUST verify preserved escalation paths to original builders before handover. | FRAMEWORK §Named Practice 4: Transition Context Audit |

## Named Practice 5: Workflow-First Migration

*Declared practice only.*

| ID | Requirement | Source |
|---|---|---|
| C-049 | The delivery team MUST migrate the workflow with its affordances rather than the tool in tool replacement. | FRAMEWORK §Named Practice 5: Workflow-First Migration |
| C-050 | The delivery team MUST represent every critical affordance as governed context before workflow readiness. | FRAMEWORK §Named Practice 5: Workflow-First Migration |
| C-051 | The delivery team MUST assign an owner to every critical affordance before workflow readiness. | FRAMEWORK §Named Practice 5: Workflow-First Migration |
| C-052 | The delivery team MUST specify a validity rule for every critical affordance before workflow readiness. | FRAMEWORK §Named Practice 5: Workflow-First Migration |
| C-053 | The delivery team MUST specify a downstream consumer for every critical affordance before workflow readiness. | FRAMEWORK §Named Practice 5: Workflow-First Migration |

## Named Practice 6: Context Freshness Scoring

*Declared practice only.*

| ID | Requirement | Source |
|---|---|---|
| C-054 | The Context Owner MUST set and tag every Context Asset in the practice's scope with a volatility-based maximum-age freshness budget. | FRAMEWORK §Named Practice 6: Context Freshness Scoring |
| C-055 | The named Renew role MUST flag assets past their freshness budget in the Context Inventory. | FRAMEWORK §Named Practice 6: Context Freshness Scoring |
| C-056 | The named Renew role MUST flag agents consuming expired assets as operating at risk; supply expired assets only on that basis. | FRAMEWORK §Named Practice 6: Context Freshness Scoring |
| C-057 | The Context Owner MUST have a named human confirm the asset is current at re-verification, not merely a sync job. | FRAMEWORK §Named Practice 6: Context Freshness Scoring |

## Named Practice 7: AI Amplifier Assessment

*Declared practice only.*

| ID | Requirement | Source |
|---|---|---|
| C-058 | The delivery team MUST assess what an agent will amplify in its consuming workflow before granting production access to a Context Asset. | FRAMEWORK §Named Practice 7: AI Amplifier Assessment |
| C-059 | The assessor MUST map the agent's reach. | FRAMEWORK §Named Practice 7: AI Amplifier Assessment |
| C-060 | The assessor MUST inventory workflow strengths and dysfunctions the agent will compound. | FRAMEWORK §Named Practice 7: AI Amplifier Assessment |
| C-061 | The assessor MUST score asymmetry between strengths and dysfunctions. | FRAMEWORK §Named Practice 7: AI Amplifier Assessment |
| C-062 | The adopting organization MUST NOT consider a deployment context ready when dysfunction amplification outweighs strength amplification. | FRAMEWORK §Named Practice 7: AI Amplifier Assessment |
| C-063 | The delivery team MUST remediate underlying dysfunction rather than adding guardrails when dysfunction amplification outweighs strengths. | FRAMEWORK §Named Practice 7: AI Amplifier Assessment |

## Named Practice 8: Scale Parity Check

*Declared practice only.*

| ID | Requirement | Source |
|---|---|---|
| C-064 | The delivery team MUST verify behavior parity at production shape before promoting assets or agents from pilot to production. | FRAMEWORK §Named Practice 8: Scale Parity Check |
| C-065 | The delivery team MUST verify behavior parity before regional or business-unit extension. | FRAMEWORK §Named Practice 8: Scale Parity Check |
| C-066 | The delivery team MUST define a parity baseline of pilot input/output pairs. | FRAMEWORK §Named Practice 8: Scale Parity Check |
| C-067 | The delivery team MUST run the same input/output set under production conditions. | FRAMEWORK §Named Practice 8: Scale Parity Check |
| C-068 | The delivery team MUST classify each divergence as acceptable variance, scope restriction needed, or asset remediation needed. | FRAMEWORK §Named Practice 8: Scale Parity Check |
| C-069 | The adopting organization MAY accept documented parity exceptions signed by the Context Owner. | FRAMEWORK §Named Practice 8: Scale Parity Check |
| C-070 | The delivery team MUST NOT silently accept unexplained divergence in production. | FRAMEWORK §Named Practice 8: Scale Parity Check |

## Named Practice 9: Context Conflict Resolution

*Declared practice only.*

| ID | Requirement | Source |
|---|---|---|
| C-071 | The delivery team MUST name a single canonical system of record or Context Owner for each Context Asset in the practice's scope. | FRAMEWORK §Named Practice 9: Context Conflict Resolution |
| C-072 | The delivery team MUST define source precedence when other sources disagree. | FRAMEWORK §Named Practice 9: Context Conflict Resolution |
| C-073 | The delivery team MUST confirm a source with three independent, non-colluding sources before declaring it canonical, unless the source is a designated System of Record. | FRAMEWORK §Named Practice 9: Context Conflict Resolution |
| C-074 | The delivery team MUST flag an asset as contested, not canonical, when fewer than three sources agree and no designated System of Record covers it. | FRAMEWORK §Named Practice 9: Context Conflict Resolution |
| C-075 | The Context Owner MUST sign off on canonicalization before precedence is locked. | FRAMEWORK §Named Practice 9: Context Conflict Resolution |
| C-076 | One peer reviewer from an adjacent domain MUST sign off on canonicalization before precedence is locked. | FRAMEWORK §Named Practice 9: Context Conflict Resolution |
| C-077 | One downstream consumer MUST sign off on canonicalization before precedence is locked. | FRAMEWORK §Named Practice 9: Context Conflict Resolution |
| C-078 | The delivery team MUST reconcile conflicting sources where possible; otherwise declare the asset ambiguous. | FRAMEWORK §Named Practice 9: Context Conflict Resolution |
| C-079 | The agent MUST surface declared uncertainty rather than silently resolving ambiguous context. | FRAMEWORK §Named Practice 9: Context Conflict Resolution |

## Named Practice 10: Non-Deterministic Triage Protocol

*Declared practice only.*

| ID | Requirement | Source |
|---|---|---|
| C-080 | The named Renew role MUST classify each agent variance into the four Non-Deterministic Triage categories rather than dismissing it. | FRAMEWORK §Named Practice 10: Non-Deterministic Triage Protocol |
| C-081 | The named Renew role MUST fix the contributing Context Asset for content failure. | FRAMEWORK §Named Practice 10: Non-Deterministic Triage Protocol |
| C-082 | The named Renew role MUST fix the agent's instructions for alignment failure. | FRAMEWORK §Named Practice 10: Non-Deterministic Triage Protocol |
| C-083 | The named Renew role MUST log and continue for acceptable variance. | FRAMEWORK §Named Practice 10: Non-Deterministic Triage Protocol |
| C-084 | The named Renew role MUST characterize the output distribution for genuinely non-deterministic same-input variance. | FRAMEWORK §Named Practice 10: Non-Deterministic Triage Protocol |
| C-085 | The named Renew role MUST identify contributing Context Assets for genuinely non-deterministic incidents. | FRAMEWORK §Named Practice 10: Non-Deterministic Triage Protocol |
| C-086 | The named Renew role MUST apply Context Conflict Resolution or Freshness Scoring as first remediation for genuinely non-deterministic incidents. | FRAMEWORK §Named Practice 10: Non-Deterministic Triage Protocol |
| C-087 | The named Renew role MUST maintain a separate Non-Deterministic Incident Register alongside the standard ITSM database. | FRAMEWORK §Named Practice 10: Non-Deterministic Triage Protocol |

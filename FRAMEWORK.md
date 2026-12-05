# ContextOps

**Enterprise AI Context Framework**

> **Version:** 0.2.0 (2026-12-04)
> **Read time:** ~12 minutes
> **License:** Apache 2.0

The key words “MUST”, “MUST NOT”, “REQUIRED”, “SHALL”, “SHALL NOT”, “SHOULD”, “SHOULD NOT”, “RECOMMENDED”, “NOT RECOMMENDED”, “MAY”, and “OPTIONAL” in this document are to be interpreted as described in BCP 14 ([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119), [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)) when, and only when, they appear in all capitals, as shown here.

Only the BCP 14 requirements explicitly marked core or listed under a Named Practice or Delivery Overlay are normative; definitions, stage and role summaries, maturity characteristics, examples, rationale, assessment instruments, notes and other material are informative. See [`CONFORMANCE.md`](CONFORMANCE.md) for applicability and declaration.

---

## What is ContextOps

ContextOps is a vendor-neutral, open-source methodology for enterprise AI context governance. It gives organizations a standardized way to capture, structure, govern, and supply organizational context to AI agents.

Within the wider context-stack, ContextOps is the organizational context governance layer. It answers one question: how does an organization govern the context its AI agents depend on? ContextBoundary governs where that context is allowed to flow. ContextOps and ContextBoundary are the specification layer. contextboundary-gw, Sthala and Griha are reference implementations that apply it.

Context — the policies, runbooks, data dictionaries, role definitions, and escalation paths an agent needs to operate sensibly — is the primary bottleneck in enterprise AI adoption. The tools are capable. The plumbing (MCP, agent frameworks, APIs) is maturing. The methodology layer is missing.

ContextOps fills that gap. It sits on top of ITIL, TOGAF, COBIT, and NIST AI RMF. It does not replace them.

**North Star:** ITIL for AI context.

ContextOps is not the ITIL Service Knowledge Management System (SKMS) or a CMDB extension. ITIL SKMS manages configuration items and service knowledge for deterministic IT systems — systems where inputs produce predictable outputs and failures reproduce. ContextOps manages operational context supply for probabilistic AI agents: token windows, prompt construction, context provenance, freshness, and drift across inference calls. These are different problems requiring different disciplines. ContextOps does not replace SKMS; it governs what flows into the agent that SKMS cannot see.

---

## Why Now

Enterprise AI agent pilots routinely stall before durable production. Not because the models are always wrong, but because the surrounding system is under-specified: unclear success criteria, weak tool and data access, stale evaluation coverage, missing ownership, and no operating loop for context drift. The organizational context, governance, and operating model around the agent are the primary structural cause.

Enterprise AI programs are moving from model selection to operationalization. The hard question is no longer only "which model?" It is: how do we keep agents supplied with current, approved, owned context once they enter real workflows?

AI governance roles are emerging across enterprises. The methodology those roles need is still immature.

Agentic AI initiatives do not fail only from lack of investment. They fail when the organization has no durable method for defining the workflow, governing the context, and operating the agent after launch.

ContextOps is the methodology.

---

## Core Vocabulary

Precise vocabulary is itself a deliverable. Buzzword drift — where "agent," "context," and "automation" mean different things to different stakeholders in the same room — kills shared understanding. Shared understanding is the only foundation an AI operating model can stand on.

**Context Asset** — any structured piece of organizational knowledge an AI agent needs: policies, runbooks, data dictionaries, role definitions, escalation paths.

**Context Inventory** — the catalog of all Context Assets across an organization.

**Context Owner** — the accountable person for a Context Asset. Domain-level responsibility.

**Context Architect** — the role that designs the enterprise's Context Inventory and the operating loop that governs it.

**Context Drift** — divergence between an AI agent's working context and current organizational reality. The primary failure mode in production AI systems.

**Continuous Context Operations (CCO)** — the practice of keeping AI agents continuously aligned with organizational reality. Replaces the traditional Build vs. AMS split for AI workloads, because done is no longer a meaningful state. The Transition Context Audit at Build-to-Run handover is an event inside CCO, not the end of context operations.

**AI-Anchored Vertical** — the correct unit of AI integration: the end-to-end workflow including what happens to the agent's output, not just what the agent does. Replaces the narrower and misleading "AI use case" framing.

**Pilot-to-Production Conversion Rate** — the percentage of AI pilots that reach persistent production deployment within the organization's declared target window; 12 months if none is declared. The primary health metric for an enterprise AI program.

### Abstract Enterprise Taxonomy

Where context originates determines which Spine stage is responsible for governing it. Capture records the tier for every candidate asset. Curate uses the tier to decide ownership, canonical source, conflict handling, consumers, and shape constraint before the asset is supplied to an agent.

| Tier | Examples | ContextOps stage |
|------|----------|-----------------|
| System of Record (SoR) | ERP, CRM, HRIS | Capture |
| Knowledge Corpus | Wikis, runbooks, policy docs | Capture, Curate |
| Telemetry | Logs, metrics, incident history | Renew |
| Cognitive Memory | Agent interaction history, user preferences | Curate, Supply |

---

## The Triad: People · Process · Context

The IT era ran on People · Process · Technology. The AI era requires an upgrade to the third leg.

**People** is not end-users alone. It is the entire corporate ecosystem from CEO to delivery engineer. Every stakeholder in the chain consumes context. Every link is an adoption gate. Context is only as good as the most-disconnected link in the chain.

**Process** is not workflow diagrams. It is vocabulary alignment. When every stakeholder describes the AI elephant differently — CEO sees strategy, CIO sees risk, engineer sees code, end-user sees chat — there is no shared understanding to build on. Shared understanding is the root of every working system and the death of every failed one.

**Context** is the fluid that flows between People and through Process. Policies, runbooks, data, roles, escalation paths. It drifts. It dies in handovers. It lives in heads. Governing it is the primary operational discipline of the AI era.

ContextOps owns the Context leg. It connects People and Process to make Context governable.

---

## The Spine: Capture → Curate → Supply → Renew

The ContextOps operating cycle runs in four stages. Each stage is a practice area with named roles, activities, and outputs. The loop is Continuous Context Operations (CCO): done is not a meaningful state because organizational reality keeps changing.

**Capture** — Extract context from the places where it currently lives: expert heads, legacy documentation, system configurations, process maps. Key activities include confirming the nature of the problem before designing for it (wicked vs. tame), mapping what happens to the agent's output downstream, calibrating the mental models stakeholders hold before design begins, and tagging each candidate asset by taxonomy tier so downstream governance starts from the right source type.

**Curate** — Structure, assign ownership, approve, and version Context Assets. Raw knowledge becomes governable context here. Key activities include building the Context Inventory, assigning Context Owners per domain, reconciling contradictory sources before agents consume them, and defining tolerance bands — standards define guardrails, not exact shapes, because every implementation reflects the builder's judgment even with standards in place. Token optimization — selecting and compressing the highest-signal context before it reaches the agent's context window — is the primary technical discipline of this stage.

A raw item does not become a Context Asset merely because it is stored. The seven core governance fields apply to every asset the adopter declares a Context Asset. The following table states the requirements and the questions they answer.

| Curate output | Question answered | Core requirement |
|---------------|-------------------|------------------|
| Canonical source | Where does truth come from? | The delivery team MUST declare the canonical source of every declared Context Asset. **[core]** |
| Context Owner | Who is accountable for accuracy and currency? | The adopting organization MUST assign a named Context Owner per asset or domain and declare the accountable owner of every declared Context Asset. **[core]** |
| Validity rule | When does this asset expire or require re-verification? | The Context Owner MUST declare the validity and re-verification rule for every declared Context Asset. **[core]** |
| Conflict rule | What happens when sources disagree? | The delivery team MUST declare the conflict rule for every declared Context Asset. **[core]** |
| Consumers | Which agents, roles, or workflows are approved consumers? | The delivery team MUST declare approved consumers of every declared Context Asset. **[core]** |
| Shape constraint | How is it compressed, chunked, or framed before it reaches an agent? | The delivery team MUST declare the shape constraint for every declared Context Asset before Supply. **[core]** |
| Downstream consumers | Who or what depends on this context being right? | The delivery team MUST declare downstream consumers dependent on every declared Context Asset. **[core]** |

The Abstract Enterprise Taxonomy becomes operational in this stage. Systems of Record anchor canonical source decisions. Knowledge Corpus assets require ownership and conflict rules. Telemetry primarily triggers Renew. Cognitive Memory requires the tightest consumer and shape constraints because it changes through use.

**Supply** — Package governed context for approved consuming agents and workflows. The delivery mechanism may be MCP, APIs, retrieval pipelines, or another implementation path; ContextOps governs the context package, provenance, freshness, and declared consumers, not the transport layer or tool permissions. Two gates sit here when the corresponding practices are declared: the Transition Context Audit before Build-to-Run handover and the AI Amplifier Assessment before production access.

**Renew** — Monitor context drift, refresh aging assets, retire obsolete context, and trigger re-Capture when organizational reality changes. This stage is the operating home of CCO and what separates ContextOps from a one-time documentation project. Three practices anchor it: Freshness Scoring (proactive aging signals), Transition Context Audit (handover gate), and Non-Deterministic Triage (operating pattern for incidents in probabilistic systems).

---

## Delivery Model Overlays

ContextOps is delivery-model neutral. It does not replace AMS, Waterfall, Agile, Scrum, SAFe, DevOps, PMBOK, or ITIL. It attaches to them as a context governance overlay.

The Spine does not change:

**Capture → Curate → Supply → Renew**

What changes is where the Spine attaches. Each delivery model loses context in a different place. These are overlay patterns, not additional Named Practices; requirements within a declared overlay apply under that overlay only.

| Delivery mode | ContextOps problem | Primary attachment patterns |
|---------------|-------------------|---------------------------|
| AMS / Run | Context decays after handover; ownership disappears; operations teams rebuild intent from tickets, runbooks, and system scraps. | Transition Context Audit, Context Freshness Scoring, Non-Deterministic Triage Protocol |
| Waterfall / Project | Context is frozen too early; requirements documents become stale before go-live. | Context Baseline, Context Delta Review, Transition Context Audit |
| Agile / Product | Context changes every sprint; decisions live in ceremonies, work-item comments, chats, and people's heads. | Sprint Context Capture, Work-Item Context Hygiene, Release Context Audit |
| Platform / Engineering | Context is embedded in defaults nobody reads; golden paths, reference architectures, and policy modules are consumed at scale and outlive the decisions behind them. | Scale Parity Check, Context Conflict Resolution, Context Freshness Scoring |

### AMS / Run Overlay

*Each of these requirements binds an adopter that declares this overlay (`CONFORMANCE.md` §2).*

In AMS and run-state operations, the main failure is not initial capture. It is decay after handover.

The project team leaves. The operations team inherits tickets, partial runbooks, access paths, and tribal knowledge in fragments. For AI systems, this failure is sharper because agents continue operating on context whose ownership, freshness, and escalation path may no longer be clear.

ContextOps attaches at the Build-to-Run boundary through the Transition Context Audit. Before operations accepts an AI-enabled service:

- The receiving operations team MUST audit Context Asset completeness before operations accepts an AI-enabled service.
- The receiving operations team MUST verify named Context Owners before operations accepts the service.
- The receiving operations team MUST verify renewal triggers exist before operations accepts the service.
- The receiving operations team MUST verify escalation paths survive handover before operations accepts the service.

Once in run state, Context Freshness Scoring and Non-Deterministic Triage Protocol become the main operating practices. This is CCO in practice: operations keeps agents aligned with current organizational reality instead of treating context as a closed project deliverable. The goal is simple: operations should not have to reconstruct organizational intent from incident history.

### Waterfall / Project Overlay

*Each of these requirements binds an adopter that declares this overlay (`CONFORMANCE.md` §2).*

In Waterfall and phase-gate delivery, context fails because it is treated as fixed too early.

Requirements are baselined, design proceeds, delivery takes months, and organizational reality changes while the documents remain formally correct. By go-live, the system may satisfy the approved requirement while missing the current operating context.

ContextOps does not change phase gates. It adds context gates.

- The delivery team MUST create a Context Baseline of approved assets, owners and assumptions at requirements sign-off.
- The delivery team MUST run Context Delta Review before UAT to identify changes since baseline.
- The delivery team MUST conduct Transition Context Audit before go-live to verify current receiving-team context.

The Waterfall problem is not documentation shortage. It is stale documentation with no renewal mechanism.

### Agile / Product Overlay

*Each of these requirements binds an adopter that declares this overlay (`CONFORMANCE.md` §2).*

In Agile and product delivery, context fails because it moves too quickly.

Sprint planning, work-item refinement, reviews, retrospectives, design discussions, and support conversations all create context. Much of it never becomes a governed asset. It remains in tickets, chats, meetings, and team memory.

ContextOps attaches lightly to the sprint rhythm.

- The delivery team SHOULD identify context source and owner for AI-relevant work in Definition of Ready.
- The delivery team SHOULD include required updates to affected Context Assets in Definition of Done.
- The delivery team SHOULD include Release Context Audit in release readiness before production promotion.

The Agile problem is not lack of learning. It is that learning remains local unless it is captured, curated, and supplied back into the operating model.

### Platform / Engineering Overlay

*Each of these requirements binds an adopter that declares this overlay (`CONFORMANCE.md` §2).*

In platform and engineering work, context fails because it is embedded in artifacts nobody treats as context.

Golden paths, reference architectures, service templates, infrastructure modules, policy-as-code repositories, and CI scaffolding all encode organizational decisions. Hundreds of teams consume those decisions as defaults without reading them and without knowing who made them. The context is real, versioned, and consumed at scale, but its authority is implicit and its ownership is usually unnamed.

The failure is not neglect. Platform artifacts decay while they are being heavily used, and adoption masks the decay: the more teams depend on a default, the more expensive it becomes to change, and the longer the decision behind it survives the reasoning that produced it. For AI systems this carries the largest blast radius in the estate. Agents read platform artifacts as ground truth and replicate a stale reference architecture to every team that asks, with no human reading the source.

ContextOps attaches at the point of promotion rather than at a delivery gate. Scale Parity Check, Context Conflict Resolution and Context Freshness Scoring provide the attachment patterns.

- The delivery team MUST verify parity at the shape actually served before publishing a platform default.
- The delivery team MUST name precedence between the platform default, team override and policy repository.
- The agent MUST NOT silently resolve disagreements between platform context sources.
- The delivery team MUST name an owner for every published default.
- The Context Owner MUST assign a re-verification budget to each published default.

Named ownership and re-verification give platform context the same operational visibility as the infrastructure it configures.

The platform problem is not undocumented decisions. It is documented decisions that outlive the reasoning behind them, consumed at scale by teams and agents that never see the reasoning at all.

ContextOps preserves delivery-model autonomy. Teams keep their ceremonies, gates, and tools. ContextOps names the context that must survive them.

---

## Roles

Five roles the framework defines, names, and enables. Each is a viable professional title — something a practitioner would put in their LinkedIn headline. The table describes role accountability, not new headcount or unconditional role requirements. The core named Context Owner assignment is specified under Curate.

| Role | Level | Spine Stages | Primary Accountability |
|------|-------|-------------|----------------------|
| Context Architect | Enterprise | All | Designs the full operating loop |
| Context Owner | Domain | Curate | Accuracy and currency of domain assets |
| Context Curator | Practitioner | Capture, Curate | Hands-on extraction and structuring |
| AI Onboarding Manager | Project | Supply | Every new agent goes live with full context |
| Agent Operations Lead | Operations | Supply, Renew | Production health and drift monitoring |

---

## Maturity Model

Five levels. Used as a gate, not a ladder. Level characteristics are descriptive, not readiness criteria or conformance levels.

| Level | Name | Characteristic |
|-------|------|----------------|
| 1 | Ad hoc | AI used; context supplied per-prompt by individuals |
| 2 | Repeatable | Teams maintain shared prompt libraries; no governance |
| 3 | Defined | Context Owners exist per domain; Context Inventory documented |
| 4 | Managed | Continuous Context Operations in place; drift monitored |
| 5 | Optimizing | Framework metrics drive AI investment decisions |

**Gate rule:** The adopting organization MUST NOT declare a Named Practice below Maturity Level 2, except as allowed on the Level 1 foundation path. **[core]** Below Level 2 the intervention is foundational — shared vocabulary, problem definition, stakeholder alignment. Applying ContextOps to a Level 1 organization adds paperwork to confusion.

### Level 1 Foundation Path

Level 1 organizations are not rejected; they are routed to foundation work before ContextOps is applied. The path is deliberately small, and completion of its five steps is the readiness gate. The sole pre-Level-2 practice exception is below:

1. Establish shared vocabulary for agent, context, owner, workflow, and production.
2. Run the Problem Statement Test on one candidate AI initiative (the foundation-path exception).
3. Name the end-to-end workflow the initiative is meant to change.
4. Identify the first five Context Assets that workflow depends on.
5. Assign temporary Context Owners for those assets.

The adopting organization MAY run the Problem Statement Test once on one candidate initiative before Level 2 as part of the foundation path. **[core]**

The adopting organization MUST complete the five foundation steps before entering Level 2 and starting Capture. **[core]**

Completion is the readiness gate; the level characteristics in the table remain descriptive.

---

## Named Practices

Ten Named Practices, each mapped to a Spine stage and overlaying existing enterprise stacks rather than mandating new tooling. The core maturity gate and declaration rule determine applicability.

**1. Problem Statement Test** *(Capture)*

*Each of these requirements binds an adopter that declares this practice (`CONFORMANCE.md` §2).*
The delivery team MUST classify the use case as tame or wicked before any context design begins.

A tame problem has clear inputs, clear outputs and is repeatable; for a wicked problem requirements change as you work, stakeholders disagree on success, and there is no test for done. Almost every AI initiative is the second type, planned as if it were the first. Explicit classification changes the engagement model. Applying PMBOK-style planning to a wicked problem produces paperwork, not progress.

**2. Mental Model Calibration** *(Capture / early Curate)*

*Each of these requirements binds an adopter that declares this practice (`CONFORMANCE.md` §2).*
- The delivery team MUST document the actual mental model each stakeholder type holds about the agent.
- The delivery team MUST gap-analyze stakeholder mental models against the deployed capability.
- The delivery team MUST define enablement required to close each mental-model gap.

If end-users believe the agent is a search box, designing for agentic composability will not land. The agent will be marginally useful to a user who could have made it materially useful with a different mental model.

**3. Downstream Task Tracing** *(Capture)*

*Each of these requirements binds an adopter that declares this practice (`CONFORMANCE.md` §2).*
- The delivery team MUST map what happens to the agent's output, including who acts on it.
- The delivery team MUST identify which decision the output drives.
- The delivery team MUST identify what breaks if the output is wrong.

Automating a report that still requires a person to read, interpret, and act on it has not removed the bottleneck — it has dressed it up. This trace determines whether the right unit of integration is an agent, a full AI-anchored vertical, or something in between.

**4. Transition Context Audit** *(Supply → Renew boundary)*

*Each of these requirements binds an adopter that declares this practice (`CONFORMANCE.md` §2).*
- The receiving operations team MUST verify inventory completeness before any Build-to-Run handover.
- The receiving operations team MUST verify explicitly named ownership transfers before handover.
- The receiving operations team MUST verify identified renewal triggers before handover.
- The receiving operations team MUST verify preserved escalation paths to original builders before handover.

The AMS scramble — where operations teams land with limited transition knowledge and rebuild from scratch in their own way — is consistent enough across organizations to require a named gate. AI agents inherit this failure pattern without this practice.

**5. Workflow-First Migration** *(Cross-cutting)*

*Each of these requirements binds an adopter that declares this practice (`CONFORMANCE.md` §2).*
- The delivery team MUST migrate the workflow with its affordances rather than the tool in tool replacement.
- The delivery team MUST represent every critical affordance as governed context before workflow readiness.
- The delivery team MUST assign an owner to every critical affordance before workflow readiness.
- The delivery team MUST specify a validity rule for every critical affordance before workflow readiness.
- The delivery team MUST specify a downstream consumer for every critical affordance before workflow readiness.

Tool-for-tool replacement fails because users' workflows are built around the old tool's specific capabilities. Replacing a legacy collaboration platform with a modern suite by mapping features rather than workflows fails not because of the tools but because the workflow affordances were never mapped or preserved. The Two-Cost-Line Diagnostic is the detection mechanism.

**6. Context Freshness Scoring** *(Renew)*

*Each of these requirements binds an adopter that declares this practice (`CONFORMANCE.md` §2).*
- The Context Owner MUST set and tag every Context Asset in the practice's scope with a volatility-based maximum-age freshness budget.
- The named Renew role MUST flag assets past their freshness budget in the Context Inventory.
- The named Renew role MUST flag agents consuming expired assets as operating at risk; supply expired assets only on that basis.
- The Context Owner MUST have a named human confirm the asset is current at re-verification, not merely a sync job.

Budgets vary by volatility: pricing changes weekly, org structure shifts monthly, cultural norms move yearly. Stale context surfaces in agent systems as confident wrong output — fluent, plausible, and indistinguishable from truth until a human catches it. Freshness Scoring is what gives Context Assets the same operational visibility as production infrastructure. An asset without a freshness signal is an asset without monitoring.

**7. AI Amplifier Assessment** *(Supply)*

*Each of these requirements binds an adopter that declares this practice (`CONFORMANCE.md` §2).*
- The delivery team MUST assess what an agent will amplify in its consuming workflow before granting production access to a Context Asset.
- The assessor MUST map the agent's reach.
- The assessor MUST inventory workflow strengths and dysfunctions the agent will compound.
- The assessor MUST score asymmetry between strengths and dysfunctions.
- The adopting organization MUST NOT consider a deployment context ready when dysfunction amplification outweighs strength amplification.
- The delivery team MUST remediate underlying dysfunction rather than adding guardrails when dysfunction amplification outweighs strengths.

AI does not introduce new capabilities — it amplifies existing ones. An agent deployed into a well-run team accelerates a well-run team. The same agent deployed into a team with weak reviews, inconsistent standards, or unstated rule-bending accelerates each of those instead, and the agent cannot tell the difference.

**8. Scale Parity Check** *(Cross-cutting)*

*Each of these requirements binds an adopter that declares this practice (`CONFORMANCE.md` §2).*
- The delivery team MUST verify behavior parity at production shape before promoting assets or agents from pilot to production.
- The delivery team MUST verify behavior parity before regional or business-unit extension.
- The delivery team MUST define a parity baseline of pilot input/output pairs.
- The delivery team MUST run the same input/output set under production conditions.
- The delivery team MUST classify each divergence as acceptable variance, scope restriction needed, or asset remediation needed.
- The adopting organization MAY accept documented parity exceptions signed by the Context Owner.
- The delivery team MUST NOT silently accept unexplained divergence in production.

Pilot success guarantees nothing about production behavior. Data volume, user population breadth, latency profile, regional regulation, and language all change retrieval behavior in ways invisible in pilot.

**9. Context Conflict Resolution** *(Curate)*

*Each of these requirements binds an adopter that declares this practice (`CONFORMANCE.md` §2).*
- The delivery team MUST name a single canonical system of record or Context Owner for each Context Asset in the practice's scope.
- The delivery team MUST define source precedence when other sources disagree.
- The delivery team MUST confirm a source with three independent, non-colluding sources before declaring it canonical, unless the source is a designated System of Record. A System of Record that the Context Owner designates in the asset's canonical-source declaration is canonical by designation.
- The delivery team MUST flag an asset as contested, not canonical, when fewer than three sources agree and no designated System of Record covers it.
- The Context Owner MUST sign off on canonicalization before precedence is locked.
- One peer reviewer from an adjacent domain MUST sign off on canonicalization before precedence is locked.
- One downstream consumer MUST sign off on canonicalization before precedence is locked.

This is not bureaucracy — it is the minimum viable check against a single compromised or outdated source propagating through every agent that consumes it.

Enterprises run on multiple systems of record that do not agree: pricing in the ERP and pricing in the CRM differ by a day, org structure in HR and the team directory differ after every move, policy in the wiki and policy in the legal repo show conflicting recent edits. Agents have no native conflict detection; they consume whichever source retrieval surfaces first and apply it with confidence. The result is non-deterministic output that looks like a model problem and is, on inspection, a data problem.

- The delivery team MUST reconcile conflicting sources where possible; otherwise declare the asset ambiguous.
- The agent MUST surface declared uncertainty rather than silently resolving ambiguous context.

Silent resolution of ambiguous context is the worst available outcome.

**10. Non-Deterministic Triage Protocol** *(Renew)*

*Each of these requirements binds an adopter that declares this practice (`CONFORMANCE.md` §2).*
Standard ITIL incident management assumes determinism: same input produces same output, failures reproduce, root causes are findable. AI agents break this assumption. The four categories are content failure (wrong like a human would be), alignment failure (wrong in a way no human would be), acceptable variance, and genuinely non-deterministic same-input variance. Only the fourth category uses the new workflow.

- The named Renew role MUST classify each agent variance into the four Non-Deterministic Triage categories rather than dismissing it.
- The named Renew role MUST fix the contributing Context Asset for content failure.
- The named Renew role MUST fix the agent's instructions for alignment failure.
- The named Renew role MUST log and continue for acceptable variance.
- The named Renew role MUST characterize the output distribution for genuinely non-deterministic same-input variance.
- The named Renew role MUST identify contributing Context Assets for genuinely non-deterministic incidents.
- The named Renew role MUST apply Context Conflict Resolution or Freshness Scoring as first remediation for genuinely non-deterministic incidents.
- The named Renew role MUST maintain a separate Non-Deterministic Incident Register alongside the standard ITSM database.

The standard ITSM schema mis-handles incidents that cannot be reproduced. The failure mode this protocol prevents is operations teams closing every unexplained agent behavior as "model variance" without classification.

### Spine coverage

| Spine stage | Practices |
|-------------|-----------|
| Capture | Problem Statement Test, Mental Model Calibration, Downstream Task Tracing |
| Curate | Mental Model Calibration, Context Conflict Resolution |
| Supply | Transition Context Audit, AI Amplifier Assessment |
| Renew | Transition Context Audit, Context Freshness Scoring, Non-Deterministic Triage Protocol |
| Cross-cutting | Workflow-First Migration, Scale Parity Check |

---

## What ContextOps is NOT

- Not a SaaS product or tool
- Not tied to any AI vendor or model provider
- Not a replacement for ITIL, TOGAF, COBIT, or NIST AI RMF — it sits on top
- Not applicable below Maturity Level 2, except for the Level 1 foundation-path permission stated in the core maturity gate
- Not a solution to wicked problems — it governs context, it does not define strategy
- Not consulting-as-a-product — though services firms will implement it
- Not responsible for egress policy, runtime placement, MCP implementation, tool permissions, or approval of side effects

ContextOps does not own problem definition, human and political dynamics beyond the context chain, or vendor and tooling decisions. It owns context discipline and the AI operating model. Being explicit about what the framework does not own makes the claim on what it does own credible.

---

## Stakeholder Narratives

Each of the seven roles below sees a different version of the same problem. ContextOps gives them shared vocabulary to describe it.

**CEO** — Projects arrive on the executive's desk pre-framed by tool name before anyone has defined the business outcome. "An AI project." "A Copilot rollout." "An agentic workflow." Nobody asked what the business outcome was. Nobody can describe what success looks like. The strategic frustration is real: massive investment, unclear return, and a workforce that doesn't know how to use what's been deployed. ContextOps gives the CEO a vocabulary to demand outcome-framing before tool-buying.

**CIO** — Governance, audit, risk. The traditional frameworks — ITIL, COBIT — were designed for deterministic systems. AI agents are probabilistic. The CIO faces an "infrastructure of evidence" gap: no way to prove to the board that AI agents are operating on current, approved information. ContextOps gives the CIO an audit-grade structure: named Context Owners, versioned Context Assets, documented renewal triggers, and explicit escalation paths.

**CDO / Chief AI Officer** — Speed to value is the mandate. The bottleneck is not the model — it is the context engineering cycle that restarts from scratch every time a new pilot is proposed. That uncertainty compounds when every team rebuilds context from zero. ContextOps cuts setup time for each new agent by establishing inventory and ownership structures once, not per-project. The CDO becomes the steward of the Context Inventory across the enterprise.

**CFO** — Predictability and cost control. The Two-Cost-Line problem: organizations paying for both legacy and AI systems simultaneously because adoption stalled. ContextOps is the diagnostic and the intervention. Vendor-neutral design also prevents context lock-in — protecting the organization from paying for context engineering twice when models change.

**Enterprise Architect** — Fit without rip-and-replace. ContextOps overlays ITIL, TOGAF, and COBIT. The Context layer maps to existing data architecture concepts. The roles map to existing RACI structures. The spine maps to existing service lifecycle thinking. No new tooling mandated — ServiceNow, Confluence, Jira, GitHub, Power Platform all continue unchanged. The Enterprise Architect uses ContextOps to standardize how context flows through the existing estate, not to introduce a parallel one.

**AMS / Operations Lead** — Continuity when staff turn over and context lives in heads. The Transition Context Audit and the Renew stage practices are designed for AMS reality: high turnover, limited knowledge transfer, tool complexity compounded by process complexity. The "AMS scramble" — landing on an island with insufficient transition knowledge and rebuilding context from scratch in a new way — is consistent enough across organizations to require a named gate. ContextOps gives operations leads a structured handover protocol instead of a scramble.

**L&D Head** — Workforce readiness without external hiring. The five named roles in ContextOps (Architect, Owner, Curator, Onboarding Manager, Operations Lead) are internal career paths, not new headcount requirements. L&D's job is the competency map for each role and the enablement curriculum. ContextOps provides the role definitions. L&D provides the pathway.

---

## Assessment Instruments

The minimal instruments below support adoption. Broader instruments should be added only after field validation.

### Two-Cost-Line Diagnostic

Two questions and a reading for any enterprise running an AI program alongside a legacy system:

1. Is the organization still paying for the legacy system the AI was meant to replace?
2. If yes, has it been more than 12 months since AI deployment began?
**Reading (informative):** If both answers are yes, the migration was tool-for-tool. Context discipline was not established. ContextOps is the intervention.

### Proposed Shared Metrics

| Metric | Definition | Signal |
|--------|------------|--------|
| Pilot-to-Production Conversion Rate | Share of AI pilots reaching persistent production within the organization's declared target window; 12 months if none is declared | Low conversion = weak production pathway |
| Context Freshness Score | Average age of Context Assets actively supplied to production agents | Rising age = drift risk |
| Two-Cost-Line Ratio | Legacy system spend ÷ AI system spend, post-migration | Should converge toward 0 over 24 months |

### Self-Assessment via AI Agent

Point any AI agent (Claude, ChatGPT, Gemini, Copilot, or similar) at [`agent-instructions/README.md`](agent-instructions/README.md). The agent will walk through a maturity assessment, run the Two-Cost-Line Diagnostic, and produce a scored snapshot with recommended starting points.

The ten-question pre-flight culture diagnostic requires field validation before publication.

---

## Connections to the Technical Layer

ContextOps operates at the organizational layer. Technical frameworks — agent memory systems, context-management libraries, agent orchestration tools — operate at the agent or application layer. They are complementary disciplines.

Three operational seams connect any technical framework to ContextOps:

| Technical Operation | ContextOps Stage |
|---------------------|-----------------|
| Acquire / Ingest / Capture / Grow | Capture |
| Refine / Compress / Consolidate | Curate |
| Reflect / Update / Evolve | Renew |

See [`mappings/technical-layer/`](mappings/technical-layer/) for connector documentation. The technical layer is a community-extensible directory; ContextOps itself remains framework-neutral.

---

## Framework Disclosure

ContextOps is itself a project. Its implementation is subject to the same failures it describes.

Apply it selectively. Adapt it to your organizational context. Do not implement it in its entirety. Do not treat it as the cure for prior AI failures. A framework applied dogmatically to a wicked problem adds paperwork to confusion — this is true of ContextOps as much as it is of PMBOK, ITIL, or TOGAF.

Implement one stage, one practice, one role at a time. The maturity gate exists precisely because the framework should not be applied to organizations that are not ready for it.

*"Leave no future operator cursing your name."* That is the ethic this framework is built on. The framework holds itself to the same standard.

---

## Roots

The patterns named in this framework — wicked-problem dynamics, panacea effects, point-vs-platform mistakes, the gap between tool and workflow, vocabulary drift, the new-product factor — are not new. They were documented across enterprise platform adoption waves in the 1980s, 1990s, 2000s, and 2010s, by practitioners, academics, and analysts working in enterprise IT, organizational design, and complexity theory.

The wicked-problem framing originates with Rittel and Webber (1973), who defined wicked problems as those where requirements change as you work, stakeholders disagree on success, and there is no test for done — conditions that describe virtually every enterprise AI initiative. Their work established that applying engineering methods to wicked problems produces documentation, not solutions. ContextOps applies this directly: the Problem Statement Test (Practice 1) exists precisely to catch this misapplication before it costs twelve months of effort.

The contribution of ContextOps is the synthesis of those patterns into a methodology for AI agents specifically — and the insistence that the methodology layer is itself the missing piece of enterprise AI today.

ContextOps sits on top of:
- ITIL 4 (Service Management)
- TOGAF 10 (Enterprise Architecture)
- COBIT 2019 (IT Governance)
- NIST AI RMF 1.0 (Risk Management)

It does not replace any of them.

---

*ContextOps v0.2.0. Feedback welcome via GitHub Issues.*

*Licensed under Apache 2.0.*

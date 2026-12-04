# Agent Authority

**A ContextOps governance module for agentic AI.**

Version: 0.2.0 (2026-12-04) · License: Apache 2.0

The key words “MUST”, “MUST NOT”, “REQUIRED”, “SHALL”, “SHALL NOT”, “SHOULD”, “SHOULD NOT”, “RECOMMENDED”, “NOT RECOMMENDED”, “MAY”, and “OPTIONAL” in this document are to be interpreted as described in BCP 14 ([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119), [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)) when, and only when, they appear in all capitals, as shown here.

Only BCP 14 requirements marked core in the four responsibilities section are normative. Vocabulary, rationale, mappings, examples and changelog are informative.

---

## Why this module exists

The core ContextOps framework governs *context* as an asset. When AI agents act — invoking tools, calling other agents, taking side-effectful steps — a second governance question appears that the base practices do not answer on their own: **who is accountable for what an agent is permitted to do, and how much autonomy it holds.**

This module does not introduce a new framework. It extends existing ContextOps responsibilities to the agent case and maps them to the external standards that emerged through 2026 (OECD, IMDA, OWASP, and the least-agency literature). ContextOps defines the responsibility. Enforcement is a ContextBoundary concern — see `ContextBoundary/agent-authority-enforcement.md`.

Positioning holds to the doctrine: **ContextOps defines governance, ContextBoundary enforces it.** Nothing here specifies runtime mechanism.

ContextBoundary `agent-authority-enforcement.md` 1.0.0 is the software enforcement seam; neither document’s conformance claim implies the other.

---

## Core vocabulary

**Agent Accountability** — a named accountable human role for an agent. Extends the base *Accountability* and *Context Ownership* responsibilities. An agent without an accountable owner is ungoverned and out of policy by definition.

**Autonomy Tier** — A classification of how much an agent may do before a human decision is required. This is the base *Trust Classification* responsibility applied to action rather than to context. Tiers are graduated, from narrate-only through to bounded autonomous action within an approved envelope.

**Least Agency** — the default stance of minimum autonomy and minimum tool surface sufficient for purpose, with explicit, owned, time-bound escalation. Mirrors least-privilege, applied to agent action.

**Tool Supply Policy** — which tool and MCP sources an agent is permitted to consume. Extends the base *Context Supply* and *Consumption Policy* responsibilities. Agent-connected tools are treated as a supply chain, classified by source trust.

---

## The four responsibilities

| # | Responsibility | Extends (base ContextOps) | External anchor |
|---|----------------|---------------------------|-----------------|
| A1 | Named accountable owner | Accountability / Context Ownership | IMDA agent identity; OWASP ASI |
| A2 | Autonomy Tier | Trust Classification | OECD autonomy-level distinction; IMDA graduated autonomy |
| A3 | Least Agency | (new default stance) | Least-agency literature; OWASP ASI |
| A4 | Tool Supply Policy | Context Supply / Consumption Policy | Tool-as-supply-chain-risk literature |

The adopting organization MUST ensure each of the four agent-authority governance responsibilities exists and is owned. **[core]**

The module does not prescribe the mechanism or a new job title — the named subjects denote responsibilities.

### A1 — Accountability

- The adopting organization MUST assign every agent a single named accountable human owner role. **[core]**
- The agent owner MUST record each agent, its owner, purpose and Autonomy Tier at creation. **[core]**

### A2 — Autonomy Tier

The agent owner MUST assign an Autonomy Tier to every agent. **[core]**

### A3 — Least Agency

- The agent owner MUST grant only the minimum Autonomy Tier sufficient for the agent's purpose. **[core]**
- The agent owner MUST grant the minimum tool surface sufficient for the agent's purpose. **[core]**
- The agent owner MUST make every escalation explicit, owned and time-bound; require re-ownership after expiry. **[core]**
- The agent owner MUST review Autonomy Tier and tool surface against the agent's purpose. **[core]**
- The agent owner MUST remove unused capability under Least Agency. **[core]**
- The agent owner MUST re-review autonomy on a defined cadence. **[core]**

TODO(chanakya): strength — confirm that the direct lifecycle imperatives (record at creation, review, remove unused capability and re-review on a defined cadence) are independent agent-authority core requirements rather than informative Spine mappings; retained to avoid removing a stated action.

### A4 — Tool Supply Policy

- The agent owner MUST govern each agent-connected tool or MCP source as a supply chain with an assigned trust classification. **[core]**
- The agent owner MUST NOT permit consumption of untrusted tool or MCP sources, regardless of capability. **[core]**

---

## Where this maps on the Spine

- **Capture** — recording agent, owner, purpose and Autonomy Tier at creation.
- **Curate** — reviewing Autonomy Tier and tool surface against purpose; removing unused capability (Least Agency).
- **Supply** — application of Tool Supply Policy, filtering by source trust.
- **Renew** — re-review of autonomy on a defined cadence, escalation expiry and re-ownership.

---

## What this module is NOT

- Not a runtime control. Discovery gating, invocation gating, and identity-at-invocation live in ContextBoundary.
- Not an agent framework or orchestrator. Orchestration is the Hanumaan vision; this governs what any orchestrator is permitted to do.
- Not a new maturity model. It rides the existing five-level ContextOps maturity scale.
- Not vendor- or model-specific.

---

## Changelog

- **2026-12-04** — v0.2.0 draft. Agent-authority core obligations expressed with BCP 14 keywords and the ContextBoundary 1.0.0 software enforcement seam clarified.
- **2026-07-06** — v0.1 created. Agent-authority governance responsibilities (A1–A4) defined and mapped to base ContextOps responsibilities, the Spine, and external standards (OECD / IMDA / OWASP / least-agency). Authored by Chanakya; registered by Hanuman in `DOCUMENT_MAP.md`, `framework.yaml`, and `llms.txt`.

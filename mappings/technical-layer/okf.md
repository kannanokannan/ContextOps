# Open Knowledge Format (OKF) — Mapping to ContextOps

> **Path in repo:** `/mappings/technical-layer/okf.md`

---

## Source / Origin

Open Knowledge Format, an open specification for knowledge that agents read. Google Cloud published it on 12 June 2026. v0.2 (24 July 2026) added provenance, trust and lifecycle fields. v0.3 (18 November 2026) moved the spec to its own organisation: [github.com/open-knowledge-format/open-knowledge-format](https://github.com/open-knowledge-format/open-knowledge-format). Apache-2.0. This mapping is written against **v0.3, SPEC.md commit `527e81a`**.

## Operating Level

- Application-level. OKF is a file format that producers write and agents read. It records the outcome of human decisions, but it defines none of them.

## Vendor Neutrality

Vendor-neutral by design: Markdown files with YAML frontmatter, no required runtime, model or cloud. The reference tooling is Google Cloud's (Knowledge Catalog, a BigQuery reference agent), and no foundation or standards body governs the spec yet.

## Key Mechanism

- **Bundle.** A directory of Markdown files. Each file is one *concept* (a table, metric, runbook, policy, term). Its path is its identity, and links between files form a graph.
- **Provenance.** `sources` lists what a concept derives from, with optional credibility signals per source (`author`, `usage_count`, `last_modified`).
- **Trust.** `generated {by, at}` records who or what wrote the current content. `verified [{by, at}]` records who confirmed it. A concept is **human-reviewed** only if a `human:` actor verified it *after* its last meaningful change (§5.3). An agent rewrite drops it back down.
- **Lifecycle.** `status` (`draft`, `stable`, `deprecated`), `superseded_by`, and `stale_after`, an absolute date after which the concept must be checked again.
- **Attested Computation.** A sanctioned computation: the agent fills declared parameters only, an executor runs it and returns a receipt, and a deterministic attester gives the verdict.

## ContextOps Spine Mapping

| OKF element | ContextOps |
|---|---|
| A concept | A **Context Asset** |
| A bundle | The governed **Context Inventory** (or a slice of it) supplied to agents |
| `sources[]` (+ `author`) | **Capture**: where the asset came from, its taxonomy tier, its origin owner |
| `generated {by, at}` | **Capture / Curate**: who drafted the current content (a person, a pipeline, or an agent) |
| `verified [{by: human:…, at}]` | **Curate**: the Context Owner's approval |
| `status: draft → stable` | **Curate**: approval gate before supply |
| `index.md` bundle `description`; consumers filter on tier and status | **Supply**: which assets are packaged for which agents |
| `stale_after` | **Renew**: Context Freshness Scoring, expressed as a date |
| `status: deprecated` + `superseded_by` | **Renew**: retire obsolete context without breaking links |
| `log.md` | **Renew**: the change record a Transition Context Audit reads |
| Attested Computation | **Supply**, for calculations that must not be authored by the model |

- **Capture:** partial. OKF records *where* knowledge came from. It does not say what to capture, from whom, or which use case justifies it. Problem Statement Test and Downstream Task Tracing decide that.
- **Curate:** partial. The fields to record ownership and approval exist. Who approves, and against what, is not defined.
- **Supply:** partial. OKF is a supply format. It does not decide which agents may consume which bundle.
- **Renew:** partial. `stale_after` and `deprecated` express the outcome of a renewal decision. OKF does not set the date or trigger the review.

## Organizational Gap

OKF says how to *write down* the answer to each of these. It does not answer any of them:

- **Who owns a concept.** OKF has no owner field. ContextOps assigns a **Context Owner** per domain. Record it as an extension key, for example `x-contextops-owner: "human:<id>"`. OKF v0.3 reserves `x-` for exactly this (§4.1).
- **How long a concept stays fresh.** `stale_after` is an absolute date, and the spec says "Omit `stale_after` when no review date is known. Do not invent one." ContextOps **Context Freshness Scoring** supplies the date: the Context Owner sets a freshness budget by volatility (pricing weekly, org structure monthly, culture yearly), and `stale_after = last human verification + budget`.
- **What counts as verified.** ContextOps already says it: "Re-verification means a named human confirmed the asset is current, not that a sync job ran." OKF v0.3 reaches the same rule: only a `human:` actor gives human-reviewed. A `team:` or `process:` actor gives machine-confirmed only.
- **What may leave the bundle.** OKF has no access control and no sensitivity classification. Its trust tiers are "advisory signals, not access control". That boundary belongs to **ContextBoundary**: classify each concept's content by Egress Tier, and enforce it where the bundle is served, not in the file.
- **Who decides when two concepts disagree.** OKF links are untyped and it has no precedence rule. **Context Conflict Resolution** names the canonical source per asset.

## Connection Pattern

1. **Capture.** Run the Problem Statement Test and Downstream Task Tracing for the workflow. Each Context Asset becomes one concept. Its `sources` name where it came from.
2. **Curate.** Assign a Context Owner (`x-contextops-owner`). New and agent-drafted concepts start as `status: draft`. The owner's review writes a `verified` event with a `human:` actor and moves the concept to `stable`. Context Conflict Resolution decides which of two disagreeing concepts is canonical. The other becomes `deprecated` with `superseded_by`.
3. **Supply.** Supply governed concepts: `stable` and human-reviewed. Agents consuming stale concepts are surfaced as operating at risk, as Context Freshness Scoring requires. Run the AI Amplifier Assessment before an agent gains access. ContextBoundary decides which concepts may cross to which agents and vendors.
4. **Renew.** Context Freshness Scoring sets `stale_after` from the owner's budget. A stale concept is surfaced to its owner for re-verification and is not quietly served. Use `log.md` as the change record for the Transition Context Audit at Build-to-Run handover.
5. **Measure.** The **Context Freshness Score** (average age of Context Assets supplied to production agents) can be read straight from frontmatter: the latest current `verified.at` of each supplied concept.

## Status

Early adopter. The spec is pre-1.0 (v0.3) with breaking changes allowed between minor versions, a Google-originated maintainer, and one named production consumer (Google Cloud Knowledge Catalog). The [Context Stack OKF bundle](https://github.com/kannanokannan/context-stack/tree/main/okf) uses this mapping.

---

*Part of ContextOps v0.1. Licensed under Apache 2.0.*

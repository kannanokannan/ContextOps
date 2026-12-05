# Conformance

Version: 1.0.0 (2026-12-05). Released with ContextOps 1.0.0 (`RELEASES.md`). The checklist is `CONFORMANCE-CHECKLIST.md`.

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY in this document are to be interpreted as described in BCP 14 (RFC 2119, RFC 8174) when, and only when, they appear in all capitals.

## 1. What this document defines

What an adopting organization must do to say it uses ContextOps, and exactly what it may then say. ContextOps is a methodology. Its requirements bind organizations, roles and delivery teams, not software, so **conformance is declared, not tested.**

## 2. Core and declared practices

- **Core.** Every adopter MUST meet the requirements marked *core* in `FRAMEWORK.md` and `agent-authority.md`.
- **Declared practices and overlays.** A requirement inside a Named Practice or a Delivery Overlay binds only an adopter that declares that practice or overlay. An adopter that declares a practice MUST meet all of that practice's requirements. A practice that isn't declared carries no requirement.
- **Maturity gate.** An adopter below Maturity Level 2 MUST NOT declare a Named Practice, except as `FRAMEWORK.md` allows on the Level 1 foundation path.

## 3. The declaration

An adopter that claims ContextOps MUST publish a declaration against `CONFORMANCE-CHECKLIST.md` for the version it claims:

- every core item, and every item of each declared practice or overlay, marked `implemented`, `not_implemented` or `not_applicable`
- a one-line reason for each `not_applicable`
- the practices and overlays declared, and the maturity level the adopter assesses itself at

## 4. The claim

An adopter states its claim in this form, and in no shorter form:

> Declares adoption of ContextOps *V*: core *c*/*C* implemented; practices declared: *list*; self-declared, not independently verified.

- The words *self-declared, not independently verified* MUST appear in the claim.
- The claim MUST link the declaration.
- A claim MUST NOT use "certified", "compliant", "validated", "audited" or "approved".
- A maturity level is a self-assessment, and a claim MUST NOT present it as a rating.

## 5. Relationship to ContextBoundary and to other frameworks

- A ContextOps declaration says nothing about software. A ContextBoundary conformance claim says nothing about organizational practice. A claimant MUST NOT state either as though it implied the other.
- ContextOps sits on top of ITIL, TOGAF, COBIT and NIST AI RMF. A ContextOps declaration is not evidence of conformance to any of them.

## 6. Changes

This document and the checklist are versioned under `context-stack/VERSIONING.md`. Evidence-based assessment is a candidate for 1.x, once a real adoption has validated the acceptance criteria.

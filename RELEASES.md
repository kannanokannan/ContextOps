# Releases

A ContextOps release pins its normative documents by version. A declaration under `CONFORMANCE.md` names a release. Each release is identified by the git tag `vX.Y.Z` on this repository. This file records what each tag contains. Entries are added, never edited.

## 1.0.0 — 2026-12-05

**Normative documents**

| Document | Version |
|---|---|
| `FRAMEWORK.md` | 1.0.0 |
| `agent-authority.md` | 1.0.0 |
| `CONFORMANCE.md` | 1.0.0 |
| `CONFORMANCE-CHECKLIST.md` | 1.0.0 (87 items, 22 core) |
| `framework.yaml` | 1.0.0 (machine form of `FRAMEWORK.md`; the prose governs) |

**No requirement changed from 0.2.0.** This release promotes the 0.2.0 normative pass to a stability promise.

**Conformance is declared, not tested.** An adopter declares against the checklist, and the claim says *self-declared, not independently verified* (`CONFORMANCE.md` §4). The maturity levels are not conformance levels.

**What 1.0 promises** (`context-stack/VERSIONING.md` §2 and §5): within 1.x, nothing that an adopter could declare as implemented stops being sufficient. A breaking change is a 2.0.

**Not in this release:** `distributions/`, `mappings/`, `docs/`, `agent-instructions/`, the README, `DOCUMENT_MAP.md` and the status file. These are informative and not pinned.

**Core 1.0.** This release, together with ContextBoundary, is pinned by the Core 1.0 manifest in `context-stack/core/`.

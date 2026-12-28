# RLT-QTOP-001A — Quantum topology: bounded reciprocal verification

2026-12-28 · **Proposed / NOT_RUN**. Planning only, not an execution registration or acceptance record.

## Intake

- Upstream: https://github.com/formal-math-library/quantum-topology
- Release (2026-12-23): https://www.anthropic.com/research/tools-for-a-golden-library
- Fork: https://github.com/thinkthoughts/quantum-topology
- Pinned baseline: `4934c65b02a1a91fbdcd7ddc4a69bfd1e335ccbf` (fork main matches upstream main at intake).
- Public discussion: https://x.com/Precedent_Vice/status/2137620797174980693
- [RLT-RV](https://github.com/thinkthoughts/rlt-rv) · [Quantum Sister Outreach](https://quantum.sister.now/outreach/)

The upstream README reports 421 landmark entries, 380 fully proved, approximately 77 million Lean lines, and says the exact released copy was not built in one run. Its draft STANDARD.md already includes source mapping, independent definition tests and negative examples. RLT proposes complementary external evidence, not replacement of those controls.

## Proposed bounded target

Catalogue R0002: Dehornoy's braid-group trichotomy. At the pin, `pinnacles/results.csv` maps the entry to `Braid.BraidGroup.sigma_trichotomy` and `library/Check/R0002.lean`, which compares the statement's type with `Braid.BraidGroup.sigma_trichotomy_proved` and prints its axioms. Catalogue reference: Fenn, Greene, Rolfsen, Rourke and Wiest (1998), *Ordering the braid groups*, §4, Dehornoy's theorem (PDF p. 9). The exact source and definition correspondence remain unreviewed. Upstream reports Lean and Mathlib v4.33.1.

## Proposed gates

All gates NOT_RUN; no execution authorized by this roadmap.

| Gate | Evidence obligation |
|---|---|
| G1 Intake | Freeze source, dependency/toolchain pins, check target, hashes, actual import closure and budget. |
| G2 Correspondence | Independently freeze source-derived statement then compare hypotheses, sign conventions, group presentation and conclusion with formal statement. Named reviewer adjudicates discrepancies and explicit exclusions. |
| G3 Kernel replay | Isolated clean scoped build of Check.R0002 and its proof/type comparison; retain logs, exit status and identities. |
| G4 Dependencies | Audit actual transitive axiom/dependency closure of the proof and checked statement; distinguish intentional statement stubs from proof dependencies. Hashes bind identity, not truth. |
| G5 External replay | Export exact proof environment; attempt pinned independent checkers (Nanoda/OxiLean) subject to capability. Unsupported or blocked is not PASS. Disclose independence and limitations. |
| G6 Negative controls | Pre-register exact proof-type mutation, unapproved axiom/sorry dependency, altered pinned input and source-sign/hypothesis mismatch that may still typecheck. Require the appropriate check to detect each registered alteration; preserve unmodified baseline. |
| G7 Acceptance | Separate replay/reviewer, frozen criteria and sealed evidence. Scoped acceptance only; negative controls establish detection of tested faults, not universal sensitivity. |

## Operating constraints

Do not attempt a full library build. Assess sparse/partial checkout, dependency closure, resource caps and cleanup in a preflight before approval; record BLOCKED if budget is exceeded. Follow upstream SECURITY.md and isolate untrusted builds without credentials. Keep default branches unchanged and fault fixtures in a separate work area. CONTRIBUTING.md disallows outside PRs for now and welcomes documented source mismatches with declaration, source/page and separating case. Obtain approval before external issue posting. No upstream activity, verification run, author endorsement or hardware claim is made.

Kernel acceptance, dependency integrity, and semantic correspondence require distinct evidence. This roadmap does not establish any of them.

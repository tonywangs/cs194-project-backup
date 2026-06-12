# [Issue #56] Add a QA harness to validate the curated coding-problem banks

- **Author:** tonywangs
- **State:** closed
- **Created:** 2026-06-10T18:28:19Z
- **Closed:** 2026-06-10T18:35:40Z
- **Labels:** 
- **URL:** https://github.com/StanfordCS194/spr26-Team-19/issues/56

---

## Description

Curated coding problems are hand-authored with Python assertion checks that run in Pyodide. A typo in an assertion (or a problem whose intended solution doesn't actually satisfy its checks) would ship a broken or unsolvable drill, and there's currently no automated way to catch that.

Proposal: a dev-only QA harness that (1) statically audits every curated problem (unique ids, required check fields, reuses the production quality gate) and (2) executes a known-good reference solution for each problem through the real Pyodide grader to prove it's solvable and graded correctly.


## Comments

_(no comments)_

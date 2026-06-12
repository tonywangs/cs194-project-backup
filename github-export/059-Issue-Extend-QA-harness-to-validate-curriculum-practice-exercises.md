# [Issue #59] Extend QA harness to validate curriculum practice exercises

- **Author:** tonywangs
- **State:** closed
- **Created:** 2026-06-10T19:07:32Z
- **Closed:** 2026-06-10T19:23:41Z
- **Labels:** 
- **URL:** https://github.com/StanfordCS194/spr26-Team-19/issues/59

---

## Description

Previously I added a QA harness that audits and Pyodide-solves the 22 curated fallback problems, but it only *counts* the 9 curriculum lesson practice exercises, it never validates them. Those exercises also have hand-authored Python assertion checks, so a typo there could ship an unsolvable or mis-graded lesson drill with no automated coverage.

Proposal: extend the harness to also (1) statically audit each curriculum practice exercise (reusing the same isWeakCodeChallenge gate) and (2) run a known-good reference solution for each through the real Pyodide grader, so the full graded pool (31 problems) is verified, not just the curated 22.


## Comments

_(no comments)_

# [PR #58] Add QA harness for the curated coding-problem banks

- **Author:** tonywangs
- **State:** closed
- **Created:** 2026-06-10T18:35:09Z
- **Closed:** 2026-06-10T18:35:38Z
- **Labels:** 
- **URL:** https://github.com/StanfordCS194/spr26-Team-19/pull/58

---

## Description

Adds a dev-only QA harness that statically audits the curated coding-problem
banks and runs every reference solution through the real Pyodide grader to
prove each problem is solvable and graded correctly.

Test plan:
- npm run build passes
- GET /api/dev/audit-banks returns {"ok":true,...}
- /dev/bank-check shows all rows green ("solvable + graded correctly")

Closes #56 


## Comments

_(no comments)_

## Review comments (inline)

_(none)_

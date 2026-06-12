# [PR #60] Extend QA harness to validate curriculum practice exercises

- **Author:** tonywangs
- **State:** closed
- **Created:** 2026-06-10T19:23:28Z
- **Closed:** 2026-06-10T19:23:40Z
- **Labels:** 
- **URL:** https://github.com/StanfordCS194/spr26-Team-19/pull/60

---

## Description

Extends the QA harness from PR #58 to cover the 9 curriculum practice exercises,
not just the 22 curated fallback problems.

Test plan:
- npm run build passes
- GET /api/dev/audit-banks returns {"ok":true, totalCurated:22, totalCurriculum:9}
  with no issues in either pool
- /dev/bank-check shows all 31 problems green ("solvable + graded correctly")

Closes #59 


## Comments

_(no comments)_

## Review comments (inline)

_(none)_

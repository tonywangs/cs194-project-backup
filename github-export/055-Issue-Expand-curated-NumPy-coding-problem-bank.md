# [Issue #55] Expand curated NumPy coding-problem bank

- **Author:** tonywangs
- **State:** closed
- **Created:** 2026-06-10T18:27:42Z
- **Closed:** 2026-06-10T18:32:11Z
- **Labels:** 
- **URL:** https://github.com/StanfordCS194/spr26-Team-19/issues/55

---

## Description

The curated coding-problem bank is the fallback the Code Lab and placement test use when AI generation is unavailable (no API key, rate limit, or bad response). It currently holds only 6 problems across a narrow set of topics, so learners hitting the fallback see the same few drills repeated and several curriculum topics have no curated coverage.

Proposal: add hand-authored, Pyodide-graded problems across more topics (aggregation, broadcasting, transpose, flatten, reverse, sort, unique, where, concatenate, vstack, linspace, dot product). Each must pass the existing isWeakCodeChallenge anti-shortcut gate so answers can't be hard-coded.


## Comments

_(no comments)_

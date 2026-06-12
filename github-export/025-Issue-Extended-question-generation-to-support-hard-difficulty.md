# [Issue #25] Extended question generation to support "hard" difficulty

- **Author:** calebket
- **State:** closed
- **Created:** 2026-05-01T22:21:10Z
- **Closed:** 2026-05-04T08:43:33Z
- **Labels:** 
- **URL:** https://github.com/StanfordCS194/spr26-Team-19/issues/25

---

## Description

Difficulty = "easy" | "medium" in api/generate-questions/route.ts extended to Difficulty = "easy" | "medium" | "hard"

Replaced "preferEasy" boolean references with "targetDifficulty" of type "Difficulty" and fixed logic wherever necessary.

Start-from-scratch quiz logic was not affected (tested). This change was made to make the "Find My Level" section support hard questions for experienced Numpy users which will be implemented soon...


## Comments

_(no comments)_

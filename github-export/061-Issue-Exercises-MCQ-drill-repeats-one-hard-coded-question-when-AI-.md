# [Issue #61] Exercises MCQ drill repeats one hard-coded question when AI generation is unavailable

- **Author:** tonywangs
- **State:** closed
- **Created:** 2026-06-10T19:50:32Z
- **Closed:** 2026-06-10T19:52:59Z
- **Labels:** 
- **URL:** https://github.com/StanfordCS194/spr26-Team-19/issues/61

---

## Description

The Exercises page MCQ drill calls the AI question generator and, on any failure (no API key, rate limit, malformed response), falls back to a SINGLE hard-coded question — and shows that same question every time. The placement and quiz pages already rotate through multi-question fallback banks; the Exercises drill is the odd one out, so in degraded mode (or with no API key) learners see the identical question repeatedly.

Proposal: add a shared fallback MCQ bank + a deterministic rotation helper, and have the Exercises drill rotate through it (preferring prompts not yet shown), matching the placement/quiz fallbacks.


## Comments

_(no comments)_

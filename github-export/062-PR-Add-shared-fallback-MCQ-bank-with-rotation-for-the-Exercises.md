# [PR #62] Add shared fallback MCQ bank with rotation for the Exercises drill

- **Author:** tonywangs
- **State:** closed
- **Created:** 2026-06-10T19:52:47Z
- **Closed:** 2026-06-10T19:52:58Z
- **Labels:** 
- **URL:** https://github.com/StanfordCS194/spr26-Team-19/pull/62

---

## Description

Fixes the Exercises MCQ drill repeating one hard-coded question when AI generation is unavailable, by adding a shared fallback bank + deterministic rotation (mirroring the placement/quiz fallbacks).

Test plan:
- npm run build passes; no new lint errors
- All 12 fallback questions structurally valid (4 choices, correctIndex 0-3,
  unique prompts)
- With no GROQ_API_KEY, the Exercises MCQ drill now cycles through different
  questions on each "Next" instead of repeating one

Closes #61 


## Comments

_(no comments)_

## Review comments (inline)

_(none)_

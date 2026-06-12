# [PR #21] Fix quiz results recommendation display

- **Author:** RydhamGoyal
- **State:** closed
- **Created:** 2026-04-24T21:08:59Z
- **Closed:** 2026-04-24T23:49:49Z
- **Labels:** 
- **URL:** https://github.com/StanfordCS194/spr26-Team-19/pull/21

---

## Description

## Summary
Fixes the quiz completion UI so the weak-topic recommendation card displays separately from the retake button.

Also adds a fallback topic label for generated questions so the quiz result recommendation logic has a valid topic value.

## Testing
- Checked `quiz/page.tsx` with editor diagnostics; no linter errors were reported for the file.


## Comments

### RydhamGoyal — 2026-04-24T23:47:48Z

@copilot resolve the merge conflicts in this pull request

---

### Copilot — 2026-04-24T23:49:23Z


> @copilot resolve the merge conflicts in this pull request

Resolved. The only conflict was in `web/app/start-from-scratch/quiz/page.tsx` — both branches added a `topic` field to the generated `QuizQuestion` object. I kept main's `topic: payload.topic` (which uses the actual topic from the API response) over our branch's `topic: "generated question"` fallback, since the main branch's version is the more complete fix. Merge commit: b88d6f4.

---


## Review comments (inline)

_(none)_

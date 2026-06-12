# [PR #20] Use learner performance to guide adaptive question generation

- **Author:** RydhamGoyal
- **State:** closed
- **Created:** 2026-04-24T20:51:07Z
- **Closed:** 2026-04-24T23:47:08Z
- **Labels:** 
- **URL:** https://github.com/StanfordCS194/spr26-Team-19/pull/20

---

## Description

## Summary
This update makes generated quiz questions more adaptive by passing learner performance signals into the question-generation API.

The quiz now sends the current topic, weak topic context, and an easy/medium difficulty preference based on projected accuracy. This helps future LLM-generated questions respond to the learner’s progress instead of always requesting easy questions.

## Testing
- Verified the app still falls back to local static questions when LLM generation is unavailable.
- Ran `npm run lint`; existing lint errors remain in unrelated areas (`next/link` usage and random fallback selection).


## Comments

_(no comments)_

## Review comments (inline)

_(none)_

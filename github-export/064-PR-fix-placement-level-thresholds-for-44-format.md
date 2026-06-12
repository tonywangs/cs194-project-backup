# [PR #64] fix placement level thresholds for 4+4 format

- **Author:** RydhamGoyal
- **State:** closed
- **Created:** 2026-06-10T21:32:34Z
- **Closed:** 2026-06-10T21:32:43Z
- **Labels:** 
- **URL:** https://github.com/StanfordCS194/spr26-Team-19/pull/64

---

## Description

The scoring was calibrated for 8 MCQs but we changed to 4 MCQs + 4 code challenges. With only 4 MCQs the adaptive engine rarely generates 2+ hard questions, so almost nobody was reaching Intermediate or Advanced.

Rebalanced the thresholds so code first-try accuracy is the main signal (makes sense since we now have 4 real coding tasks). Lowered the hard-MCQ requirements too since the sample size is smaller.

Tested against a few example answer sets — Beginner/Intermediate/Advanced all reachable now.


## Comments

_(no comments)_

## Review comments (inline)

_(none)_

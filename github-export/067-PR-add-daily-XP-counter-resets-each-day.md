# [PR #67] add daily XP counter (resets each day)

- **Author:** RydhamGoyal
- **State:** closed
- **Created:** 2026-06-10T21:45:51Z
- **Closed:** 2026-06-10T21:45:57Z
- **Labels:** 
- **URL:** https://github.com/StanfordCS194/spr26-Team-19/pull/67

---

## Description

Added todayXP and todayDate fields to XPRecord in xp-store. Each time XP is awarded the daily counter increments; it resets automatically when the date changes so it reflects today's activity only.

Shows up on the dashboard as a small green '+X XP' pill next to the streak badge. Backward compatible — existing records without the field just start from 0.

Nice motivator for coming back daily even if your streak is already going.


## Comments

_(no comments)_

## Review comments (inline)

_(none)_

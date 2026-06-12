# [PR #70] achievement badge system (9 badges, unlock toast, localStorage)

- **Author:** RydhamGoyal
- **State:** closed
- **Created:** 2026-06-10T22:04:17Z
- **Closed:** 2026-06-10T22:08:25Z
- **Labels:** 
- **URL:** https://github.com/StanfordCS194/spr26-Team-19/pull/70

---

## Description

Added lib/achievements.ts — a per-user badge store following the same scoped localStorage pattern as xp-store and numpy-placement-storage.

9 badges: First Strike (first correct MCQ), Code Runner (first code pass), Placed (completed placement), Scholar (first lesson mastered), On Fire (3-day streak), and one badge per XP tier (Bronze through Platinum).

tryAwardBadge(id) returns the Badge only the first time it's earned so callers can show a notification. Wired into find-my-level, exercises, and lesson-practice — each XP-earning event also checks for relevant badges.

New BadgeToast component shows at bottom-left (opposite the XPToast at bottom-right) so both can appear simultaneously without overlap.


## Comments

_(no comments)_

## Review comments (inline)

_(none)_

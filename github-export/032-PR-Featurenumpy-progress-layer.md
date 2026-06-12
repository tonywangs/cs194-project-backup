# [PR #32] Feature/numpy progress layer

- **Author:** RydhamGoyal
- **State:** closed
- **Created:** 2026-05-13T01:15:49Z
- **Closed:** 2026-05-13T02:18:24Z
- **Labels:** 
- **URL:** https://github.com/StanfordCS194/spr26-Team-19/pull/32

---

## Description

**Title:**  
`NumPy path hub, exercise zone (AI MCQ + code), and local progress`

### Summary

Adds an end-to-end **post-placement → practice** flow for NumPy: after **Find my level**, learners land on a **path** page, then can open an **exercise zone** with **AI-generated MCQs**, **structured code tasks** (Pyodide + Monaco, same pattern as the basics quiz), and a **combined accuracy** display backed by **`localStorage`** progress (no account required yet).

### What changed

- **Placement handoff:** `sessionStorage` payload + navigation from **Find my level** to **`/numpy/path`**; home links to the path.
- **Path hub (`/numpy/path`):** shows level, score, weak topics, and links to the exercise zone (with optional `?focus=` from placement).
- **Exercise zone (`/numpy/exercises`):** MCQ drill (`/api/generate-question`), code lab (`/api/generate-code-challenge` → JSON with `starterCode` / `expectedOutputs`), progress ring + attempt counts, fallbacks if APIs fail.
- **Persistence:** `web/lib/numpy-exercise-progress.ts` (versioned `localStorage`); `web/lib/numpy-placement-storage.ts` (session placement). Shapes are suitable to swap for a profile API later.

### How to test

1. Complete **Find my level** → **See my results and path** → **`/numpy/path`**.  
2. Open **Exercise zone** → try **MCQ drill** and **Code lab**; confirm **accuracy** updates and survives refresh.  
3. With **`GROQ_API_KEY`** set, confirm live generation; without it, confirm **fallback** content still works.

---


## Comments

_(no comments)_

## Review comments (inline)

_(none)_

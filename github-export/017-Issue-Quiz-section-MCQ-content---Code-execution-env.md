# [Issue #17] Quiz section: MCQ content -> Code execution env

- **Author:** Aleewdolphin
- **State:** closed
- **Created:** 2026-04-23T03:51:02Z
- **Closed:** 2026-04-23T04:16:33Z
- **Labels:** 
- **URL:** https://github.com/StanfordCS194/spr26-Team-19/issues/17

---

## Description

**Current behavior (start from scratch option)**
- Two question slots in memory: currentQuestion and prefetchedQuestion.
- When the user answers the current one, the app triggers LLM generation in the background (/api/generate-question) and stores that as bufferedQuestion.
- On Next, the prefetched question is shown immediately.
- Then the newly buffered one becomes the next prefetched slot -> Process repeats


Changes to be made:
- MCQ section phase shortened (maybe ~5 questions): 
- Add phase for real code execution challenge (closer to what we want) 


## Comments

### Aleewdolphin — 2026-04-23T04:12:56Z

- Added post-MCQ Pyodide execution stage with NumPy code validation 
- Code score reflects first-try correctness 

---


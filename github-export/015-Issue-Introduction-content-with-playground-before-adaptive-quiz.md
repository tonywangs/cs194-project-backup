# [Issue #15] Introduction content with playground (before adaptive quiz)

- **Author:** Aleewdolphin
- **State:** closed
- **Created:** 2026-04-23T03:10:07Z
- **Closed:** 2026-04-23T03:46:26Z
- **Labels:** 
- **URL:** https://github.com/StanfordCS194/spr26-Team-19/issues/15

---

## Description

**Changes made:**
- Added path selection on home page:
  - `/start-from-scratch`
  - `/find-my-level`
- Implemented start from scratch flow with the requested two-question prefetch pipeline:
  - user answers current question
  - next question is generated in background via API
  - next click shows prefetched question
- Added backend route:
  - `POST /api/generate-question`
  - uses Groq API to generate NumPy MCQ JSON w/ validation of response shape
  - falls back to local question generator if API fails (ex. hits the rate limit since I'm on free plan right now)
- Kept difficulty/log tracking internal (not shown in learner UI though)

**For environment variables (local, do not commit this):**
- sign up for groq account (or another provider, up to you)
- create web/.env.local with
GROQ_API_KEY=your_key_here
GROQ_MODEL=llama-3.1-8b-instant


**Idea for introduction content**
- Base off our education content on the official docs, improving the textbook-style reading to be more visual and interactive: https://numpy.org/doc/stable/user/absolute_beginners.html
- Have visual playground features for things like indexing and shapes 


## Comments

### Aleewdolphin — 2026-04-23T03:55:04Z

Created NumPy fundamentals experience
Interactive visuals:

1D and 2D array indexing/slicing playground with live highlight and pointer updates
custom array builder for 1D (user-entered values render as a live array visual)
sticky “Jump to section” navigation
practice flow is section-by-section with code checks that ask for input, give hint + expected output preview, expected answer reveal

---


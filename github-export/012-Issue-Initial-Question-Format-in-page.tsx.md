# [Issue #12] Initial Question Format in page.tsx

- **Author:** calebket
- **State:** closed
- **Created:** 2026-04-21T17:49:49Z
- **Closed:** 2026-04-23T02:55:55Z
- **Labels:** 
- **URL:** https://github.com/StanfordCS194/spr26-Team-19/issues/12

---

## Description

**_Overview:_**
Added an initial question format/design. Changes tp page.tsx reflect this initial format. Below describes the plan with this format. Run on your local machine to see the changes.

_**Instructions to run on local machine:**_
cd path/to/spr26-Team-19/web
npm install (must have Node.js installed)
npm run dev
navigate to http://localhost:3000

_**Initial Idea:**_
Keep two questions preloaded. As the user answers one question, the second is built by an LLM and given to the user on the next call. While the user answers this question the first question is rebuilt. The app then goes back and forth. This way the LLM runs in the background and not at every 'Next Question' call. We can include a visual that runs after a question is called (ie a character advancing forward) to 'hide' the LLM's runtime. The current page


## Comments

_(no comments)_

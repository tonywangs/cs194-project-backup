# [PR #31] Add NumPy post-placement hub and sessionStorage handoff from Find my level

- **Author:** RydhamGoyal
- **State:** closed
- **Created:** 2026-05-12T19:55:24Z
- **Closed:** 2026-05-13T05:18:50Z
- **Labels:** 
- **URL:** https://github.com/StanfordCS194/spr26-Team-19/pull/31

---

## Description

### Summary

After **Find my level**, learners can open **Your NumPy path** (`/numpy/path`): it shows their **recommended level**, **score**, and **weak topics**, with links to keep practicing (playground, basics quiz, or retake placement). Results are saved in **`sessionStorage`** so it works **without login** until a real profile API exists.

### Technical

- New hub: `web/app/numpy/path/page.tsx` (loads/clears placement; **`Suspense`** for **`useSearchParams`**).
- Storage: `web/lib/numpy-placement-storage.ts` (typed payload + validated read).
- Handoff: `web/app/find-my-level/page.tsx` saves then **`router.push`** to `/numpy/path?level=…`.
- Home link + root **`.gitignore`** for a local-only notes file.

### Quick test

Finish **Find my level** → **See my results and path** → hub shows data → refresh still shows data → **Clear saved placement** → empty state.


## Comments

### RydhamGoyal — 2026-05-13T05:15:09Z

@copilot resolve the merge conflicts in this pull request

---

### Copilot — 2026-05-13T05:18:24Z


> @copilot resolve the merge conflicts in this pull request

Resolved via merge commit `bd6545b` by merging `origin/main` into this branch and fixing all conflict markers in the affected files. No UI behavior was changed as part of this conflict-only resolution, so there is no UI screenshot to share.

> [!WARNING]
>
> <details>
> <summary>Firewall rules blocked me from connecting to one or more addresses (expand for details)</summary>
>
> #### I tried to connect to the following addresses, but was blocked by firewall rules:
>
> - `fonts.googleapis.com`
>   - Triggering command: `/home/REDACTED/work/_temp/ghcca-node/node/bin/node node /home/REDACTED/work/spr26-Team-19/spr26-Team-19/web/node_modules/.bin/next build` (dns block)
>
> If you need me to access, download, or install something from one of these locations, you can either:
>
> - Configure [Actions setup steps](https://gh.io/copilot/actions-setup-steps) to set up my environment, which run before the firewall is enabled
> - Add the appropriate URLs or hosts to the custom allowlist in this repository's [Copilot coding agent settings](https://github.com/StanfordCS194/spr26-Team-19/settings/copilot/coding_agent) (admins only)
>
> </details>



---


## Review comments (inline)

_(none)_

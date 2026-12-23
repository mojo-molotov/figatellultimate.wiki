# Dead ends

## `Suspense` around a small lazy control costs more HTML than the control
- date: 2026-12-23
- tried: page select and pagination menus as lazy components under `Suspense`, server-rendered.
- evidence: `/blog` HTML went from 13.40 to 13.89 kB gzip; React adds its inline reveal script to the page. Drawing the control's look without `Suspense`, then replacing it in the browser: 13.32.
- stale when: React stops inlining that script.

## Shortening a small inline script is not worth it
- date: 2026-12-23
- tried: an inline script cut from 261 to 213 characters, present twice in each page (HTML and RSC payload).
- evidence: about 10 bytes gzip saved on `/docs`, 6 on `/blog`, 20 on `/`.
- consequence: look for whole features or duplicated payload, not for characters.

## One regular expression with a backreference cannot pair code spans safely
- date: 2026-12-23
- tried: a lazy body between two runs of backquotes, the closing run matched by a backreference.
- evidence: CodeQL `js/polynomial-redos`, confirmed by timing: every start tries every end.
- consequence: find the runs, then pair them from the last to the first.

## A shell proxy that shortens command output hides evidence from an agent
- date: 2026-12-23
- evidence: one diff came back as 611 lines out of 15,098, and 190 of 305 diffs of pull requests were cut, without the reader noticing.
- consequence: a review that read a cut diff is not a review. Compare the line count with `--stat`.

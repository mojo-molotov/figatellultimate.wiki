# Measurements

Sizes are gzip, in kB, of a production build of `examples/next`. Compare only figures of one machine and one build mode.

## CI measures the example's pages heavier than a local build
- date: 2026-12-23
- evidence: same commit, `/blog` scripts 243.77 local and 244.44 CI; `/docs` scripts 226.11 and 226.70; `/docs` HTML 13.88 and 14.02.
- consequence: keep about 0.7 of margin on scripts and 0.15 on HTML before trusting a local figure against a budget of the load test.
- redo: `pnpm example:load` locally, then the Load test workflow on the same commit.

## Radix 1.8.2 to 1.8.4 adds about 0.56 of script to every page
- date: 2026-12-23
- evidence: two builds compared module by module.
- stale when: Radix is upgraded again.

## Loading the pagination's menus on demand saves 0.9 of script on the blog's listings
- date: 2026-12-23
- evidence: `/blog` scripts 243.77 before, 242.89 after; `/docs` HTML 13.88 before, 13.29 after, from dropping `Suspense` (see [Dead-ends](Dead-ends)).

## Pairing runs of backquotes in one pass makes long hostile Markdown cheap
- date: 2026-12-23
- evidence: 1,000 runs of growing length left open (503,497 characters) read in 5.3 ms, 2,000 runs in 44.8 ms. The single expression it replaces took over 2 s on input of that kind.
- consequence: on 1,896 Markdown files of the repository, both readings were identical.

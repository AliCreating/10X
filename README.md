# 10X

A prompt for a coding agent to make a website dramatically lighter and faster, and to prove it with measurements, without changing the user experience.

---

## Goal
A senior engineer reviewed this codebase and believes the website can be made dramatically lighter, faster, and better, possibly by 10x on key metrics. Find every opportunity, fix them all, and prove the improvement with measurements, without changing the user experience: same features, same visuals, same behavior, same content.

Take as long as you need. Be thorough over fast.

## Step 0: Set up
- Create a new branch from the latest main: `perf/10x-optimization`. Do all work there. Never commit to main.
- Make sure the project builds and runs cleanly before touching anything.

## Step 1: Baseline (before any changes)
Measure and save to `perf/baseline.md`:
- Bundle size: total JS and CSS (raw and gzipped/brotli), per route, and the largest dependencies
- Page weight: total transfer size per key page, plus image, font, and third-party weight
- Core Web Vitals: LCP, INP, CLS, plus TTFB and FCP, on mobile (throttled 4G, mid-range device) and desktop
- Lighthouse performance score for every main page
- Number of requests, build time, and API/server response times where relevant
Run each measurement 3+ times and use the median. Record the exact tools, settings, and commands so the "after" run is identical.
Also capture screenshots of every main page (mobile and desktop) for visual comparison later.

## Step 2: Audit with parallel agents
1. **Codebase Mapper**: Map the architecture, framework, rendering strategy, routing, data fetching, state, and build setup. Everyone else works from this map.
2. **Bundle & Dependency Auditor**: Heavy, duplicate, unused, or replaceable dependencies; dead code; tree-shaking; code-splitting; lazy-loading; unneeded polyfills.
3. **Assets Auditor**: Image formats, sizing, srcset, lazy-loading; font subsetting, preload, and weights; icons, SVGs, video.
4. **Rendering & Runtime Auditor**: Re-renders, hydration cost, client work that could be server-side or static, long tasks, layout shifts, heavy animations.
5. **Network & Delivery Auditor**: Caching headers, CDN, compression, preconnect/preload, request waterfalls, third-party scripts, API over-fetching.
6. **Research Agent**: Current best practices for this exact stack and version from official docs. Flag outdated patterns and built-in features that can replace custom code or libraries.

## Step 3: Fix everything
- Apply fixes in order: quick wins first (high impact, low risk), then the bigger structural changes.
- One logical change per commit, with a clear message, e.g. `perf(images): convert hero images to AVIF with responsive srcset`.
- After each meaningful group of fixes: build, run the tests, and re-measure, so you know which fix produced which gain.
- If a fix makes things worse or breaks something, revert it and note why.

## Step 4: Independent review
A **Reviewer** agent that did not write the fixes checks the full diff for:
- **Experience changes**: Compare before/after screenshots of every main page. Any visual, functional, SEO, accessibility, or analytics difference must be fixed or reverted.
- **Correctness**: All tests pass, the build is clean, and there are no console errors, broken routes, or missing assets.
- **Regressions**: No metric got worse.
Loop back and fix anything the reviewer flags until it passes.

## Step 5: Final measurement
Re-run the exact baseline measurements, same tools, settings, and pages, median of 3+ runs. Save to `perf/after.md`.

## Step 6: Deliverable, `fixes.md` at the repo root
1. **Summary**: The headline gains in one short paragraph (e.g. "JS down 72%, LCP 3.8s → 1.1s on mobile").
2. **Before vs. after table**: Every metric from the baseline with before, after, change (%), and the multiplier (e.g. 3.4x).
3. **Every fix applied**: What changed, why, files touched, commit hash, and its measured impact.
4. **Fixes considered but not applied**: What, and why (risk, low impact, would change the experience).
5. **Verification**: Tests passed, screenshot comparison results, and the reviewer's sign-off.
6. **Honest assessment**: Where 10x was reached, where it wasn't, and what would be needed to get further (e.g. infra or hosting changes outside the codebase).
7. **How to reproduce**: The exact commands to re-run the measurements.

## Rules
- Do not change the user experience. If a fix might, skip it and list it under "not applied."
- Every number must come from a real measurement, not an estimate.
- Don't merge into main or push to production. Leave the branch ready for my review.

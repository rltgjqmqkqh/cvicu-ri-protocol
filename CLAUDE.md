# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository overview

This repo contains a single self-contained HTML file, `CVICU_RI_Protocol.html`, implementing an interactive calculator/simulator for a CVICU (Cardiovascular ICU) Regular Insulin (RI) continuous IV infusion titration protocol. The UI and all in-app documentation are in Korean. The header explicitly labels it a "테스트용 시뮬레이터" (test/training simulator) — this is a decision-support/training tool that reproduces a clinical protocol, not itself a medical device.

There is no build system, package manager, or dependency graph: `CVICU_RI_Protocol.html` is plain HTML/CSS/vanilla JS in one file with no external dependencies (no CDN scripts, no frameworks).

## Running / testing changes

There are no build, lint, or test commands — nothing to install.

- To try changes, open `CVICU_RI_Protocol.html` directly in a browser (or serve the directory with any static file server, e.g. `python3 -m http.server`).
- There is no automated test suite. Verify protocol-logic changes manually by walking through the UI: run "① Initiation" with a few BSL values spanning each threshold band, then feed sequential BSL values into "② BSL 입력" and confirm the resulting rate, status pill, "다음 BSL check" interval, and history row match the reference tables in the "📋 Protocol 참고표" `<details>` section at the bottom of the page.

## Architecture

Everything lives in one file, split into three parts:

1. **`<style>`** — CSS custom properties define the color system (`--navy`, `--accent`, `--danger`, `--warn`, `--good`), used consistently for result banners (`.result.severe|mild|normal|target|notify|idle`) and status pills (`.pill.idle|run|hypo`).
2. **HTML body** — three main cards: current-status panel (`#statusLabel`, `#rateLabel`, `#prevBSLLabel`, `#nextCheckLabel`), the Initiation input (`#initCard`, shown only while not started), the BSL-check input (`#checkCard`, shown once running), a history table (`#histTable`), and a collapsible reference section reproducing the full protocol as tables (BSL check intervals, initiation thresholds, maintenance titration bands, hypoglycemia handling, resume-after-pause rules). **These reference tables are the source of truth for the protocol** — any change to the JS logic must be mirrored here (and vice versa), since they're meant to stay in sync for clinicians reading the page.
3. **`<script>`** — a small client-side state machine over a single global `state` object:
   ```js
   state = { started, rate, prevBSL, hypo, seq }
   ```
   - `state.hypo` is `null` when not in a hypoglycemia episode, otherwise `{mode, elapsed, consecutiveMid, lastRateBeforeStop, pendingInterval}` tracking an in-progress hypoglycemia management sequence.
   - `doInitiation()` — handles the first BSL entry: BSL < 160 → don't start RI (q4hr monitoring); 160–239 → start at 1 U/hr; ≥240 → start at 2 U/hr.
   - `doCheck()` — the main dispatcher, called on every subsequent BSL entry. It branches on `state.hypo` and `state.started` into three cases:
     - **Case A** (`state.hypo` set): still managing hypoglycemia. BSL < 80 stays severe (RI STOP, q1hr recheck); 80–99 stays mild (STOP, q2hr, escalating to q4hr after 2 consecutive mid-range reads, with a ΔBSL≥80 override forcing a 1hr recheck); BSL ≥ 100 resolves the episode and applies the resume rule from protocol section 5 (elapsed pause ≤2h → resume at the last rate; >2h → re-run Initiation logic against the current BSL).
     - **Case B** (`!state.started`): treated as an Initiation evaluation (delegates to `doInitiation()`).
     - **Case C** (normal running): titrates `state.rate` against BSL bands (100–139: −2 U/hr, 140–179: −1 U/hr, 180–239: maintain (target range), 240–299: +1 U/hr unless trending down vs. `prevBSL`, 300–349: +2 U/hr unless trending down, ≥350: hold rate and flag for physician notify). Any |ΔBSL| ≥ 80 between checks forces the next recheck to 1hr instead of the default 4hr. BSL < 100 transitions into a new hypoglycemia episode (`state.hypo` is set) instead of a titration.
   - `updateStatusPanel()`, `addHistory()`, and `showResult()` are pure UI-rendering helpers driven off `state`; `resetAll()` clears `state` and the DOM back to the initial idle view.

When modifying threshold logic, treat the numeric bands (BSL cutoffs, rate deltas, recheck intervals) as protocol data that must exactly match the reference tables — off-by-one boundary handling (`<` vs `≤`) is clinically meaningful and is already threaded consistently through both the JS conditionals and the printed tables.

# Handoff — *Situational Awareness* Prediction Tracker

**Artifact:** `situational-awareness-tracker.html`
**Created:** 1 August 2026
**Last verification pass:** 1 August 2026
**Owner:** Jack
**Purpose:** A living record of Leopold Aschenbrenner's June 2024 essay *Situational Awareness: The Decade Ahead*, restated in plain English, with each major prediction checked against reality on a dated, recurring basis.

---

## 1. What you are inheriting, and what your job is

This is **not** a summary document. Summaries are written once. This is a **tracker**: its value compounds only if the verification passes keep happening and the record of past verdicts is preserved.

Your job, each time Jack asks for a pass:

1. Re-check the predictions against current sources.
2. Update verdicts where evidence has moved.
3. **Append** the new finding rather than overwriting the old one.
4. Update the date stamp.
5. Tell Jack what changed and — more importantly — what changed *direction*.

A verdict that flipped is the highest-value output of any pass. A pass where nothing moved is still worth recording, because a stable verdict over time is itself evidence.

### The single most important rule

**Never blur the line between what Aschenbrenner said and what we found.** The document's entire value is that separation. If a future reader cannot tell which claims are his and which are ours, the artifact is worthless. This is enforced visually (see §3) and it must be enforced editorially too.

---

## 2. Files

| File | Role |
|---|---|
| `situational-awareness-tracker.html` | The artifact. Self-contained, no build step, no dependencies. Open in any browser. |
| `HANDOFF.md` | This file. Read before touching the HTML. |

The HTML is a single file by deliberate choice: it must still open unmodified in ten years. **Do not** introduce a build step, a framework, npm dependencies, or a CDN-hosted chart library. Google Fonts is loaded via `<link>` but degrades gracefully to system fonts if unavailable.

### Suggested repo layout

```
situational-awareness-tracker/
├─ README.md                 → point at HANDOFF.md; one-paragraph description
├─ HANDOFF.md                → this file, kept current
├─ index.html                → the tracker (rename from situational-awareness-tracker.html)
├─ sources.md                → the source register from §6, maintained as sources are added
├─ passes/
│  ├─ 2026-08-01.md          → what was checked, what changed, what didn't
│  └─ ...                    → one file per verification pass
└─ archive/
   └─ 2026-08-01-index.html  → frozen snapshot of the artifact at each pass
```

Snapshot before every pass. The point of a tracker is being able to see what you believed and when.

---

## 3. Conventions you must preserve

### Colour is semantic, not decorative

| Colour | Token | Meaning |
|---|---|---|
| Blue `#12508F` | `--said` | Aschenbrenner's claim. Faithful paraphrase of the essay. |
| Green `#0E6B57` | `--found` | Verified external finding, dated, sources named. |
| Plum `#8B2F6A` | `--extrap` | A projection — a number nobody has measured. |
| Amber `#8A6512` | `--caution` | Our editorial judgement about a load-bearing assumption. |

Never introduce a fifth semantic colour without updating the key at the top of the page and this table.

### Structure of a check block

Every check follows the same shape. Copy an existing one rather than writing new markup:

```html
<div class="check">
  <div class="check-top">
    <span class="check-label">Check · DD Mon YYYY</span>
    <span class="check-topic">Short name of the prediction</span>
    <span class="verdict v-XXX">Verdict</span>
  </div>
  <div class="check-body">
    <p class="said-line"><span class="lede said">He said</span>…</p>
    <p class="found-line"><span class="lede found">We found</span>…</p>
    <p class="src">Sources: …</p>
  </div>
</div>
```

### Verdict vocabulary — use only these

| Label | Class | Means |
|---|---|---|
| Ahead | `v-ahead` | Reality moved faster or further than he predicted |
| On track | `v-track` | Broadly as predicted |
| Partial | `v-partial` | Right direction, wrong magnitude/mechanism/timing |
| Open | `v-open` | Genuinely undetermined; not yet testable |
| Contradicted | `v-miss` | Evidence points the other way |

Don't invent new labels. If something doesn't fit, it's probably *Partial* plus a sentence explaining why.

### Writing register

- Plain English. Define every acronym at first use in the body, and add it to the glossary.
- No hype in either direction. The document should read the same whether the thesis is winning or losing.
- Quote the essay sparingly and briefly; paraphrase by default.
- Where credible sources disagree, **give the range and name who says what**. Do not average them into a single number. The US–China gap section is the model for this.

---

## 4. The subject, in brief

Aschenbrenner's June 2024 essay (~165pp, five parts, `situational-awareness.ai`) argues:

1. **Part I** — Capability tracks *effective compute* (raw compute × efficiency × "unhobbling"). That quantity has grown ~1 order of magnitude per year. Extrapolating to 2027 gives another GPT-2→GPT-4-sized jump, producing a "drop-in remote worker."
2. **Part II** — Such a system automates AI research, producing an intelligence explosion in under a year.
3. **Part IIIa–d** — This requires a trillion-dollar compute build-out; lab security is inadequate against state actors; superalignment is unsolved; and a US lead is the precondition for a safe transition.
4. **Part IV** — By 2027–28 the US government runs a Manhattan-Project-style AGI programme.
5. **Part V** — "AGI realism": national security matter, America must lead, don't screw it up.

He subsequently launched a hedge fund of the same name built on the thesis. That is context, not disqualification — but it belongs on the page, and it does.

---

## 5. State as of 1 August 2026

Fourteen predictions tracked. Summary:

| Prediction | Verdict |
|---|---|
| Compute growth ~0.5 OOM/yr | Ahead (running ~0.7) |
| Efficiency ~0.5 OOM/yr | On track |
| Data wall gets solved | Partial |
| Capability curve on benchmarks | Ahead |
| Drop-in remote worker by 2027 | Partial |
| Intelligence explosion | Partial |
| Gigawatt cluster in 2026 | On track (cost ~3× his estimate) |
| Power is the binding constraint | Ahead — his best call |
| >20% of US electricity by 2030 | Partial |
| $1T/yr AI investment by 2027 | On track |
| Lab security / espionage | Partial |
| Superalignment solved | Open |
| US keeps a 1–2 year lead | **Contradicted** |
| Government AGI Project by 2027–28 | Partial |

**The pattern to test on future passes:** predictions resting on *capital, physics and industrial supply chains* have held up well; predictions resting on *capability converting into economic and strategic effect* have held up less well. This is a hypothesis with n=14, not a finding. Treat it as falsifiable and look for evidence against it.

---

## 6. Source register

Graded by reliability. **This grading matters** — several benchmark figures currently rest on weak sources and should be upgraded (see §8).

### Tier A — primary / institutional. Prefer these always.

| Source | Used for | URL |
|---|---|---|
| The essay itself | All blue content | `https://situational-awareness.ai/` |
| Epoch AI — trends dashboard | Compute growth, efficiency, cluster scale | `https://epoch.ai/trends` |
| Epoch AI — data insights | Cost trends, revenue trajectories | `https://epoch.ai/data-insights/compute-trend-post-2010` · `https://epoch.ai/data-insights/anthropic-openai-revenue` |
| Epoch AI — scaling analysis | Lead times, 2030 feasibility | `https://epoch.ai/blog/can-ai-scaling-continue-through-2030` · `https://epoch.ai/gradient-updates/compute-scaling-will-slow-down-due-to-increasing-lead-times` |
| METR | Time horizons — the key capability metric | `https://metr.org/time-horizons/` · `https://metr.org/blog/2026-1-29-time-horizon-1-1/` |
| US EIA | Electricity demand and generation | `https://www.eia.gov/pressroom/releases/press582.php` · `https://www.eia.gov/todayinenergy/detail.php?id=67704` |
| EPRI | Data centre share of US electricity | `https://powering-intelligence.epri.com/load-growth.html` |
| White House / DOE | Genesis Mission | `https://www.whitehouse.gov/releases/2026/07/45502/` · `https://www.energy.gov/articles/energy-department-launches-genesis-mission-transform-american-science-and-innovation` |
| US Senate — Banks | Lab espionage inquiry, Apr 2026 | `https://www.banks.senate.gov/news/press-releases/senator-banks-raises-concerns-over-chinese-espionage-targeting-u-s-artificial-intelligence-sector/` |
| Lab model cards | Benchmark scores | Publish direct from each lab's release post |

### Tier B — credible analysis and reporting

| Source | Used for | URL |
|---|---|---|
| Institute for Law & AI | Genesis Mission analysis | `https://law-ai.org/the-genesis-mission-executive-order-what-it-does-and-how-it-shapes-the-future-of-ai-enabled-scientific-research/` |
| Morrison Foerster | Genesis Mission legal read | `https://www.mofo.com/resources/insights/251211-executive-order-establishes-genesis-mission` |
| Lawfare | Export controls counter-argument | `https://www.lawfaremedia.org/article/will-the-new-export-controls-shake-the-foundations-of-the-u.s.-ai-industry` |
| AEI (Fedasiuk) | US–China gap, "weeks" position | `https://www.aei.org/foreign-and-defense-policy/china-has-caught-up-in-frontier-ai/` |
| Brookings | US–China gap, "months" position | `https://www.brookings.edu/articles/competing-ai-strategies-for-the-us-and-china/` |
| SCMP | US–China policy, Anthropic 6–9mo figure | `https://www.scmp.com/news/us/article/3360729/us-hardens-ai-stance-china-anthropic-calls-extending-lead` |
| Dean Ball, *Hyperdimensional* | Research automation | `https://www.hyperdimensional.co/p/on-recursive-self-improvement-part` |
| Nextgov / Defense One | House Intel hearing, Jul 2026 | `https://www.nextgov.com/artificial-intelligence/2026/07/us-ai-labs-are-emerging-target-foreign-spies-experts-warn-congress/414927/` |
| CNBC / CNN / TechCrunch / Forbes | Fund collapse, Jul 2026 | `https://www.cnbc.com/2026/07/31/leopold-aschenbrenner-situational-awareness-fund-fire-sale.html` · `https://www.cnn.com/2026/07/31/business/situational-awareness-explained` |
| arXiv | Data wall, synthetic data, RSI survey | `https://arxiv.org/abs/2508.10975` (BeyondWeb) · `https://arxiv.org/html/2605.17849v1` (SynPro) · `https://arxiv.org/html/2607.07663` (RSI survey) |
| ai2027-tracker | Cross-check on METR trend | `https://ai2027-tracker.com/predictions/metr-doubling/` |

### Tier C — used, but should be replaced

These informed current figures and are **not** solid enough to keep relying on. Replacing them is a standing task.

- Various SEO-optimised benchmark round-up blogs (used for mid-2026 GPQA/HLE/SWE-bench figures). **Replace with lab model cards and official leaderboards.**
- Secondary coverage of the Anthropic Institute June 2026 report. **Replace with the primary report.**
- Aggregator coverage of data-centre capex and cost-per-gigawatt. **Replace with company filings and Epoch's data-centre database.**
- Grokipedia and similar. **Do not cite.**

---

## 7. Update protocol

### Order of operations

1. **Snapshot** the current HTML into `archive/YYYY-MM-DD-index.html`.
2. **Re-verify** the fast-moving items first (§9 watch list).
3. **Update the scorecard table** (`#score`) — this is the summary of record.
4. **Update individual check blocks.** Add a new dated block rather than editing an old one where the finding has genuinely changed; edit in place only for corrections.
5. **Update the date stamp** in the masthead (`.stamp`) and the `Last checked` line.
6. **Write `passes/YYYY-MM-DD.md`** — what you checked, what moved, what didn't, what you couldn't verify.
7. **Update `sources.md`** with any new sources and their tier.

### Suggested cadence

Quarterly is about right. The underlying trends move on 3–6 month timescales; anything faster mostly captures noise. Exception: a discrete event (a major government action, a lab announcement, a flipped verdict) justifies an off-cycle pass.

### When a verdict changes

Say so explicitly and prominently. Include: the old verdict, the new one, the date, and the specific evidence that moved it. Verdict changes are the product; everything else is maintenance.

### When you can't verify something

Say that, and mark it. A check block that says "could not verify as of DATE — the source we used in 2026 is gone" is honest and useful. Silently leaving a stale figure in place is the failure mode to avoid.

---

## 8. Known weaknesses — inherited, please fix

These are real problems with the current version. They are not hidden; they should be worked on.

1. **Tier C sources on benchmarks.** The mid-2026 GPQA/HLE/SWE-bench figures came from aggregator blogs, not model cards. Some scores may be wrong or attributed to the wrong model versions. **Highest-priority fix.**
2. **The n=14 pattern claim** (§5) is a clean story about a small sample. It could be coincidence. Actively look for disconfirming evidence rather than accumulating support.
3. **The "drop-in remote worker" verdict is a judgement call.** METR shows 16–20h at 50% success but 3–4h at 80%. Scored *Partial* on the reasoning that reliability is what "drop-in" means. Reading the 50% figure instead would justify *On track*. Reasonable people differ; if you change it, say why.
4. **The fund section is 48 hours old** as of writing and will move. It may look very different in a quarter — either as a footnote or as a significant event. Do not let it become stale.
5. **The unhobbling term still has no measurement.** This is the essay's central weakness and we have not solved it either. If anyone publishes a rigorous decomposition of post-training gains into compute-equivalents, that is the most important possible update to this document.
6. **Single-source risk on the US–China gap.** The range (weeks to nine months) rests on a handful of analysts with visible institutional positions. Treat all of them as interested parties.
7. **No non-US perspective.** Chinese-language sources, EU policy, and non-Anglophone analysis are absent. This is a real gap in a document about a geopolitical claim.

---

## 9. Watch list — leading indicators

For each, what would move a verdict:

| Indicator | Where | Would change |
|---|---|---|
| METR time horizon at **80%** success | metr.org | Drop-in worker verdict. If 80% horizon reaches ~1 working day, upgrade. |
| Frontier training compute (FLOP) | Epoch AI | Part I. A break below ~0.5 OOM/yr for two cycles would be significant. |
| Share of lab code / research written by AI | Lab disclosures | Part II. Watch specifically for *direction-setting*, not execution volume. |
| Grid interconnection queue times | ERCOT/PJM/MISO | Part IIIa. Shortening queues would loosen his best call. |
| Data centre % of US electricity | EPRI, EIA | The 20% claim. |
| Frontier lab revenue vs capex | Filings (both labs now public) | The financing premise. Revenue behind capex is the fragility. |
| US–China capability gap | NIST CAISI, benchmark leaderboards | Part IIId — currently *Contradicted*; could revert. |
| Any government move toward frontier consolidation | Executive orders, DOE/DOD | Part IV. Genesis Mission scope creep is the thing to watch. |
| Published measurement of post-training gains | arXiv, Epoch | Assumption #2 — the essay's weakest joint. |
| Confirmed weight exfiltration | Reporting, government statements | Part IIIb. Would flip mechanism finding. |

---

## 10. Technical notes on the HTML

- **Single file.** All CSS and JS inline. No build, no dependencies.
- **Charts are hand-rolled SVG**, generated by a small IIFE at the bottom. Three charts:
  - `#hero-chart` — interactive. A slider (`#slope`) drives the projected line and the readout. Geometry helpers `px(year)` / `py(oom)`; axis ceiling is `MAXO = 12`. If you change the slider range, check that the endpoint doesn't clamp.
  - `#gpqa-chart` — static bars. Four bars; adding a fifth requires bumping the `viewBox` height.
  - `#power-chart` — log-scale bars, measured vs projected. The 2026 bar is now *measured* (was projected in the first draft) — this is the pattern to follow when a projected year arrives.
- **Background** is a CSS `repeating-linear-gradient` grid at low opacity — uniform square graph paper with a heavier line every 120px. The first version reproduced semilog plotting paper (log-spaced horizontals); Jack overruled it on 1 Aug 2026 for readability — the uneven line density read as a vertical gradient and competed with the charts. Keep it uniform and subtle.
- **Accessibility floor:** responsive to mobile, visible focus rings, `prefers-reduced-motion` respected, SVGs have `role="img"` and labels. Maintain this.
- **When a projected year becomes measured:** flip the row class from `extrap` to plain in the tables, flip the bar colour in `#power-chart`, and add a check block recording what actually happened. This is the core recurring edit.

---

## 11. Provenance and limits of this handoff

- The blue content is a paraphrase of the essay, written from a reading of it. Verify against the primary text (`situational-awareness.ai`) if precision matters for a given claim.
- The green content was gathered by web search on **1 August 2026**. The author of this document had a training cutoff of end-May 2026, so everything after that date came from search results rather than prior knowledge and carries the usual reliability caveats of search-sourced material.
- The amber content and all verdict labels are editorial judgement by the author of this document. They are arguable. Jack should feel free to overrule any of them, and you should say so when you disagree.
- Nothing in this document should be treated as investment advice. The subject matter is adjacent to markets; the document is not a view on them.

---

## 12. First tasks for whoever picks this up

1. Read the HTML end to end before editing anything.
2. Fix the Tier C benchmark sources (§8.1) — replace with model cards.
3. Pull the primary Anthropic Institute June 2026 report and re-verify the Part II check.
4. Set up `passes/` and `archive/` and snapshot the current state as the 2026-08-01 baseline.
5. Ask Jack what cadence he wants before assuming quarterly.

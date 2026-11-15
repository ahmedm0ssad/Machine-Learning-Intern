# FlyRank ML Internship — Ahmed Mossad's work repo

**Applied Search Intelligence: Google Search Ranking & Discoverability**

This is my workspace for the [FlyRank ML Internship](https://internship.flyrank.ai), built from the
public [starter repo](https://github.com/flyrank-bih/flyrank-ml-internship-starter) (*Use this
template*). Everything I do lives here — weekly notebooks, experiments, and the capstone — and this
URL is what I submit on every assignment card.

All work runs on a small **anonymized** slice of real FlyRank search data. No credentials, no
private client data.

---

## Progress

| Week | Card | Deliverable | Status |
|---|---|---|---|
| 1 | **ML-01** — Run the starter | `notebooks/01`, `02` executed + "your turn" cells | ✅ **Done** |
| 1 | **ML-02** — Research question | `work/notebooks/w01_research_question.ipynb` | ✅ **Done** |
| 2 | **ML-03** — ML task framing | `work/notebooks/w02_ml_task_framing.ipynb` | ✅ **Done** |
| 3 | **ML-04** — Data contract | `work/notebooks/w03_data_contract.ipynb` | ✅ **Done** |
| 3 | ML-05 - Leakage check | `work/notebooks/w03_feature_leakage_check.ipynb` | - (archived by FlyRank; optional, capstone rewards it) |
| 4 | **ML-07** - Baseline action score | `work/notebooks/w04_baseline_score.ipynb` | ✅ **Done** |
| 4 | ML-06 - Signal audit (optional sibling) | `work/notebooks/w04_signal_audit.ipynb` | - (optional) |
| 5 | ML-08 — Model | `work/notebooks/w05_model.ipynb` | — |
| 6 | ML-09 — Validation audit | `work/notebooks/w06_validation_audit.ipynb` | — |
| 7 | ML-10 — Action playbook | `work/notebooks/w07_action_playbook.ipynb` | — |
| 8 | ML-11 — Capstone paper | `work/notebooks/capstone.ipynb` + `submission/paper_url.txt` | — |

### What the starter run showed (ML-01, computed live)

The reference pipeline ranks pages for "refresh review" two ways — a hand-written rule and a
learned model — scored on **Precision@50** (of the top 50 pages flagged, how many are actually
declining):

```text
Hand-written rule   Precision@50: 0.240   (~12 of the top 50 right)
Random forest       Precision@50: 0.680   (~34 of the top 50 right)   ~2.8x the rule
```

Two things I found in the "your turn" cells:

1. **Belief test — "old pages are the ones declining": OPPOSITE.** The share of pages trending
   down falls with age: highest in the mid-age tiers (31–180 days) and smallest in the 365+ tier
   (every bucket n ≥ 492). Survivors that reach a year old tend to be the stable ones.
   *Observed / directional — not causal.*
2. **Client-holdout experiment (the caveat cell):** I re-ran the hand-rule-vs-tree comparison with
   a split by `client_id` — the tree trained on half the clients, scored on clients it never saw.
   The gap held out-of-sample (test Precision@20: 0.750 vs 0.500; @50: 0.660 vs 0.620), though a
   depth-2 tree produces tied score blocks, so I state what this run shows rather than claiming
   "the model is always better."

### What ML-02 committed (computed live)

Lane: **Refresh / Content Opportunity Scoring** — rank which pages an editor reviews first,
scored by **Precision@K**. Three numbers from the starter slice that argue for the lane:

1. **54.2%** of pages are declining (`trend_direction == "down"`) — detection is nearly a coin
   flip, so the *ordering* is the hard part.
2. The **top 10% of pages hold 80.5%** of all clicks — miss cost concentrates in a small head,
   which is why top-of-queue precision is the metric.
3. **9,961** visible pages (`impressions_90d >= 500`) are already declining — a ~199-week queue
   at 50 reviews/week, far past any editor's capacity.

Honesty notes carried forward: the starter's `is_declining_label` comes from
`trend_direction`/`trend_pct`, computed on the same window as the features — the capstone moves
the label to a *future* window once the warehouse unlocks (weeks 3+). Those columns are
label-side and never features. Claims stay observed / directional / decision-support; nothing
causal, nothing about "predicting Google."

### What ML-03 committed (computed live)

Lane mapped onto the ML loop: **ranking / scoring**, target = future-window decline (proxy today:
the rule-defined `is_declining_label`, 54.2% base rate, 3,388 undefined rows), metric =
**Precision@50**, unit of analysis = one pseudonymized page at one snapshot (30k rows, `content_id`
unique, 32 clients). Numbers backing "why ML beats a rule":

1. Baselines computable today: random-ordering P@50 = **0.60**; "biggest first" = **0.42** (worse
   than random); starter hand rule = 0.24 vs random forest 0.68 (ML-01, directional).
2. The shipped `position_tier` folds 1,205 `avg_position = 0` no-data rows into `top_3` (their
   declining rate: 0.7%, median 1 impression) — tier table says ranks 1–3 decline least (24.1%),
   respecting the convention flips it to 49.8%: a hand rule inherits the bug.
3. The position signal **interacts with volume**: ranks 1–3 decline at 49.8% across the full slice
   (below base rate) but **73.8%** among visible pages (above their 59.6% base rate) — one
   threshold can't express that. Honesty note: an in-sample both-directions single-signal scan
   tops out at P@50 0.94 — selection bias, stated as a caution, not a claim.

### What ML-04 committed (computed live on the warehouse)

Contract written and **proven with queries** on the real release (`FlyRank/internship-warehouse`,
mid-panel partition `month=2026-03`, 9,841,378 rows): grain holds (zero duplicate page-days),
slice spans 2026-03-01 → 03-31 across 55 clients / 331,437 pages, and GA4 availability filtered
with `IS TRUE` keeps only **413,966** rows (6.4M FALSE + 3.0M NULL — the three-valued flag trap).

- Five features built from March 1–16 only; label = March 17–31 decline (>20% half-over-half),
  frame: 104,443 pages, base rate 37.3%.
- **The leak trap, performed:** ranking by the label-window trend ratio scores **P@50 = 1.00**;
  deleted, honest number kept: rank by first-half impressions = **P@50 = 0.44** (vs 0.37 random).
- Deliberate exclusion: `fact_content_query_90d` — its fixed 90-day window contains the label
  period. Named limitation: unbalanced panel — 27 of 104 clients started tracking in 2026, so
  global windows misread "no tracking yet" as "no traffic"; per-client windows are the fix.

### What ML-07 committed (the Week-5 model has to beat this)

Lane **locked**: Refresh / Content Opportunity Scoring. Baseline built on the 30k starter slice,
labeled with the pipeline's own `is_declining` (base rate 0.542).

- **Two signal checks, both flag-linked, both verdict MIXED:** staleness (behind the refresh
  flags) confirms only in the 91-180d band (61.1% decline vs 51.2% for fresher; deeper buckets
  hold just 174 pages - unconfirmed); volume (behind quick-win) is a **hump**: mid-volume tiers
  decline most (61.5% / 58.6%) while the biggest pages decline least (46.2%). The checks killed
  the naive rank-by-volume sort before it shipped (tested: P@50 = 0.44, below base rate).
- **The rule:** `stale (91-180d) x banded-visible (300-30,000 imp/90d) x impressions_90d`,
  one reason code `stale_but_visible`, actions REFRESH / WATCH / SKIP. Fires on 6,725 of 30,000
  pages (22%); fired pages decline at 0.630 vs 0.542 base.
- **Honest scores:** P@10 0.50, P@20 0.60, **P@50 0.70** (vs 0.54 base; a constant predictor
  scores 0.542 by construction). Top-50 floor: 28k impressions at stake.
- **Skeptic's findings:** all top-10 sit at the 30k ceiling and at the 104-day bulk-update date
  (staleness is coarse - effectively binary); 22 of the top 50 have no word_count, so "stale"
  may be "never measured". Queue: `work/outputs/baseline_action_score.csv` (gitignored,
  regenerated by the notebook); receipt: `work/outputs/baseline_metrics.json` (committed).

---

## First-win notebooks (open in Colab)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahmedm0ssad/Machine-Learning-Intern/blob/main/notebooks/01_first_look_and_discovery.ipynb?flush_cache=true) **Week 1 — Run it, then discover a real truth yourself**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahmedm0ssad/Machine-Learning-Intern/blob/main/notebooks/02_your_first_readable_model.ipynb?flush_cache=true) **Week 2 — The model is just a rule you can read**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahmedm0ssad/Machine-Learning-Intern/blob/main/notebooks/03_working_with_the_full_release.ipynb?flush_cache=true) **Weeks 3+ — the ~79M-row warehouse via DuckDB** (gated: [`FlyRank/internship-warehouse`](https://huggingface.co/datasets/FlyRank/internship-warehouse), instant approval)

## Assignment notebooks

| Week | Notebook | Open |
|---|---|---|
| 1 | `w01_research_question` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahmedm0ssad/Machine-Learning-Intern/blob/main/work/notebooks/w01_research_question.ipynb?flush_cache=true) |
| 2 | `w02_ml_task_framing` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahmedm0ssad/Machine-Learning-Intern/blob/main/work/notebooks/w02_ml_task_framing.ipynb?flush_cache=true) |
| 3 | `w03_data_contract` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahmedm0ssad/Machine-Learning-Intern/blob/main/work/notebooks/w03_data_contract.ipynb?flush_cache=true) |
| 3 | `w03_feature_leakage_check` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahmedm0ssad/Machine-Learning-Intern/blob/main/work/notebooks/w03_feature_leakage_check.ipynb?flush_cache=true) |
| 4 | `w04_signal_audit` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahmedm0ssad/Machine-Learning-Intern/blob/main/work/notebooks/w04_signal_audit.ipynb?flush_cache=true) |
| 4 | `w04_baseline_score` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahmedm0ssad/Machine-Learning-Intern/blob/main/work/notebooks/w04_baseline_score.ipynb?flush_cache=true) |
| 5 | `w05_model` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahmedm0ssad/Machine-Learning-Intern/blob/main/work/notebooks/w05_model.ipynb?flush_cache=true) |
| 6 | `w06_validation_audit` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahmedm0ssad/Machine-Learning-Intern/blob/main/work/notebooks/w06_validation_audit.ipynb?flush_cache=true) |
| 7 | `w07_action_playbook` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahmedm0ssad/Machine-Learning-Intern/blob/main/work/notebooks/w07_action_playbook.ipynb?flush_cache=true) |
| 8 | `capstone` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahmedm0ssad/Machine-Learning-Intern/blob/main/work/notebooks/capstone.ipynb?flush_cache=true) |

---

## Run it locally

```bash
git clone https://github.com/ahmedm0ssad/Machine-Learning-Intern.git
cd Machine-Learning-Intern
pip install -r requirements.txt
python scripts/run_all.py
```

For running notebooks top-to-bottom locally (Windows note: `scripts/run_all.py` prints a Unicode
arrow — set UTF-8 mode first so the console can encode it):

```bash
pip install nbconvert ipykernel

# PowerShell / Windows
$env:PYTHONUTF8 = '1'
jupyter nbconvert --to notebook --execute --inplace notebooks/01_first_look_and_discovery.ipynb
jupyter nbconvert --to notebook --execute --inplace notebooks/02_your_first_readable_model.ipynb
```

On Colab none of this is needed — open a badge and *Runtime → Run all*.

---

## Repo map

| Path | What it is |
|---|---|
| `notebooks/` | Week 1–2 first-win notebooks (Colab-ready). |
| `scripts/01–05` + `run_all.py` | The reference pipeline: prepare → baseline → train → evaluate → PDF. Read and copy from it; never edit it. |
| `data/raw/content_refresh_anonymized.csv` | Anonymized starter dataset (~30k pages × 44 cols). Column reference: [`docs/data-dictionary.md`](docs/data-dictionary.md). |
| `outputs/` | Pipeline products (`model_report.md`, ranked queue, charts) — the target shape for my own reports. |
| `work/` | **My space.** Every assignment and the capstone live here. |
| `docs/` | Setup/guides, the lane guide, and the core data docs. |

Data gotchas I keep in mind (full list in the
[dataset guide](docs/ml-intern-dataset-and-lane-guide.md)): rate columns are ×100 percentages
(`ctr = 0.76` means 0.76%), `avg_position = 0` means *no data*, `scroll_rate`/`ai_traffic_pct` can
exceed 100 legitimately, and `trend_pct`/`trend_direction` are the label side — never features.

---

## Data safety

- Only the small anonymized CSV ships here — no client names, domains, URLs, titles, or keywords.
- **Never** add raw private client data to this repo. Don't paste client data into third-party AI
  tools.
- Every result framed as **observed / measured / directional / decision-support** — never
  "I predicted Google's algorithm."
- `.gitignore` blocks datasets by default; CI fails any commit that contains one.

---

## How submission works

One repo, the whole internship: do the work → commit it here → submit **this repo URL** on the
card. At the end, the capstone paper deploys and its URL goes in `submission/paper_url.txt` —
same repo submitted at every step.

---

*Starter repo by FlyRank (track leads: Mirza Ašćerić — ML, Hole — data engineering). Code under
MIT (see `LICENSE`); data under `DATA_USE.md`. Intern work above is mine — usual disclaimers:
cohorts of one, numbers computed live, opinions observed not proved.*

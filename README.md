# Can You Trust Personalized Odds?

**Visual Calibration Analysis of Patent-Prosecution Predictors**

DS-GA 3001 Visualization for Machine Learning (NYU Center for Data Science, Fall 2026)

Team 9 · Wynnian Yang, Crissy Chen, Nancy Hu

[Interactive dashboard](https://yh6384-design.github.io/team9_vis4ml_submission/interface/) · [Archived run v3](https://github.com/yh6384-design/team9_vis4ml_submission/releases/tag/official-v3) · [Data card](docs/DATA_CARD.md)

## Study

After an applicant responds to a patent rejection, what evidence supports a model's predicted probability of allowance? We study replies followed by a notice of allowance or a non-final or final rejection. The prediction target is whether the next relevant examiner letter is a notice of allowance.

We train paired logistic-regression and boosted-tree models on the same cases. The profile-on variants add examiner identity and decision history available at the reply date. The primary cohort contains 5,020 examiner-confirmed replies. Model fitting uses 2008–2013, group discovery uses 2014 part A, and the fixed groups are re-checked on separate patent families in 2014 part B and on the 2015–2017 test set.

The six linked D3 views connect reliability diagrams, paired model comparisons, and group-level gaps to source references and dated examiner decisions behind individual predictions. The workflow extends Calibrate with fixed-rule temporal re-checks and examiner-history provenance. [Calibrate](https://doi.org/10.1109/TVCG.2022.3209489)

## Main findings

- On the 2015–2017 confirmed-examiner test set of 1,357 replies from 1,071 patent families, adding the examiner profile raised logistic-regression AUROC from **0.700 to 0.765**. The paired change in expected calibration error was **+0.013** with a 95% family-bootstrap interval of **−0.007 to +0.023**.
- Of the five groups flagged in 2014 part A, **Flag 3 for profile-on boosted trees** passed both re-checks. The group contains replies with at least 14 earlier examiner decisions and no recorded §102 rejection. Its signed gap on the final test set was **6.9 percentage points below** the corresponding cohort gap.
- Under the simulated calibration null, the single-score search raised at least one flag in **24 of 50 runs**. In the planted-gap experiment, **61 of 80** medium-group runs at a log-odds shift of magnitude 0.5 recovered a group with Jaccard overlap of at least 0.50. These experiments quantify the behavior of the discovery step before applying the independent re-checks.

A group passes a re-check when it contains at least 100 patent families, its signed gap differs from the same-period cohort gap by at least five percentage points, and the 95% family-bootstrap interval for that difference excludes zero.

## Data and run provenance

| Artifact | Contents |
| --- | --- |
| [Frozen USPTO corpus](https://drive.google.com/drive/folders/1W7inJouZefIcn2Qf47x4sVPwehuXMvXI) | Download `data/profile_corpus_v2.zip`. The archive contains the public patent file-wrapper records used to construct the cohort. It is shared with NYU accounts only (course staff can download it) and is available to others on request. The [data card](docs/DATA_CARD.md) documents the source, construction rules, and variables. |
| [Archived run v3](https://github.com/yh6384-design/team9_vis4ml_submission/releases/tag/official-v3) | `official-v3-outputs.tgz` (release asset): reference outputs for the manuscript, including predictions, model comparisons, group assessments, simulation results, figures, and stage manifests. |
| [Dashboard bundle](interface/data/vml_data.js) | The v3 export used by `interface/index.html`, with predictions, fixed groups, re-check estimates, and case-source references. |
| [COMPAS data](e1_reproduce/data/compas-scores-two-years.csv) | ProPublica's data for the Calibrate reproduction. [Source analysis](https://github.com/propublica/compas-analysis) |

The recorded code revision for v3 is `90d51fe`. The export manifest records Python 3.11.18. Each stage writes a `_run.json` manifest with its revision, run parameters, and input checksums where applicable. [Archived code revision](https://github.com/yh6384-design/team9_vis4ml_submission/tree/90d51fe)

Use this SHA-256 checksum to verify the frozen corpus ZIP.

```text
9f889f13fccd71fd27f24d936e8fba85099b12e1e011c9febe1c311e57392500
```

## Reproduce the analysis

### Set up the recorded code revision

```bash
git clone https://github.com/yh6384-design/team9_vis4ml_submission.git
cd team9_vis4ml_submission
git switch --detach 90d51fe

python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

### Redraw figures from v3 outputs

Download and extract the v3 archive from the release. It unpacks to `2026-11-25_official-v3/`, which contains the stage folders such as `models/`, `metrics/`, and `e3/`.

```bash
curl -LO https://github.com/yh6384-design/team9_vis4ml_submission/releases/download/official-v3/official-v3-outputs.tgz
tar xzf official-v3-outputs.tgz
export VML_OUT="$PWD/2026-11-25_official-v3"
python figures/code/make_figures.py
python e1_reproduce/code/e1_calibrate_repro.py
```

The first command redraws plots from the archived estimates and predictions. The second regenerates the E1 panels using the bundled COMPAS data, scikit-learn's breast cancer dataset, and the archived patent predictions. The preserved PNGs in the archive are the reference for the original rendered figures.

To inspect the dashboard at the recorded revision, copy the archived export into the checkout and open `interface/index.html` in a browser.

```bash
mkdir -p interface/data
cp "$VML_OUT/export/vml_data.js" interface/data/vml_data.js
```

### Rerun from the frozen corpus

Place the corpus ZIP in a sibling directory named `data/`, then run the pipeline in the same environment.

```bash
export VML_CORPUS="$PWD/../data/profile_corpus_v2.zip"
export VML_OUT="$PWD/outputs-rerun"
shasum -a 256 "$VML_CORPUS"
bash run_all.sh
```

The run rebuilds and checks the episode tables, fits the models, computes calibration metrics, evaluates fixed groups and planted gaps, and generates figures and dashboard exports. Check `run_all.log` for the two `identical` episode comparisons and `features/features_summary.json` for `corpus_used: true`. The exports are written to `$VML_OUT/export/` and `interface/data/`. The generated practice interface opens from `interface/index_practice.html`.

An independent rerun matched the final test cohort size and the reported logistic-regression AUROC to the displayed precision. The regenerated candidate rule set and some E3 recovery counts differed from v3. Use the archived predictions, group definitions, and simulation outputs to verify the exact values reported in the manuscript.

## Manuscript figures and tables

Paths below are relative to the v3 output directory unless a repository path is identified.

| Manuscript item | Source and reproduction |
| --- | --- |
| **Figures 1 and 3. Linked interface views** | Open the repository's `interface/index.html` with the v3 bundle. Use the 2015–2017 confirmed cohort and the logistic-regression pair. For Figure 1, select examiner `ex_c9fcabe5f2` and capture Views 1–2. For Figure 3, clear the examiner filter and capture Views 3–4. |
| **Figure 2. Temporal study design** | Rendered in the manuscript's LaTeX source. Study counts come from `cohort/cohort_counts.json` and the confirmed-identity indicators in `features/features.csv`. |
| **Figure 4. COMPAS age-group comparison** | `e1/e1a_compas_reliability.png`, generated by the E1 script. |
| **Table 2. Final-test performance and paired differences** | `metrics/metrics_overall.csv` and `e2/e2_paired.csv`. |
| **Figures 5 and 6. Reliability and gap by year** | `figures/fig_reliability_overall.png` and `figures/fig_by_year.png`, generated by `make_figures.py`. |
| **Table 3 and Figure 7. Group re-checks and case trace** | Use `slices/frozen_top5.json` and `slices/frozen_assessment.csv` for the table. Figure 7 is rendered in LaTeX from `export/vml_data.js`. To replay the trace, select Flag 3 and the boosted-tree pair, then open application `14304594` at the reply dated 2016-11-08. |
| **Figure 8. Planted-gap recovery and null runs** | `e3/e3_runs.csv` supplies the overlap-recovery counts by group size and shift magnitude. `e3/e3_null.csv` supplies the counts of runs with and without flags. The manuscript renders both panels in LaTeX. |
| **Figures 9 and 10. Appendix reliability and binning** | `e1/e1b_learned_vs_binned.png` and `e1/e1c_binning_grid_patent.png`, generated by the E1 script. |

## Repository layout

| Path | Role |
| --- | --- |
| [`profile_corpus/`](profile_corpus/) · [`episode_table/`](episode_table/) · [`audit/`](audit/) | Acquisition and preparation of source records, reply-to-letter episodes, and the 50-record audit. |
| [`cohort/`](cohort/) · [`features/`](features/) · [`profiles/`](profiles/) | Temporal and family splits, checkpoint features, and dated examiner histories. |
| [`models/`](models/) · [`metrics/`](metrics/) · [`slices/`](slices/) | Paired predictors, calibration estimates, and group discovery and re-checks. |
| [`e1_reproduce/`](e1_reproduce/) · [`e2_evaluate/`](e2_evaluate/) · [`e3_synthetic/`](e3_synthetic/) | Calibrate reproduction, paired comparisons, and evaluation with planted gaps and a calibration null. |
| [`figures/`](figures/) · [`export/`](export/) · [`interface/`](interface/) | Static plots, browser data bundles, and the six linked D3 views. |

Shared configuration is in `vml/params.py`. The dashboard vendors D3 v7 under its ISC license. [Parameters](vml/params.py) · [D3 license](interface/vendor/D3-LICENSE)

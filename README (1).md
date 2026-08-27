# Chapter 4 Figure Reproduction

Reproducible code and data for the Chapter 4 figures of the dissertation
**"Machine Learning for Ransomware Detection in Critical Infrastructure (2019–2024)"** —
a PRISMA 2020 systematic review.

Running the notebook regenerates all four figures from a single spreadsheet. No values are
hard-coded in the plotting code, so updating the workbook is enough to update the figures.

## Contents

| File | Description |
|---|---|
| `Chapter4_Figures.ipynb` | Jupyter notebook that builds Figures 4.1–4.4 |
| `ransomware_review_data.xlsx` | Five-sheet workbook holding all inputs |
| `README.md` | This file |

## Figures produced

| Figure | Content | Source sheet(s) |
|---|---|---|
| 4.1 | PRISMA 2020 flow diagram | `prisma_flow` |
| 4.2 | Frequency of ML methods across the 22 included studies | `studies` |
| 4.3 | F1-score and ROC-AUC by ML method (box plots) | `performance` |
| 4.4 | Author-keyword co-occurrence network | `keyword_nodes`, `keyword_edges` |

Each figure is displayed inline and written to disk as `figure_4_1.png` … `figure_4_4.png`
at 200 dpi, sized for direct insertion into Word.

## Requirements

Python 3.9 or newer, plus:

```
pandas
numpy
matplotlib
networkx
openpyxl
jupyter
```

All of these ship with Anaconda. Otherwise:

```bash
pip install pandas numpy matplotlib networkx openpyxl jupyter
```

## Running it

```bash
git clone <your-repo-url>
cd <your-repo>
jupyter notebook Chapter4_Figures.ipynb
```

Then run every cell (`Kernel → Restart & Run All`).

The notebook loads the workbook from the working directory, so keep
`ransomware_review_data.xlsx` next to the notebook. If you are running on Google Colab or
Jupyter in the browser, upload both files into the same folder before running.

## Data dictionary

### `prisma_flow`
One row per box in the PRISMA diagram.

| Column | Description |
|---|---|
| `key` | Internal identifier used to position the box |
| `stage` | Identification / Screening / Eligibility / Included |
| `box_type` | `main`, `excluded` or `included` — controls the colour scheme |
| `label` | Box text (`\n` marks a line break) |
| `n` | Record count shown as `(n = …)` |
| `detail` | Exclusion reasons, pipe-separated (`|`), rendered as bullets |

### `studies`
One row per included study (n = 22).

| Column | Description |
|---|---|
| `study_id` | Identifier, joins to `performance` |
| `author_year` | Citation label |
| `primary_method` | Main algorithm — drives Figure 4.2 |
| `feature_type` | Static / Dynamic / Hybrid |
| `sector` | Critical-infrastructure sector studied |
| `dataset` | Dataset used in the experiment |
| `benign_pct`, `malicious_pct` | Class balance |

### `performance`
One row per *method evaluation* reported in a study — drives Figure 4.3.
A study can evaluate more than one algorithm (Decision Tree usually appears as a baseline
rather than a primary method), so this sheet has more rows than `studies`.

| Column | Description |
|---|---|
| `study_id` | Joins to `studies` |
| `method` | Algorithm evaluated |
| `f1_score` | Reported F1-score |
| `roc_auc` | Reported ROC-AUC |

Box plots use the default 1.5 × IQR whisker rule; points beyond it are drawn as open circles.

### `keyword_nodes` and `keyword_edges`
The author-keyword co-occurrence network behind Figure 4.4.

| Column | Description |
|---|---|
| `keyword` | Node label |
| `cluster` | Detection / ML-DL methods / Infrastructure / Features |
| `occurrences` | Node size |
| `x`, `y` | Fixed layout coordinates |
| `source`, `target`, `weight` | Edge endpoints and co-occurrence strength (edge thickness) |

Coordinates are stored rather than computed so the layout is identical on every run.
A commented `nx.spring_layout` line in the Figure 4.4 cell offers a computed alternative.

## Replacing the illustrative data

The figures in the current draft are illustrative — they demonstrate the analysis pipeline
before the full Scopus and Web of Science search and Rayyan screening are complete. The
values in `performance` in particular were reconstructed to match the published box-plot
statistics and should not be cited as extracted results.

To swap in the real extraction, overwrite the sheets and re-run the notebook:

1. `prisma_flow` — update `n` and the pipe-separated `detail` reasons.
2. `studies` — one row per included study; `primary_method` regenerates Figure 4.2.
3. `performance` — one row per reported evaluation; regenerates Figure 4.3.
4. `keyword_nodes` / `keyword_edges` — extracted author keywords and co-occurrence counts.

No code changes are needed. Axis limits, tick counts and the PRISMA box grid are the only
layout choices tuned to the current numbers; adjust them in the relevant cell if your counts
fall outside the present ranges.

## Method notes

- Screening and reporting follow PRISMA 2020 (Page et al., 2021).
- Network construction uses NetworkX (Hagberg, Schult and Swart, 2008), with clusters
  assigned in the style of the Louvain method (Blondel et al., 2008).
- Figures are drawn with Matplotlib; the published versions were laid out in VOSviewer
  (Van Eck and Waltman, 2010) and are reproduced here in code.

## Licence

Add a licence before publishing. MIT is a reasonable default for the code; if you intend to
release the extracted study data as well, check your institution's policy on sharing review
data first.

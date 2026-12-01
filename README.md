# Leukaemia classifier — Rahi ALL vs TCGA+GTEx AML

A Data Engineering + ML project: two leukaemia classifiers built from real
gene-expression data, compared honestly, with a front-end anyone can use
and an ETL pipeline that shapes an uploaded dataset to fit the model.

**The short version:** the Rahi classifier works (ROC-AUC 0.975, real
signal verified). The TCGA+GTEx classifier scores a perfect 1.0000 and is
**not trustworthy** — it learned to tell the two projects apart, not
leukaemia from healthy blood. Only the Rahi model is served by the
front-end. Full comparison: [COMPARISON.md](COMPARISON.md).

## The two classifiers

| | Rahi (ALL) | TCGA+GTEx (AML) |
|---|---|---|
| Samples | 258 (228 ALL / 30 Normal) | 243 (173 LAML / 70 GTEx blood) |
| Platform | Microarray, 54,675 probes | RNA-seq, 60,498 Ensembl genes |
| Champion | Gradient Boosting + SMOTE, ROC-AUC **0.975** | Every model ROC-AUC **1.0000** |
| Verdict | Real signal — same-study check 0.987 | Project detector — 92% of breast tumours called "leukaemia" |

Same pipeline for both (KNN imputation → variance filter → SelectKBest
200 → scaler; RF / GB / LR × SMOTE; FNN / RNN × SMOTE / class weights;
5 seeds, stratified 80/20), so the difference is the data, not the method.

## The Abbasi et al. reproduction (separate repo)

`~/workspace/github/leukemia-reproduction/` — a clean, from-scratch rerun
of Abbasi et al. 2024 (Heliyon e25369), predicting `tumour_confirmed`
(729/538), **not** leukaemia: the paper's data has zero healthy controls.
Real numbers: RF 98.0%, best honest DT 99.2%, FNN/RNN tied 97.5%. The
paper's 100% accuracy is false, its NB 73% doesn't reproduce (honest
95–96%), and its RNN code as published would crash. See its README.

## Front-end

A Flask app serving the Rahi champion. Run it:

```bash
venv/bin/python frontend/app.py
# open http://127.0.0.1:5000
```

Two ways to get a prediction:

1. **Type in a patient record** — values for the 15 most informative
   genes. Genes you leave blank are filled in from the most similar
   patients in the training data (KNN imputation).
2. **Upload a patient table** — CSV/TSV, one row per patient, first
   column the sample ID, other columns gene probe IDs. The ETL aligns it
   and reports exactly what it did.

Decision threshold 0.65 (the deep dive found 0.6–0.7 beats 0.5).
Held-out numbers for the served recipe: ROC-AUC 0.975, ALL recall 0.98,
Normal recall 0.73. The served model itself is fitted on all 258 samples.

## What the patient record actually is

The model reads **gene expression** — how strongly each gene is switched
on in a blood sample. Each number you type or upload is one gene's raw
microarray intensity, measured on a chip for one probe (for example
`214812_s_at`). In the training data these numbers run from 0 to about
415,000.

- **Where the numbers come from:** a lab that ran a gene-expression
  profile (microarray) on a blood or bone-marrow sample, or a public
  dataset record such as GEO. A routine blood test does not produce them.
- **What they are not:** not a blood count, not haemoglobin or
  white-cell count, not symptoms, not age or sex. The model cannot use
  any of those — only gene-expression numbers.
- **The scale matters:** the model was trained on raw intensities. If
  your numbers are small (roughly 0–20) they are probably
  log2-transformed — the wrong scale. The upload check flags this; do not
  convert them yourself.
- **The 15 boxes** in the manual form are the 15 most informative genes
  by F-statistic. The placeholder in each box is that gene's median in
  the training data — a reference for a typical value. Leave a box empty
  and the model fills it in from the most similar patients, but the more
  you leave blank, the less the prediction is about this patient.
- **Upload format:** CSV or TSV, one row per patient, first column the
  sample ID, other columns probe IDs. The ETL aligns your columns to the
  model's 54,675 training genes and reports matched / missing / dropped
  genes and the value range, so you can see exactly what it did.

![Front-end — home page](docs/screenshots/frontend-index.png)

![Front-end — prediction result](docs/screenshots/frontend-result.png)

**Limits, stated on the page itself:** research model, not a medical
device. ALL only — not AML, not other cancers. Trained on 258 microarray
samples; misses about 1 in 4 normal samples. Never use it for a clinical
decision.

## ETL — `src/etl.py`

Upload a dataset, transform it to fit the model, load it into the model.
Three steps, each reported so nothing happens silently:

1. **Extract** — read a CSV / TSV / gzipped table.
2. **Transform** — align columns to the model's 54,675 training genes;
   genes missing from the upload are left for the pipeline's KNN imputer
   (median-filling was tried and dropped: the medians are ALL-dominated,
   so a median-filled row looks like ALL and the model called almost
   everything ALL); extra columns are dropped. A scale check flags
   uploads that look log2-transformed — the model was trained on raw
   intensities and the ETL never silently converts scales.
3. **Load** — the aligned frame goes straight into the pipeline and the
   model, with a plain-language report of matched / missing / dropped
   genes and the value range.

## Workflow

```mermaid
flowchart LR
    A[Raw expression data<br/>Rahi Zenodo / Xena Toil] --> B[ETL: load, align genes,<br/>scale check]
    B --> C[Pipeline: KNN impute →<br/>variance filter → SelectKBest 200 → scaler]
    C --> D[Model: Gradient Boosting<br/>+ SMOTE]
    D --> E[Front-end: type in values<br/>or upload a table]
    E --> F[Prediction: ALL / Normal<br/>+ P(ALL) at threshold 0.65]
```

## Use case

```mermaid
flowchart TD
    U[User with a patient<br/>expression record] --> A[Type in 15 gene values]
    U --> B[Upload a CSV/TSV table]
    A --> C[Front-end]
    B --> D[ETL: align + report]
    D --> C
    C --> E[Pipeline + Rahi champion]
    E --> F[Prediction + P(ALL)]
    F --> U
```

## Sequence — an upload prediction

```mermaid
sequenceDiagram
    participant U as User
    participant F as Front-end
    participant E as ETL
    participant P as Pipeline
    participant M as Model (GB+SMOTE)
    U->>F: Upload CSV (patients x genes)
    F->>E: load_table + align_to_model
    E-->>F: aligned frame + report<br/>(matched / missing / dropped / scale)
    F->>P: transform (impute, select 200, scale)
    P->>M: predict_proba
    M-->>F: P(ALL) per patient
    F-->>U: table: sample, P(ALL), call<br/>+ ETL report
```

## Prediction flow

```mermaid
flowchart TD
    A[Input: 15 typed genes<br/>or uploaded table] --> B{Genes missing?}
    B -->|Yes| C[KNN imputer fills them<br/>from similar patients]
    B -->|No| D[Select 200 genes,<br/>scale]
    C --> D
    D --> E[GB+SMOTE: P(ALL)]
    E --> F{P(ALL) >= 0.65?}
    F -->|Yes| G[Call: ALL]
    F -->|No| H[Call: Normal]
```

## Project layout

```
leukemia-classifier/
├── README.md                  this file
├── COMPARISON.md              Rahi vs TCGA+GTEx, pros/cons, why either works better
├── RAHI_DEEP_DIVE.md          Rahi deep-dive findings
├── NOTES.md                   build notes (datasets, licenses, pipeline plan)
├── src/
│   ├── fetch_tcga_gtex.py     phenotype + sample selection (Xena Toil)
│   ├── fetch_tcga_expression.py  TPM fetch, chunked + checkpointed
│   ├── fetch_cross_tissue.py  batch-test controls (BRCA + muscle)
│   ├── train_rahi_v2.py       Rahi v2: FNN/RNN, SMOTE, KNN imputation
│   ├── train_tcga.py          TCGA v1, same pipeline as Rahi v2
│   ├── evaluate_rahi.py       Rahi deep dive
│   ├── evaluate_tcga.py       TCGA deep dive + batch test
│   └── etl.py                 upload → align → report
├── frontend/
│   ├── app.py                 Flask app (Rahi champion, fitted in memory)
│   ├── smoke_test.py          end-to-end test: manual + upload paths
│   └── templates/ + static/   the page
├── data/
│   ├── rahi/                  Rahi expression + metadata (CC-BY-NC-ND: code only in repo)
│   └── tcga_gtex/             TCGA+GTEx expression, labels, cross-tissue controls
└── results/
    ├── rahi_v2_metrics.json   Rahi v2 numbers (5 seeds)
    ├── tcga_v1_metrics.json   TCGA v1 numbers (5 seeds)
    ├── tcga_deepdive.json     TCGA deep dive + batch-test verdict
    └── *_model.pkl            saved champion models
```

## Data notes

- Rahi 2025 (Zenodo 17008431): CC-BY-NC-ND 4.0 — non-commercial, no
  derivatives. The repo carries code + download instructions + citation
  only, never the data or modified versions.
- TCGA+GTEx (UCSC Xena Toil recompute): log2(TPM+0.001). One artifact
  row (`sampleID`, not a gene) was dropped from the fetched matrix.
- The TCGA model is kept in the repo for the comparison only. It must
  not be served as a leukaemia predictor.
```

## How to run the front-end

```bash
cd ~/workspace/github/leukemia-classifier
venv/bin/python frontend/app.py
# open http://127.0.0.1:5000
```

Smoke test (expects the app running): `venv/bin/python frontend/smoke_test.py`
— manual ALL/Normal samples + full and partial uploads, all passing.

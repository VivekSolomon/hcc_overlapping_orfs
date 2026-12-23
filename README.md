# Tumour signal or host-gene shadow?
Frame-resolved translation of overlapping non-canonical ORFs in hepatocellular carcinoma.

## Question
Are overlapping non-canonical ORFs (uoORF / intORF / doORF) translated differently in HCC tumour vs normal tissue independently of their host CDS, and are evolutionarily young ORFs disproportionately affected?

## Data
- Paired tumour/normal Ribo-seq + RNA-seq, 10 patients: GEO GSE112705 (Zou et al. 2019)
- GENCODE Phase I Ribo-seq ORFs (Mudge et al. 2022)
- ORF ages (Sandmann et al. 2023)
- TCGA-LIHC vs GTEx liver via UCSC Xena (scale check)

## Approach
nf-core/riboseq, frame-resolved P-site counting, DESeq2 condition x frame interaction, with a shadow-window null. Full plan: [docs/PLAN.md](docs/PLAN.md)

## Status
Week 1: pilot on 3 patients (LC001, LC033, LC034); data download in Galaxy.

## Repository layout
- `data/raw` (not tracked), `data/metadata`, `config`, `workflow`, `scripts`, `notebooks`, `results`, `figures`, `docs`

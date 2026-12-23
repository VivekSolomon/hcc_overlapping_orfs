# Plan: Frame-resolved translation of overlapping ORFs in HCC (4 weeks)

## Question
In hepatocellular carcinoma (HCC), are overlapping non-canonical ORFs (uoORF / intORF / doORF) translated differently in tumour vs normal tissue, independently of their host CDS, or is the apparent tumour signal inherited from the host-gene frame? Are evolutionarily young ORFs disproportionately affected?

## Data
- Ribo-seq + RNA-seq, 10 HCC patients, tumour + adjacent normal (40 libraries): GEO GSE112705 / SRA SRP137150 / PRJNA448763 (Zou et al. 2019). Paired design.
- ORF annotation: GENCODE Phase I Ribo-seq ORF catalogue, 7,264 ORFs (Mudge et al. 2022).
- ORF ages: Sandmann et al. 2023, Mol Cell, supplementary tables.
- Scale check: UCSC Xena TCGA TARGET GTEx (TCGA-LIHC vs GTEx liver).
- Reference: GENCODE human GTF + GRCh38 primary assembly.

## Stack
nf-core/fetchngs -> nf-core/riboseq (with matched RNA-seq) -> Python (pysam, pyranges) for frame-resolved P-site assignment -> R/DESeq2 frame-interaction model -> UCSCXenaTools for TCGA/GTEx.
STAR human index needs about 32 GB RAM: run alignment on usegalaxy.eu or a short-lived cloud VM.

## Core model
Per overlapping ORF, count P-sites in the overlap window assigned to the ORF frame vs the host-CDS frame.
DESeq2: counts ~ patient + condition + frame + condition:frame. The interaction term is the tumour-specific change in the ORF frame beyond the host.
Negative control: random out-of-frame windows of matched length inside the same host CDSs with no annotated ORF; their interaction-term distribution is the null.

## Weeks
1. Pilot: 3 patients through nf-core/riboseq; riboWaltz QC. Go/no-go: strong 3-nt periodicity in tumour AND normal.
2. Scale to 10 patients; paired DESeq2 (RNA, Ribo), deltaTE; PCA; reproduce one headline TE gene from Zou 2019.
3. Frame-resolved counting, interaction model, shadow-window null, ORF calls, join ages, matched permutation test. Go/no-go: null shows no inflation.
4. Xena TCGA-LIHC vs GTEx liver; workflow config, README, 2-page write-up.

## Risks
Weak periodicity (cycloheximide tissue Ribo-seq); few P-sites on short ORFs (report how many are testable); n=10 pairs has limited power, so report effect sizes against a calibrated null, not a hit list.

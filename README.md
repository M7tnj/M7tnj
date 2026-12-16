<div align="center">

<img src="assets/hero.svg" width="100%" alt="Animated banner: codons stream into a rotating DNA helix and survival curves draw themselves — MOSTAFA TAMIMINEZHAD" />

<img src="assets/tagline-typing.svg" width="620" alt="Typewriter: I teach machines to read biology — from virus genomes to patient outcomes" />

**Multi Modal Data Analytics** — medical student in Oman, bioinformatician everywhere else

[![LinkedIn](https://img.shields.io/badge/LinkedIn-mostafa--tamiminezhad-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mostafa-tamiminezhad)
[![ORCID](https://img.shields.io/badge/ORCID-0000--0001--7219--7613-A6CE39?style=for-the-badge&logo=orcid&logoColor=white)](https://orcid.org/0000-0001-7219-7613)
[![YouTube](https://img.shields.io/badge/YouTube-%40adatadoc-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@adatadoc)
[![Instagram](https://img.shields.io/badge/Instagram-%40oncology.ai-E1306C?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/oncology.ai)

</div>

<img src="assets/divider.svg" width="100%" alt="animated divider" />

## ⇢ The short version

I'm **Mostafa Tamiminezhad** — a medical student in Oman who builds the data side of biology. I teach machines to read genomes, transcriptomes and patient timelines: calibrated classifiers for BK polyomavirus sub-lineages, differential-expression pipelines for kidney research, and a survival-analysis portal that runs five models over 500 patient trajectories.

Everything below is built to be **reproducible**: pinned random seeds, restart-and-run-all notebooks, fold-safe validation, disclosed protocol deviations, and honest baselines.

| | |
|---|---|
| 🩺 **Medicine** | pursued in **Oman** |
| 🧬 **Virus genomics** | BK polyomavirus VP1 — de novo sub-lineage identification with confidence tiers |
| 🤖 **Calibrated ML** | SVM-primary classifier over k-mer features · CV balanced accuracy **0.896** |
| 📊 **Survival analysis** | CHRONOS-CKD — Cox PH · RSF · GBM · NN · Attention NN on a 500-patient cohort |
| 🧮 **Transcriptomics** | limma / RMA / GSEA pipelines · one study resolving **8,596 DEGs** |
| 🎓 **Verified** | JHU-issued certificate · ORCID iD `0000-0001-7219-7613` |
| 🎙 **Teaching** | 9-part bioinformatics curriculum in **Persian** on YouTube — [@adatadoc](https://www.youtube.com/@adatadoc) |

## ⇢ Featured research systems

### 01 · CKD Survival Portal — live demonstrator

<img src="assets/curves.svg" width="100%" alt="Five survival curves draw themselves: Cox PH, RSF, GBM, NN, Attention NN" />

**CHRONOS-CKD** — a research demonstrator of survival analysis over a synthesized **500-patient longitudinal cohort** (CKD-0001–0500). Five model families score continuous-time event streams through TGN-style dual heads.

| | |
|---|---|
| **Models** | Cox PH · Random Survival Forest · Gradient Boosting · Neural Network · Attention NN |
| **Interface** | client-side portal served from GitHub Pages — no server, no install |
| **Integrity** | 🔴 research demonstrator — **not for clinical decision-making** |

[![Open live portal](https://img.shields.io/badge/%E2%96%B6%20OPEN_LIVE_PORTAL-m7tnj.github.io%2FCKDOCRclinic-2dd4bf?style=for-the-badge)](https://m7tnj.github.io/CKDOCRclinic/)
[![Source](https://img.shields.io/badge/source-CKDOCRclinic-8b5cf6?style=for-the-badge&logo=github&logoColor=white)](https://github.com/M7tnj/CKDOCRclinic)

<sub>demo sign-in shown on the portal itself: `nephro` / `chronos-ckd`</sub>

### 02 · BK-Virus-Subtype-Classification — calibrated sub-typing

<img src="assets/capsid.svg" width="100%" alt="VP1 capsid assembles while the four BKPyV sub-lineage corpus cards rise in — CV balanced accuracy 0.896" />

A calibrated **SVM-primary classifier for the four BK polyomavirus subtypes (Ia · Ib1 · Ib2 · Ic)** on a fingerprint-scored reference corpus — explicit k-mer preprocessing (k ∈ {3, 4, 5}), user-label integration, fold-safe class balancing, and calibrated probabilities for unlabeled sequences.

| | |
|---|---|
| **Pipeline** | 9 steps — QC → k-merization → marker mining → LOOCV → calibrated SVC → 4-tier benchmarks → ensembles → predictions → written summary |
| **Corpus** | 24 originals (Ia 10 · Ib1 2 · Ib2 4 · Ic 8) + 22 user-labeled partials, deduplicated and fold-safe balanced |
| **Winner** | E1 Soft Voting (LDA + SVM + Extra Trees) — CV balanced accuracy **0.896**, tie with LDA disclosed |
| **Output** | predictions for 10 unlabeled targets (**Ia × 9, Ic × 1**), 26 figures @ dpi 300 + 2-D decision-boundary figure |
| **Determinism** | `random_state=42` everywhere · verified by full *Restart & Run All* (37/37 cells, 0 errors) |

[![Repo](https://img.shields.io/badge/🧬_repo-BK--Virus--Subtype--Classification-2dd4bf?style=for-the-badge&logo=github&logoColor=white)](https://github.com/M7tnj/BK-Virus-Subtype-Classification)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.5.2-F7931E?logo=scikitlearn&logoColor=white)
![pipeline](https://img.shields.io/badge/pipeline-v2.1.0-2E86AB)

<details>
<summary><b>🔬 How the classifier stays honest</b></summary>

- the 10 unlabeled targets never touch training, scaling, tuning or calibration
- fingerprint self-scores are used for QC / EDA / sensitivity only — **never** as model features
- fold-safe balancing: synthetic copies exist only inside training folds, so validation folds stay original
- every protocol deviation (marker-validation fallback, GBM backend, stacking OOF omission, ties) is disclosed inline

</details>

### 03 · BK-Virus-VP-Subtyping — de novo sub-lineage calls

<img src="assets/tree.svg" width="100%" alt="A neighbor-joining phylogenetic tree grows toward seven BKPyV sub-lineages while the pipeline steps light up" />

De novo sub-lineage identification for **BK polyomavirus VP1 fragments** — without relying on NCBI annotation tags. The pipeline reconciles a **neighbor-joining tree**, a pairwise p-distance matrix, a subtype-diagnostic residue scan and novel-substitution detection into a final call with a **HIGH / MODERATE / LOW** confidence tier.

| | |
|---|---|
| **Reference panel** | **112 genotype-tagged VP1 sequences** — Ia 15 · Ib1 22 · Ib2 35 · Ic 18 · II 5 · III 5 · IV 6 |
| **Core methods** | BLASTn vs nr/nt · 3-frame translation · MSA (362 aa) · NJ tree · p-distance · residue scan |
| **Honesty** | fragment-size and panel-bias limitations documented, with a path to definitive resolution (full VP1, HI loop) |

[![Repo](https://img.shields.io/badge/🧪_repo-BK--Virus--VP--Subtyping-8b5cf6?style=for-the-badge&logo=github&logoColor=white)](https://github.com/M7tnj/BK-Virus-VP-Subtyping)
![Biopython](https://img.shields.io/badge/Biopython-1.86%2B-00A0D1)
![license](https://img.shields.io/badge/license-MIT-2EA043)

<img src="assets/divider.svg" width="100%" alt="animated divider" />

## ⇢ Transcriptomics pipelines

### 🧫 KDevelop — kidney development DEG pipeline

Reproducible **R pipeline** for differential gene expression on the **Affymetrix Human Genome U133A array**, comparing *renal tubular progenitor cells* vs *adult renal proximal tubule epithelial cells*:

`GEOquery → RMA → QC (PCA / RLE / NUSE / MA) → hgu133a.db annotation → limma + eBayes (|log2FC| > 1, P < 0.05) → gene-level collapse → volcano / MA / heatmap / forest`

[![Repo](https://img.shields.io/badge/R_repo-KDevelop-276DC3?style=flat-square&logo=r&logoColor=white)](https://github.com/M7tnj/KDevelop)
![R](https://img.shields.io/badge/R-93.3%25-276DC3?logo=r&logoColor=white)
![Docker](https://img.shields.io/badge/Dockerfile-included-2496ED?logo=docker&logoColor=white)
![topics](https://img.shields.io/badge/topics-deg·kidney·epithelial-9fb0c8)

### 🧪 kdIRI — AKI differential expression study

Renal ischemia-reperfusion injury analysis on **GSE58438** (9 samples: 5 control + 4 AKI), reproducing the published call with **8,596 DEGs** at \|log2FC\| > 2, raw P < 0.05 — plus the full enrichment stack:

`limma (~0 + group, AKI − Control) → ComplexHeatmap → STRINGdb → clusterProfiler / ReactomePA GSEA (KEGG + Reactome) → WGCNA`

[![Repo](https://img.shields.io/badge/R_repo-kdIRI-276DC3?style=flat-square&logo=r&logoColor=white)](https://github.com/M7tnj/kdIRI)
![GSE](https://img.shields.io/badge/GSE58438-GPL11534-9fb0c8)
![figures](https://img.shields.io/badge/outputs-volcano·PCA·Venn·GSEA-9fb0c8)

## ⇢ Also on the bench

| Repo | What it is |
|---|---|
| [7ideo3orter](https://github.com/M7tnj/7ideo3orter) | PowerShell utility that checks video orientation in a directory and sorts files into vertical / horizontal folders |
| [DL_fall2022](https://github.com/M7tnj/DL_fall2022) | past course — introduction to deep learning for computational biologists (fall 2022) |
| [CodeAlpha](https://github.com/M7tnj/CodeAlpha) | practice repo — work in progress |

## ⇢ Teaching — aDataDoc

I record a **9-part bioinformatics curriculum in Persian** on YouTube, taking students from raw sequence files to pipelines and plots.

[![Watch on YouTube](https://img.shields.io/badge/%E2%96%B6%20WATCH-@adatadoc-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@adatadoc)

## ⇢ Toolkit

<div align="center">

<a href="https://github.com/M7tnj?tab=repositories">
<img src="https://skillicons.dev/icons?i=r,python,jupyter,docker,git,github,bash,powershell,md,latex&theme=dark" alt="R, Python, Jupyter, Docker, Git, GitHub, Bash, PowerShell, Markdown, LaTeX" />
</a>

</div>

## ⇢ GitHub numbers

<div align="center">

<table><tr><td>
<img src="https://github-readme-stats.vercel.app/api?username=M7tnj&show_icons=true&theme=tokyonight&hide_border=true" alt="GitHub stats" height="165"/>
</td><td>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=M7tnj&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages" height="165"/>
</td></tr></table>

<details>
<summary><b>🐍 Contribution snake</b></summary>
<sub>populates after the optional snake workflow in <code>optional/contribution-snake.yml</code> runs once</sub><br/>
<img src="https://raw.githubusercontent.com/M7tnj/M7tnj/output/github-snake-dark.svg" alt="contribution snake" width="100%"/>
</details>

</div>

<img src="assets/divider.svg" width="100%" alt="animated divider" />

<div align="center">

<img src="assets/footer.svg" width="100%" alt="Wave banner: FROM CODONS TO CLINICS — github.com/M7tnj · youtube.com/@adatadoc · orcid 0000-0001-7219-7613" />

<sub>every animated banner in this README is hand-built SMIL — no external motion services, no JavaScript, no tracking</sub>

</div>

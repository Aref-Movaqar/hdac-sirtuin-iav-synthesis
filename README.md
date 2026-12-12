# Independent Public-Data Reanalysis of HDAC and Sirtuin Antagonism in Influenza A Virus Infection

**Manuscript:** *Independent public-data reanalysis of HDAC and sirtuin antagonism in influenza A virus infection: what replicates, what does not, and what the data cannot resolve*  
**Authors:** Aref Movaqar¹,², Saeid Amel Jamehdar¹,²\*  
**Affiliation:** ¹Antimicrobial Resistance Research Center; ²Department of Microbiology and Virology, Faculty of Medicine, Mashhad University of Medical Sciences, Mashhad, Iran  
**Archive:** Zenodo DOI `10.5281/zenodo.24441667`

---

## Overview

This repository contains all curated evidence tables, analysis scripts, intermediate verification tables, and figure-generation workflows supporting our multi-layer reanalysis of histone deacetylase (HDAC) and sirtuin antagonism in influenza A virus (IAV) infection.

The study audits 47 curated IAV evidence units (30 direct experimental units across 12 research programmes and 20 unique publications) and evaluates core mechanistic claims across six independent public data layers:

1. **Evidence-structure & confounding audit (Section 2.1; Figure 1):** Single-programme concentration, Bergsma bias-corrected Cramér's *V*, unit-level and publication-clustered (`study_tag`) 10,000-iteration permutation tests, and three-group collapsed sensitivity analysis.
2. **Multi-strain viral sequence alignments & PA-X frameshift translation (Section 2.2; Supplementary Table S4):** Full-length NP (498 aa) and PA (716 aa) alignments across seven reference strains (H1N1, pH1N1, H5N1, H7N7, H7N9) around NP K103, K113, K229 and PA K664, plus +1 frameshift X-ORF translation.
3. **PA-X transcript depletion reanalysis (Section 2.3; Figure 2A; Supplementary Table S3):** Reanalysis of GEO `GSE120183` (A549 infection and ectopic PA-X overexpression arms), Welch *t*-tests with Benjamini–Hochberg FDR (`w1 vs. m8` and `w10 vs. m8`), signal-to-noise variance decomposition, and exact hypergeometric enrichment testing across 8,305 transcripts.
4. **RNA structure & transcriptome-wide PA-X cut-site architecture (Section 2.4; Figure 2B–C; Table 1):** `RNAplfold` composition-matched GCUG accessibility profiling (HDAC4, HDAC6) and within-transcript conditional logistic regression on 5′RACE-seq PA-X cut sites (GEO `GSE207253`, hg38 RefSeq).
5. **Independent quantitative IAV proteomics (Section 2.5; Figure 3):** Cross-referencing all 18 enzymes and 6 positive controls across Haas et al. (2023; NHBE/PMA-THP-1 abundance), Bogdanow et al. (`PXD011321`; A549 pAHA-SILAC synthesis), and Huang et al. (`PXD047063`; HeLa pulse-chase SILAC turnover).
6. **Caspase cleavage-site benchmarking & CRISPR/DepMap profiling (Sections 2.6–2.7; Figures 4–5; Table 2):** MEROPS physiological cleavage benchmarking (373 caspase-3, 758 caspase-6 sites), full-table genome-wide IAV CRISPR screens (Sharon et al. 2020; Yi et al. 2022), and DepMap 24Q4 Public CRISPR essentiality across 1,178 cell lines.

---

## Repository Contents

### Curated & Verification Tables
- `Supplementary_Evidence_Matrix_v2.csv` — Curated 47-unit evidence matrix with publication, laboratory, programme, stage, readout, and tier annotations (**Supplementary Table S1**).
- `Table_S_GSE120183_HDAC_sirtuin_verification_v2.csv` — Full per-transcript `GSE120183` verification table across infection (`PA(fs)`, `PA(X9)`, `PA(ΔX)`) and overexpression (`w1 vs. m8`, `w10 vs. m8`) contrasts, including replicate SDs, Welch SEs, degrees of freedom, raw *p*, BH *q*, and percentiles (**Supplementary Table S3**).

### Main Manuscript Figures
- **Figure 1** — Quantitative evidence structure, single-programme concentration, and unit-level vs. publication-clustered confounding (`Figure1_Named_v4.png`).
- **Figure 2** — PA-X-associated transcript depletion rankings (`GSE120183`) and within-transcript conditional logistic regression & junction proximity (`GSE207253`) (`Figure2_Updated.png`).
- **Figure 3** — Independent quantitative proteomics (Huang et al., Bogdanow et al., Haas et al.).
- **Figure 4** — Structural filtering of candidate caspase-3 and caspase-6 cleavage sites (cortactin, HDAC4, HDAC6).
- **Figure 5** — DepMap 24Q4 CRISPR essentiality and full-table genome-wide IAV CRISPR screens.
- **Figure 6** — Three-axis organizing framework (Target identity, Domain architecture, Infection stage) with post-verification status.

---

## Public Data Sources

All reanalysed datasets are publicly available:
- **GEO:** `GSE120183` (Gaucherand et al., 2019); `GSE207253` (Gaucherand et al., 2023)
- **PRIDE:** `PXD011321` (Bogdanow et al., 2019); `PXD047063` (Huang et al., 2024)
- **DepMap:** 24Q4 Public (`doi:10.25452/figshare.plus.27993248`)
- **MEROPS:** Release 12.x human physiological caspase substrates
- **Published tables:** Haas et al. (*Nat Commun* 2023), Sharon et al. (*Sci Rep* 2020), Yi et al. (*Cell Rep* 2022)

---

## Citation & License

Code is released under the MIT License; curated tables and documentation are released under CC-BY 4.0. If you use these tables or scripts, please cite the accompanying manuscript and the Zenodo archive (`https://doi.org/10.5281/zenodo.24441667`).

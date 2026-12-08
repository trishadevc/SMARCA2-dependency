## SMARCA2 dependency in SMARCA4-mutant cancer cell lines

Intro to Bioinformatics Final Project: Trisha Devchoudhury

## Main Question

SMARCA4 and SMARCA2 are two similar genes that can do the same job in the cell. When cancer cells lose SMARCA4, do they start to rely on SMARCA2 to survive? Is that still true when comparing cancers from the same tissue type?

## Contents
- SMARCA2-dependency.ipynb: full analysis in R. Run top to bottom. 
- README.md: this file
- ai_docs/: AI chat history and implementation plan

## Data

DepMap Public 26Q3 (Broad Institute), downloaded from https://depmap.org/portal/ (Downloads -> All Data -> DepMap Public 26Q3). 
Files used:
- CRISPRGeneEffect.csv: Chronos gene-effect scores (rows = cell lines, columns = genes)
- Model.csv: cell line metadata and lineage ('OncotreeLineage')
- OmicsSomaticMutations.csv: one row per mutation

In CoCalc, data is in '~/P00_Final_Project_Data/'

Citation: DepMap, Broad (2026). DepMap Public 26Q3. Dataset. depmap.org


## How to run
Open 'SMARCA2-dependency.ipynb' in CoCalc using the R kernel and run all cells in order, and the last cell produces the final boxplot result. 


## Analysis
1. Load the DepMap files. 
2. Define SMARCA4-mutant lines for damaging mutations (stop_gained, frameshift, splice_acceptor, splice_donor)
3. Positive control: KRAS dependency in KRAS hotspot mutant lines (G12/G13/Q61)
4. Main test: Wilcoxon test of SMARCA2 gene effect (mutant vs. wild-type).
5. Lineage control: linear model (SMARCA2 ~ SMARCA4_status + OncotreeLineage) to compare mutant and WT lines from the same type of tissue. 
6. Create the boxplot of SMARCA2 gene effect by SMARCA4 status.
7. The boxplot (Figure 1 in the write-up) is output by the last cell of SMARCA2-dependency.ipynb, shown directly in the notebook.

## AI use
AI (Claude) was used to help troubleshoot errors I got in my code, as well as make my boxplot more clean. The implementation plan (Implementation Plan.md) and AI chat histories (Plot and error troubleshooting - Claude.pdf, R Wilcoxon test - Claude.pdf) are in the main folder of this repo.

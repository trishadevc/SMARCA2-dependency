## Implementation Plan

The project idea came from the course's DepMap project guide (BIOM5350_Final_Project_Guide_DepMap, on Canvas), which lists SMARCA4/SMARCA2 as an example paralog pair and positive control.

Question: Do cancer cell lines with damaging SMARCA4 mutations end up depending on SMARCA2, and is this still the case when comparing cell lines from the same tissue type?

Data: DepMap Public 26Q3 (https://depmap.org/portal/):
- CRISPRGeneEffect.csv
- Model.csv
- OmicsSomaticMutations.csv

All analysis and coding was done in SMARCA2-dependency.ipynb.
1. Load the 3 files. 
2. Define SMARCA4-mutant lines (damaging mutations only)
3. Positive control: check that KRAS-mutant lines (G12, G13, Q61) depend on KRAS.
4. Perform main test: Wilcoxon test comparing SMARCA2 scores (mutant vs. WT)
5. Lineage control: linear model: SMARCA2 ~ SMARCA4_status + OncotreeLineage.
6. Create boxplot of SMARCA2 scores by SMARCA4 status (each cell line is a point).

How AI was used: 
- "Plot and error troubleshooting" chat: deciding which mutations count as damaging, fixing errors, and cleaning up the boxplot.
- "R Wilcoxon test" chat: learning how to run a Wilcoxon test in R.


I ran all code myself, checked each output, and made the final analysis decisions. 
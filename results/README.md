# Results Directory

This directory contains all analysis outputs from the MTAG GWAS comparison.

## Figures (`figures/`)

High-resolution visualizations (300 DPI PNG):

1. **01_manhattan_genome_wide.png** - Main Manhattan plot showing all 22 autosomes
2. **02_manhattan_chr20_detailed.png** - Detailed chromosome 20 plot (most significant hits)
3. **03_qq_plot.png** - Q-Q plot for quality control
4. **04_summary_distribution.png** - Distribution of significant SNPs and p-values
5. **05_comparison_correlations.png** - Beta/Z-score/p-value correlation plots
6. **06_comparison_manhattan_sidebyside.png** - Side-by-side Manhattan plots (current vs reference)

## Tables (`tables/`)

Tab-delimited text files:

1. **comparison_full_results.txt** - Complete merged dataset with all comparison metrics ⚠️ **Excluded from git (236 MB)**
   - All overlapping SNPs between current and reference data
   - Beta, Z-score, and p-value for both datasets
   - Difference metrics and concordance indicators
   - **Note**: This file is generated when you run the notebook locally

2. **comparison_summary_statistics.txt** - Summary statistics including:
   - SNP overlap counts
   - Correlation coefficients (Pearson & Spearman)
   - Significant SNP replication rates
   - Sign concordance percentages

## Interpreting Results

### Manhattan Plots
- Y-axis: -log₁₀(p-value)
- Green dotted line: Genome-wide significance (p < 5×10⁻⁸)
- Blue dotted line: Suggestive significance (p < 1×10⁻⁵)

### Q-Q Plot
- Diagonal line: Expected distribution under null hypothesis
- Deviation from diagonal: Evidence for true associations
- λ (lambda): Genomic inflation factor (should be ~1.0)

### Comparison Plots
- Identity line (y=x): Perfect agreement
- Scatter points: Individual SNP comparisons
- Bland-Altman: Systematic bias assessment


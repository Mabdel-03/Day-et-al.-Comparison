# Data Directory

This directory contains MTAG GWAS summary statistics files.

## Files

- `MTAG_results_current.txt` - Your MTAG output (Trait 3 - Loneliness)
- `MTAG_results_reference.txt` - Day et al. (2018) reference MTAG results

## Format

Both files are tab-delimited with the following columns:

| Column | Description |
|--------|-------------|
| SNP / snpid | SNP identifier (rs ID or chr:pos:a1:a2) |
| CHR / chr | Chromosome number |
| BP / bpos | Base pair position (GRCh37/hg19) |
| A1 / a1 | Effect allele |
| A2 / a2 | Reference allele |
| Z / z | Z-score from original GWAS |
| N / n | Sample size |
| FRQ / freq | Allele frequency |
| mtag_beta | MTAG effect size |
| mtag_se | MTAG standard error |
| mtag_z | MTAG z-score |
| mtag_pval | MTAG p-value |

## Data Sources

- **Current data**: UK Biobank GWAS processed with BOLT-LMM + MTAG
- **Reference data**: Day et al. (2018) Nature Communications

## Note

Due to file size, data files are excluded from git by `.gitignore`.


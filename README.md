# MTAG Analysis Comparison with Day et al. (2018)

[![DOI](https://img.shields.io/badge/DOI-10.1038%2Fs41467--018--04930--1-blue)](https://www.nature.com/articles/s41467-018-04930-1)

This repository contains a comprehensive comparison analysis between our MTAG (Multi-Trait Analysis of GWAS) results and the reference study by [Day et al. (2018) published in Nature Communications](https://www.nature.com/articles/s41467-018-04930-1#Sec6).

## 📊 Overview

Multi-Trait Analysis of GWAS (MTAG) is a powerful method for increasing statistical power in genome-wide association studies by leveraging genetic correlations between related traits. This analysis compares:

- **Your MTAG Results**: UK Biobank GWAS using BOLT-LMM with MTAG meta-analysis
- **Reference Results**: Day et al. (2018) - Genomic analyses identify hundreds of variants associated with age at menarche and support a role for puberty timing in cancer risk

## 🔬 Traits Analyzed

Based on the directory structure, the analysis includes three social-behavioral traits:

1. **Trait 1**: Ability to Confide (`Output_trait_1.txt`)
2. **Trait 2**: Frequency of Social Activities (`Output_trait_2.txt`)
3. **Trait 3**: Loneliness (`Output_trait_3.txt`)

This analysis focuses on **Trait 3 (Loneliness)** for comparison with Day et al.'s reference data.

## 📁 Repository Structure

```
.
├── README.md                           # This file
├── mtag_gwas_analysis.ipynb           # Analysis notebook (see Gist below)
│
├── data/
│   ├── MTAG_results_reference.txt     # Day et al. (2018) reference results
│   └── MTAG_results_current.txt       # Your MTAG output (trait 3)
│
├── results/
│   ├── figures/
│   │   ├── 01_manhattan_genome_wide.png           # Main Manhattan plot (all chromosomes)
│   │   ├── 02_manhattan_chr20_detailed.png        # Detailed chromosome 20 plot
│   │   ├── 03_qq_plot.png                         # Q-Q plot for quality control
│   │   ├── 04_summary_distribution.png            # Distribution of significant hits
│   │   ├── 05_comparison_correlations.png         # Beta/Z-score/p-value correlations
│   │   └── 06_comparison_manhattan_sidebyside.png # Side-by-side Manhattan plots
│   │
│   └── tables/
│       ├── comparison_full_results.txt            # Full merged dataset (236MB, excluded from git)
│       └── comparison_summary_statistics.txt      # Summary statistics and metrics
│
└── scripts/
    └── mtag_analysis.sh                           # MTAG execution script
```

## 📈 Analysis Components

### 1. Manhattan Plots
- **Genome-wide Manhattan plot**: Visualization of -log10(p-values) across all 22 autosomes
- **Chromosome-specific plot**: Detailed view of chromosome 20 (most significant hits)
- **Color scheme**: Tan (#D4B896) and dark brown (#5D4E37) alternating by chromosome

### 2. Quality Control
- **Q-Q Plot**: Assessment of test statistic distribution
- **Genomic Inflation Factor (λ)**: Evaluation of population stratification
- **Distribution plots**: P-value and significant SNP distributions

### 3. Comparison Analysis

#### SNP Overlap Metrics
- Total SNPs in each dataset
- Overlapping SNPs (absolute count and percentage)
- SNPs unique to each dataset

#### Correlation Analyses
- **Beta values**: Pearson and Spearman correlations
- **Z-scores**: Pearson and Spearman correlations  
- **P-values**: Both raw and -log10 transformed correlations
- **Visualization**: Scatter plots with identity lines

#### Agreement Metrics
- **RMSE** (Root Mean Square Error) for beta, Z-scores, and -log10(p)
- **MAE** (Mean Absolute Error) for beta, Z-scores, and -log10(p)
- **Bland-Altman analysis**: Systematic bias detection

#### Significant SNP Analysis
- Genome-wide significant SNPs (p < 5×10⁻⁸) in each dataset
- **Replication rate**: Percentage of significant SNPs replicated
- **Sign concordance**: Direction of effect agreement
- **Discordant SNPs**: Significant in one dataset but not the other

## 🎯 Key Findings

The analysis provides automated interpretation:

- ✅ **Excellent agreement** (r > 0.9)
- ✅ **Good agreement** (r > 0.7)
- ⚠️ **Moderate agreement** (0.5 < r < 0.7)
- ❌ **Poor agreement** (r < 0.5)

### Replication Assessment
- **High replication**: >80% of significant SNPs replicated
- **Moderate replication**: 50-80% replicated
- **Low replication**: <50% replicated

### Directional Concordance
- **Very high**: >95% same direction
- **Good**: >85% same direction
- **Moderate**: <85% same direction

## 📊 Jupyter Notebook

The complete analysis is available as a Jupyter notebook gist:

🔗 **[View Notebook Gist](https://gist.github.com/YOUR_GIST_ID_HERE)**

The notebook includes:
1. Data loading and preprocessing
2. Manhattan plot generation
3. Q-Q plot and quality control
4. Comprehensive comparison analysis
5. Statistical correlations
6. Visualization generation
7. Results export

## 🔧 Requirements

### Python Packages
```python
pandas>=1.3.0
numpy>=1.21.0
matplotlib>=3.4.0
seaborn>=0.11.0
scipy>=1.7.0
scikit-learn>=0.24.0
```

### Install Dependencies
```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn
```

## 🚀 Usage

### Running the Analysis

1. **Clone the repository:**
```bash
git clone https://github.com/Mabdel-03/Day-et-al.-Comparison.git
cd Day-et-al.-Comparison
```

2. **Prepare your data:**
   - Place your MTAG output in `data/MTAG_results_current.txt`
   - Ensure reference data is in `data/MTAG_results_reference.txt`

3. **Run the Jupyter notebook:**
```bash
jupyter notebook mtag_gwas_analysis.ipynb
```

4. **Execute cells sequentially** to generate all visualizations and comparison metrics.

### Expected Output

The analysis generates:
- **6 high-resolution figures** (300 DPI PNG files)
- **2 results tables** (tab-delimited text files)
- **Comprehensive statistics** printed to console/notebook

## 📚 Methodology

### MTAG Analysis
MTAG (Multi-Trait Analysis of GWAS) increases statistical power by jointly analyzing multiple genetically correlated traits. The method:
1. Takes summary statistics from multiple GWAS
2. Estimates genetic correlations between traits
3. Performs meta-analysis accounting for sample overlap
4. Outputs trait-specific summary statistics with increased power

**Reference**: Turley et al. (2018) Multi-trait analysis of genome-wide association summary statistics using MTAG. *Nature Genetics*, 50(2), 229-237.

### Comparison Framework
Our comparison methodology evaluates:
1. **Replication**: Do significant findings replicate?
2. **Consistency**: Are effect sizes and directions consistent?
3. **Agreement**: How closely do results align across studies?

## 📖 Reference Study

**Day, F.R., Thompson, D.J., Helgason, H. et al.** (2018)  
Genomic analyses identify hundreds of variants associated with age at menarche and support a role for puberty timing in cancer risk.  
*Nature Communications* 9, 2606  
DOI: [10.1038/s41467-018-04930-1](https://doi.org/10.1038/s41467-018-04930-1)

## 📊 Data Sources

- **Current Analysis**: UK Biobank GWAS with BOLT-LMM + MTAG
- **Reference Data**: Day et al. (2018) - Available from publication supplementary materials
- **Genome Build**: GRCh37/hg19
- **SNP Count**: ~1.2M variants (post-QC)

## 🤝 Contributing

This repository is part of an ongoing research project. For questions or collaboration inquiries, please open an issue.

## 📝 Citation

If you use this analysis framework, please cite:

```bibtex
@misc{mtag_comparison_2025,
  author = {Abdelmoneum, Mahmoud},
  title = {MTAG Analysis Comparison with Day et al. (2018)},
  year = {2025},
  publisher = {GitHub},
  url = {https://github.com/Mabdel-03/Day-et-al.-Comparison}
}
```

And cite the original studies:

```bibtex
@article{day2018genomic,
  title={Genomic analyses identify hundreds of variants associated with age at menarche and support a role for puberty timing in cancer risk},
  author={Day, Felix R and Thompson, Deborah J and Helgason, Hannes and others},
  journal={Nature communications},
  volume={9},
  number={1},
  pages={2606},
  year={2018},
  publisher={Nature Publishing Group UK London}
}

@article{turley2018multi,
  title={Multi-trait analysis of genome-wide association summary statistics using MTAG},
  author={Turley, Patrick and Walters, Raymond K and Maghzian, Omeed and others},
  journal={Nature genetics},
  volume={50},
  number={2},
  pages={229--237},
  year={2018},
  publisher={Nature Publishing Group US New York}
}
```

## 📧 Contact

**Mahmoud Abdelmoneum**  
*Undergraduate Researcher*  
MIT - Tsai-Kellis Lab

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

**Last Updated**: January 2025  
**Status**: ✅ Active Development


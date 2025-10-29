# Setup and Deployment Instructions

## 🚀 Setting Up the GitHub Repository

### 1. Initialize Git Repository

```bash
cd /Users/mahmoudabdelmoneum/Desktop/MIT/UROPS/TsaiKellis_Reorganized/UKBB/GWAS/BOLT-LMM_MTAG

# Initialize git (if not already done)
git init

# Add all files
git add .

# Make initial commit
git commit -m "Initial commit: MTAG GWAS analysis comparison with Day et al. (2018)"
```

### 2. Connect to GitHub Repository

```bash
# Add remote repository
git remote add origin https://github.com/Mabdel-03/Day-et-al.-Comparison.git

# Push to GitHub
git branch -M main
git push -u origin main
```

## 📓 Creating a Gist for the Jupyter Notebook

### Option 1: Using GitHub Web Interface

1. Go to [https://gist.github.com/](https://gist.github.com/)
2. Sign in to your GitHub account
3. Click "New gist" or go directly to create page
4. Set filename: `mtag_gwas_analysis.ipynb`
5. Copy the entire contents of `mtag_gwas_analysis.ipynb`
6. Paste into the gist editor
7. Add description: "MTAG GWAS Analysis - Comparison with Day et al. (2018)"
8. Choose "Create public gist"
9. Copy the gist URL

### Option 2: Using GitHub CLI (gh)

```bash
# Install GitHub CLI if needed
brew install gh  # macOS
# or download from: https://cli.github.com/

# Authenticate
gh auth login

# Create gist
gh gist create mtag_gwas_analysis.ipynb --public --desc "MTAG GWAS Analysis - Comparison with Day et al. (2018)"

# This will output the gist URL
```

### Option 3: Using gist Command-Line Tool

```bash
# Install gist gem
gem install gist

# Configure with your GitHub token
gist --login

# Create gist
gist -p -d "MTAG GWAS Analysis - Comparison with Day et al. (2018)" mtag_gwas_analysis.ipynb

# This will output the gist URL
```

### 3. Update README with Gist Link

After creating the gist, update the README.md file:

```bash
# Edit README.md and replace YOUR_GIST_ID_HERE with actual gist ID
# The gist URL format is: https://gist.github.com/USERNAME/GIST_ID

# Example:
# 🔗 **[View Notebook Gist](https://gist.github.com/Mabdel-03/abc123def456)**
```

## 📦 Preparing Data for Repository

Due to file sizes, GWAS data files should NOT be committed to git. They are excluded via `.gitignore`.

### Recommended approach for sharing data:

1. **Zenodo** (recommended for research data):
   - Upload data files to [Zenodo](https://zenodo.org/)
   - Get DOI for your dataset
   - Add DOI to README

2. **GitHub Releases** (for smaller files):
   ```bash
   # Create a release and attach data files
   gh release create v1.0.0 data/*.txt --title "MTAG Results Data" --notes "Data files for analysis"
   ```

3. **External Storage** (e.g., Google Drive, Dropbox):
   - Upload data files
   - Get shareable link
   - Add link to `data/README.md`

## 🔧 Verifying the Setup

### Check Git Status
```bash
git status
git remote -v
```

### Test the Notebook
```bash
# Ensure you're in the correct directory
cd /Users/mahmoudabdelmoneum/Desktop/MIT/UROPS/TsaiKellis_Reorganized/UKBB/GWAS/BOLT-LMM_MTAG

# Install requirements
pip install -r requirements.txt

# Launch Jupyter
jupyter notebook mtag_gwas_analysis.ipynb

# Run all cells to verify everything works
```

### Verify Directory Structure
```bash
tree -L 2 -I '__pycache__|.ipynb_checkpoints'
```

Expected output:
```
.
├── LICENSE
├── README.md
├── SETUP.md
├── requirements.txt
├── .gitignore
├── mtag_gwas_analysis.ipynb
├── data/
│   ├── README.md
│   ├── MTAG_results_current.txt
│   └── MTAG_results_reference.txt
├── results/
│   ├── README.md
│   ├── figures/
│   └── tables/
├── scripts/
│   └── mtag_analysis.sh
└── No_PCs/
    └── [original MTAG files]
```

## 📝 Post-Setup Checklist

- [ ] Repository initialized and pushed to GitHub
- [ ] Notebook uploaded as public gist
- [ ] README.md updated with gist URL
- [ ] All figures generated and in `results/figures/`
- [ ] All tables generated and in `results/tables/`
- [ ] `.gitignore` preventing large data files from being committed
- [ ] `requirements.txt` includes all necessary packages
- [ ] LICENSE file included
- [ ] All README files created (root, data, results)
- [ ] Repository description updated on GitHub
- [ ] Topics/tags added to repository (gwas, mtag, bioinformatics, genetics)

## 🎯 Final GitHub Repository Settings

On GitHub.com, go to your repository settings and:

1. **Description**: "Correlational analysis between my MTAG GWAS results and Day et al. (2018)"
2. **Website**: Link to your gist
3. **Topics**: `gwas`, `mtag`, `genome-wide-association`, `bioinformatics`, `genetics`, `ukbb`, `jupyter-notebook`
4. **Social Preview**: Upload `results/figures/01_manhattan_genome_wide.png` as repository image

## 📧 Questions?

If you encounter any issues, refer to:
- [GitHub Docs](https://docs.github.com/)
- [Gist Documentation](https://docs.github.com/en/github/writing-on-github/editing-and-sharing-content-with-gists)
- [Jupyter Documentation](https://jupyter.org/documentation)


# Deployment Checklist for Day et al. Comparison Repository

## 🚀 Quick Deployment Guide

### Step 1: Push to GitHub (5 minutes)

```bash
# Navigate to directory
cd /Users/mahmoudabdelmoneum/Desktop/MIT/UROPS/TsaiKellis_Reorganized/UKBB/GWAS/BOLT-LMM_MTAG

# Initialize git
git init
git add .
git commit -m "Initial commit: Organized MTAG GWAS analysis comparison with Day et al. (2018)"

# Connect to GitHub
git remote add origin https://github.com/Mabdel-03/Day-et-al.-Comparison.git
git branch -M main

# Push
git push -u origin main
```

**Checklist:**
- [ ] Repository pushed successfully
- [ ] All files visible on GitHub
- [ ] .gitignore working (data files not uploaded)

### Step 2: Create Notebook Gist (2 minutes)

**Quick Method - Web Interface:**
1. [ ] Go to https://gist.github.com/
2. [ ] Click "New gist"
3. [ ] Filename: `mtag_gwas_analysis.ipynb`
4. [ ] Copy-paste entire notebook contents
5. [ ] Description: "MTAG GWAS Analysis - Comparison with Day et al. (2018)"
6. [ ] Click "Create public gist"
7. [ ] **Copy the gist URL** (format: `https://gist.github.com/USERNAME/GIST_ID`)

**OR Command Line:**
```bash
gh gist create mtag_gwas_analysis.ipynb --public --desc "MTAG GWAS Analysis - Comparison with Day et al. (2018)"
```

**Checklist:**
- [ ] Gist created
- [ ] Gist URL copied
- [ ] Gist is public

### Step 3: Update README with Gist Link (1 minute)

```bash
# Edit README.md, find line ~90:
# Replace: https://gist.github.com/YOUR_GIST_ID_HERE
# With: https://gist.github.com/YOUR_ACTUAL_USERNAME/YOUR_ACTUAL_GIST_ID

# Then commit and push
git add README.md
git commit -m "Add gist link to README"
git push
```

**Checklist:**
- [ ] README.md updated with actual gist link
- [ ] Changes committed and pushed

### Step 4: Configure Repository on GitHub.com (3 minutes)

**Repository Settings:**
1. [ ] Go to https://github.com/Mabdel-03/Day-et-al.-Comparison
2. [ ] Click "About" ⚙️ (top right)
   - [ ] Description: "Correlational analysis between my MTAG GWAS results and Day et al. (2018) - Nature Communications"
   - [ ] Website: [Your gist URL]
   - [ ] Topics: `gwas`, `mtag`, `genome-wide-association`, `bioinformatics`, `genetics`, `ukbb`, `jupyter-notebook`
   - [ ] Click "Save changes"

**Social Preview Image:**
3. [ ] Settings → Options → Social preview
4. [ ] Upload `results/figures/01_manhattan_genome_wide.png`

**Repository Details:**
- [ ] Default branch is `main`
- [ ] Repository is public
- [ ] License shows as MIT

## 📋 Verification Checklist

### Files on GitHub
- [ ] README.md displays properly
- [ ] LICENSE file present
- [ ] requirements.txt present
- [ ] .gitignore present
- [ ] SETUP.md present
- [ ] mtag_gwas_analysis.ipynb present
- [ ] data/ folder exists (but .txt files not uploaded)
- [ ] results/figures/ has 6 PNG files
- [ ] results/tables/ has 2 .txt files (may be too large for git)
- [ ] scripts/ has .sh file

### Gist
- [ ] Notebook renders properly in gist
- [ ] All cells visible
- [ ] Markdown cells formatted correctly
- [ ] Code syntax highlighted

### Documentation
- [ ] README.md renders properly
- [ ] Links in README work
- [ ] Gist link in README works
- [ ] Images display in README (if any)
- [ ] Code blocks formatted correctly

## 🎯 Optional Enhancements

### Add GitHub Badges to README
```markdown
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![DOI](https://img.shields.io/badge/DOI-10.1038%2Fs41467--018--04930--1-blue)](https://www.nature.com/articles/s41467-018-04930-1)
```

### Create Release
```bash
gh release create v1.0.0 \
  --title "Initial Release" \
  --notes "First complete version of MTAG comparison analysis"
```

### Pin Repository
- [ ] Pin this repository to your GitHub profile

### Share
- [ ] Share repository link with collaborators
- [ ] Add to lab documentation
- [ ] Include in presentations/papers

## 🔍 Testing

### Test Locally After Clone
```bash
# Clone your repo
git clone https://github.com/Mabdel-03/Day-et-al.-Comparison.git
cd Day-et-al.-Comparison

# Install dependencies
pip install -r requirements.txt

# Verify structure
ls -R

# Test notebook (if data available)
jupyter notebook mtag_gwas_analysis.ipynb
```

**Checklist:**
- [ ] Repository clones successfully
- [ ] Dependencies install without errors
- [ ] Directory structure intact
- [ ] Notebook opens in Jupyter

## ✅ Final Confirmation

Once all checkboxes are complete:

- [ ] Repository is public and accessible
- [ ] Gist is created and linked
- [ ] All documentation is in place
- [ ] No large data files in git history
- [ ] README displays beautifully
- [ ] Repository is ready to share!

## 📧 Next Steps

After deployment:
1. Share repository link with advisor/collaborators
2. Reference in your research documentation
3. Include in CV/portfolio
4. Consider writing a blog post about the analysis

---

**Estimated Total Time**: ~15 minutes  
**Difficulty**: Easy  
**Prerequisites**: GitHub account, git installed


# Quick Setup Guide for Your GitHub Pages Website

## 🎯 Complete This Checklist Before Publishing

### 1. Add Your Profile Picture ✅
- [ ] Add a professional headshot as `assets/images/profile.jpg`
- Recommended size: 400x400px or larger (square)
- High quality, professional appearance

### 2. Upload Your Papers (if available) 📄
- [ ] Add paper PDFs to `assets/pdf/`
- Update links in `_pages/publications.md`
- Update links in `_data/publications.yml`

Current placeholders:
- `assets/pdf/caffeine_middleware2025.pdf`
- `assets/pdf/theoremview_ecir2025.pdf`
- `assets/pdf/merit_isai2025.pdf`

### 3. Update Personal Information 📝
- [ ] Add office location in `_pages/contact.md`
- [ ] Add office hours in `_pages/contact.md` and `_pages/teaching.md`
- [ ] Update Google Scholar link (currently placeholder)
- [ ] Add ORCID if you have one
- [ ] Review and update all bio sections

### 4. Verify Links 🔗
- [ ] LinkedIn: https://www.linkedin.com/in/neilsharma11/ ✓
- [ ] GitHub: https://github.com/neil7 ✓
- [ ] Google Scholar: (needs to be added)
- [ ] Paper DOI links (currently placeholder)
- [ ] Code repository links (currently placeholder)

### 5. Content Review 📋
- [ ] Proofread all pages for typos
- [ ] Verify publication details (co-authors, venues, dates)
- [ ] Update any placeholder text
- [ ] Check that all internal links work
- [ ] Verify resume/CV is up to date

### 6. Optional Enhancements 🎨
- [ ] Set up Google Analytics (add tracking ID in `_config.yml`)
- [ ] Add slide decks from presentations
- [ ] Add project screenshots or diagrams
- [ ] Create a blog section (optional)
- [ ] Add favicon (optional)

---

## 🚀 Deployment Steps

### Step 1: Create GitHub Repository

```bash
# 1. Go to https://github.com/new
# 2. Repository name MUST be: neil7.github.io
# 3. Make it Public
# 4. DO NOT initialize with README, .gitignore, or license
```

### Step 2: Initialize Git and Push

```bash
# Navigate to your website directory
cd "/Users/neilsharma/Documents/University of Oregon/Website"

# Initialize git repository
git init

# Add all files
git add .

# Create first commit
git commit -m "Initial commit: Personal academic website"

# Add your GitHub repository as remote
git remote add origin https://github.com/neil7/neil7.github.io.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. Go to https://github.com/neil7/neil7.github.io
2. Click **Settings** tab
3. Scroll to **Pages** section (left sidebar)
4. Under **Source**:
   - Branch: `main`
   - Folder: `/ (root)`
5. Click **Save**

### Step 4: Wait for Deployment

- GitHub will automatically build your site
- Takes 2-5 minutes
- Check the **Actions** tab to see build progress
- Once complete, visit: https://neil7.github.io

---

## 🧪 Testing Locally Before Deployment

### Install Jekyll (First Time Only)

```bash
# Install Bundler if you don't have it
gem install bundler

# Install dependencies
cd "/Users/neilsharma/Documents/University of Oregon/Website"
bundle install
```

### Run Local Server

```bash
# Start Jekyll server
bundle exec jekyll serve

# View at: http://localhost:4000
```

### Make Changes and Test

1. Edit files
2. Save
3. Jekyll automatically rebuilds (watch for terminal output)
4. Refresh browser to see changes
5. Press `Ctrl+C` to stop server

---

## 📱 Testing Checklist

Before publishing, test these:

### Desktop
- [ ] Homepage loads correctly
- [ ] All navigation links work
- [ ] Publications page displays properly
- [ ] CV PDF opens
- [ ] External links open in new tab
- [ ] Images load (if added)

### Mobile
- [ ] Site is responsive on phone
- [ ] Navigation menu works
- [ ] Text is readable
- [ ] Links are tap-able

### Browsers
- [ ] Chrome/Edge
- [ ] Firefox
- [ ] Safari

---

## 🔄 Making Updates After Publishing

### Regular Update Workflow

```bash
# 1. Make your changes to files

# 2. Test locally
bundle exec jekyll serve
# View at http://localhost:4000

# 3. If everything looks good, commit
git add .
git commit -m "Update: description of changes"

# 4. Push to GitHub
git push origin main

# 5. Wait 2-5 minutes for GitHub Pages to rebuild
```

### Quick Updates (without local testing)

```bash
git add .
git commit -m "Quick update: description"
git push origin main
```

---

## 🎓 Academic Content Updates

### Adding a New Publication

1. **Add PDF** to `assets/pdf/your-paper.pdf`

2. **Update `_data/publications.yml`**:
```yaml
- title: "Your New Paper Title"
  authors: "Neil Sharma, Co-Author"
  venue: "Conference Name 2025"
  year: 2025
  status: "accepted"
  links:
    pdf: "assets/pdf/your-paper.pdf"
    code: "https://github.com/your-repo"
    doi: "10.1234/your-doi"
```

3. **Update `_bibliography/references.bib`**:
```bibtex
@inproceedings{sharma2025newpaper,
  title={Your New Paper Title},
  author={Sharma, Neil and Others},
  booktitle={Conference},
  year={2025}
}
```

4. **Update `_pages/publications.md`** (add a new section)

5. **Commit and push**:
```bash
git add .
git commit -m "Add new publication: Paper Title"
git push origin main
```

### Updating Your CV

```bash
# Replace the PDF
cp ~/path/to/new/cv.pdf "assets/pdf/Neil_Sharma_CV.pdf"

git add assets/pdf/Neil_Sharma_CV.pdf
git commit -m "Update CV"
git push origin main
```

---

## 🔧 Common Issues and Solutions

### Issue: Site not showing after push
**Solution**: Wait 5 minutes, check GitHub Actions tab for errors

### Issue: Images not loading
**Solution**: 
- Check file paths (case-sensitive!)
- Make sure images are in `assets/images/`
- Use relative paths: `../assets/images/file.jpg`

### Issue: Build fails
**Solution**: 
- Check GitHub Actions for error message
- Usually caused by syntax errors in YAML or markdown
- Test locally first: `bundle exec jekyll serve`

### Issue: Changes not appearing
**Solution**:
- Hard refresh browser (Cmd+Shift+R on Mac, Ctrl+Shift+R on Windows)
- Wait 5 minutes for GitHub Pages to rebuild
- Clear browser cache

---

## 📊 Analytics (Optional)

### Set Up Google Analytics

1. Go to https://analytics.google.com
2. Create a new property
3. Get your tracking ID (UA-XXXXXXXXX-X or G-XXXXXXXXXX)
4. Add to `_config.yml`:
```yaml
google_analytics: UA-XXXXXXXXX-X
```
5. Commit and push

---

## 🌐 Custom Domain (Optional)

If you want to use a custom domain (e.g., neilsharma.com):

1. **Buy domain** from registrar (Namecheap, Google Domains, etc.)

2. **Create CNAME file** in repository root:
```bash
echo "yourdomain.com" > CNAME
```

3. **Configure DNS** at your registrar:
```
Type: CNAME
Host: www
Value: neil7.github.io

Type: A
Host: @
Value: 185.199.108.153
Value: 185.199.109.153
Value: 185.199.110.153
Value: 185.199.111.153
```

4. **Update `_config.yml`**:
```yaml
url: "https://yourdomain.com"
```

5. **Push changes** and wait 24 hours for DNS propagation

---

## 📞 Need Help?

- **Jekyll Documentation**: https://jekyllrb.com/docs/
- **GitHub Pages Docs**: https://docs.github.com/en/pages
- **Markdown Guide**: https://www.markdownguide.org/

---

## ✅ Pre-Launch Final Checklist

Right before making your repository public:

- [ ] Profile photo added
- [ ] All personal info updated
- [ ] Typos fixed
- [ ] Links tested
- [ ] CV is current
- [ ] Site tested locally
- [ ] Site works on mobile
- [ ] Papers uploaded (or remove dead links)
- [ ] Contact info is correct
- [ ] Google Scholar link added

**Ready to launch?** Follow the deployment steps above!

---

**Good luck with your website! 🚀**

If you have questions, refer to the main `README.md` or reach out for help.


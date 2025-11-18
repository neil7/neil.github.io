# 🚀 Quick Deployment Guide

Your modern, clean portfolio website is ready! Follow these simple steps.

---

## ⚡ 3-Step Deployment

### Step 1: Add Your Photo (REQUIRED)

```bash
# Add your professional headshot as:
# assets/images/profile.jpg
#
# Requirements:
# - Square aspect ratio (e.g., 400x400px)
# - Professional quality
# - JPG or PNG format
```

### Step 2: Push to GitHub

```bash
cd "/Users/neilsharma/Documents/University of Oregon/Website"

# Initialize git (if not done already)
git init

# Add all files
git add .

# Commit
git commit -m "Modern portfolio website - clean design"

# Add remote repository
git remote add origin https://github.com/neil7/neil7.github.io.git

# Push
git push -u origin main
```

> If you get an error that the remote already exists, just do:
> ```bash
> git push origin main
> ```

### Step 3: Enable GitHub Pages

1. Go to: **https://github.com/neil7/neil7.github.io**
2. Click **Settings** (top right)
3. Click **Pages** (left sidebar)
4. Under **Source**:
   - Branch: **main**
   - Folder: **/ (root)**
5. Click **Save**

**✅ Your site will be live in 2-5 minutes at: https://neil7.github.io**

---

## 🎨 What You Have Now

### Modern Design Features

✨ **Inspired by**:
- https://nihal2704.github.io/Portfolio/
- https://shistuu.github.io/

✅ **Features**:
- Single-page layout with smooth scrolling
- Clean, professional design
- Fully mobile-responsive
- Fast loading (no heavy frameworks)
- Easy to update (pure HTML)

### Your Bio (As Requested)

```
I am a first year PhD student at the University of Oregon (UO) advised by 
Prof. Suyash Gupta. I am studying Federated Learning and privacy-preserving 
techniques in federated learning, especially using Differential Privacy. 
Before joining UO, I worked at Cisco as a Production Engineer on the Webex 
team, and completed a research fellowship at ISRO.
```

---

## 📋 Pre-Launch Checklist

### Must Do:
- [ ] Add profile photo (`assets/images/profile.jpg`)
- [ ] Test the site locally (open `index.html` in browser)
- [ ] Review all personal information
- [ ] Check that your CV is the latest version

### Should Do:
- [ ] Add Google Scholar link (currently placeholder)
- [ ] Update office location in Contact section
- [ ] Add paper PDFs if available
- [ ] Test on mobile phone after deployment

---

## 🧪 Test Locally First

Before pushing to GitHub, test locally:

### Option 1: Open in Browser

```bash
# Just open the file
open index.html

# Or double-click index.html
```

### Option 2: Use Local Server

```bash
# Python 3
python3 -m http.server 8000

# Then visit: http://localhost:8000
```

---

## 🔄 Making Updates Later

Super easy! Just edit and push:

```bash
# 1. Edit files (e.g., update bio in index.html)

# 2. Commit and push
git add .
git commit -m "Update bio"
git push

# 3. Wait 2-5 minutes for GitHub to rebuild
```

---

## 📝 Quick Edits

### Update Your Bio

Edit `index.html`, search for `hero-description`:

```html
<p class="hero-description">
    <!-- Your bio goes here -->
</p>
```

### Add a Publication

Search for `publications-list` in `index.html` and add:

```html
<div class="publication-item">
    <div class="pub-year">2025</div>
    <div class="pub-content">
        <h3 class="pub-title">Your Paper Title</h3>
        <p class="pub-authors"><strong>Neil Sharma</strong>, Co-Authors</p>
        <p class="pub-venue">Conference Name</p>
        <p class="pub-abstract">Abstract here...</p>
        <div class="pub-links">
            <a href="assets/pdf/paper.pdf" class="pub-link">
                <i class="fas fa-file-pdf"></i> PDF
            </a>
        </div>
    </div>
</div>
```

### Change Colors

Edit `assets/css/style.css` at line ~15:

```css
:root {
    --primary-color: #2563eb;     /* Change this! */
    --secondary-color: #1e40af;   /* And this! */
}
```

---

## 🎯 What's Different from Before

### Old Version (Jekyll/Markdown)
- ❌ Required Jekyll setup
- ❌ Complex build process
- ❌ Multiple markdown files
- ❌ Harder to customize

### New Version (HTML)
- ✅ Pure HTML/CSS/JS
- ✅ No build process needed
- ✅ Single file to edit
- ✅ Easy to customize
- ✅ Modern, clean design

---

## 📱 Mobile Preview

After deployment, test on your phone:
1. Visit https://neil7.github.io
2. Check navigation menu works
3. Test smooth scrolling
4. Verify all sections display correctly

---

## 🐛 Common Issues

### Issue: "Profile image not found"
**Solution**: Make sure `assets/images/profile.jpg` exists

### Issue: "Page not updating after push"
**Solution**: 
- Wait 5 minutes
- Hard refresh: Cmd+Shift+R (Mac) or Ctrl+Shift+R (Windows)
- Check GitHub Actions tab for errors

### Issue: "Navigation not working"
**Solution**: Make sure `assets/js/main.js` is in the repository

---

## ✅ You're Done When...

- [ ] Profile photo is visible
- [ ] All sections scroll smoothly
- [ ] Links work (email, GitHub, LinkedIn)
- [ ] CV downloads successfully
- [ ] Site looks good on mobile
- [ ] No broken links or images

---

## 🌟 Next Steps After Launch

1. **Share your website**:
   - Add to LinkedIn profile
   - Include in email signature
   - Share on Twitter/X

2. **Keep it updated**:
   - Add publications as they're accepted
   - Update CV every semester
   - Add new projects

3. **Monitor traffic** (optional):
   - Add Google Analytics
   - Track visitor stats

---

## 📞 Need Help?

- **Documentation**: See `README.md`
- **Email**: neilshar@uoregon.edu
- **GitHub Issues**: Report problems on GitHub

---

## 🎉 Ready to Deploy!

Everything is set up. Just:
1. Add your photo
2. Push to GitHub  
3. Enable GitHub Pages

**Your modern portfolio will be live at https://neil7.github.io!**

---

Good luck! 🚀


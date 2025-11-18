# Neil Sharma - Academic Portfolio Website

Modern, clean portfolio website for Neil Sharma, PhD Student at University of Oregon.

🌐 **Live Site**: [https://neil7.github.io](https://neil7.github.io)

---

## ✨ Features

- **Modern Single-Page Design** - Smooth scrolling sections
- **Fully Responsive** - Works perfectly on desktop, tablet, and mobile
- **Clean & Professional** - Inspired by top academic portfolios
- **Fast Loading** - Optimized for performance
- **Easy to Update** - Simple HTML structure, no complex build process

---

## 🚀 Quick Setup

### 1. Add Your Profile Photo

```bash
# Add your professional headshot
# File: assets/images/profile.jpg
# Recommended: 400x400px or larger, square aspect ratio
```

### 2. Push to GitHub

```bash
cd "/Users/neilsharma/Documents/University of Oregon/Website"

# Initialize git if not already done
git init

# Add files
git add .
git commit -m "Modern portfolio website"

# Add remote (if not already added)
git remote add origin https://github.com/neil7/neil7.github.io.git

# Push to GitHub
git push -u origin main
```

### 3. GitHub Pages Setup

1. Go to your repository: https://github.com/neil7/neil7.github.io
2. Go to **Settings** → **Pages**
3. Under **Source**, select: **main branch** and **/ (root)**
4. Click **Save**
5. Wait 2-5 minutes

**Your site will be live at: https://neil7.github.io**

---

## 📁 File Structure

```
neil7.github.io/
├── index.html                  # Main website (single page)
├── assets/
│   ├── css/
│   │   └── style.css          # All styling
│   ├── js/
│   │   └── main.js            # Smooth scrolling & interactions
│   ├── pdf/
│   │   └── Neil_Sharma_CV.pdf # Your CV
│   └── images/
│       └── profile.jpg         # ⚠️ ADD YOUR PHOTO
├── _data/                      # (Optional) Structured data
├── _bibliography/              # (Optional) References
└── README.md                   # This file
```

---

## 🎨 What's Included

### Sections

1. **Hero** - Eye-catching introduction with your bio
2. **About** - Extended biography and research interests
3. **Research** - Current and past research projects
4. **Publications** - All 4 papers with abstracts and links
5. **Experience** - Timeline of work and research experience
6. **Teaching** - TA position and topics taught
7. **Contact** - Contact information and social links

### Design Features

- ✅ Smooth scrolling navigation
- ✅ Mobile-responsive menu
- ✅ Animated sections on scroll
- ✅ Professional color scheme (blue/white)
- ✅ Font Awesome icons
- ✅ Google Fonts (Poppins & Roboto)
- ✅ Back-to-top button
- ✅ Active navigation highlighting
- ✅ Hover effects and transitions

---

## ✏️ How to Update Content

### Update Your Bio

Edit `index.html`, find the hero section:

```html
<p class="hero-description">
    <!-- Update your bio here -->
</p>
```

### Add a New Publication

Find the publications section in `index.html`:

```html
<div class="publication-item">
    <div class="pub-year">2025</div>
    <div class="pub-content">
        <h3 class="pub-title">Your New Paper Title</h3>
        <!-- Add details -->
    </div>
</div>
```

### Update Your CV

Simply replace the file:

```bash
cp /path/to/new/cv.pdf assets/pdf/Neil_Sharma_CV.pdf
git add assets/pdf/Neil_Sharma_CV.pdf
git commit -m "Update CV"
git push
```

### Change Colors

Edit `assets/css/style.css` at the top:

```css
:root {
    --primary-color: #2563eb;     /* Main blue color */
    --secondary-color: #1e40af;   /* Darker blue */
    /* Change these to your preferred colors */
}
```

---

## 📱 Testing

### Test Locally

Since this is pure HTML/CSS/JS, just open the file:

```bash
# Option 1: Open directly in browser
open index.html

# Option 2: Use a simple local server
python3 -m http.server 8000
# Then visit: http://localhost:8000
```

### Test on Mobile

1. Push to GitHub
2. Wait for deployment
3. Visit on your phone: https://neil7.github.io

---

## 🎯 Before Going Live Checklist

- [ ] **Add profile photo** (`assets/images/profile.jpg`) - REQUIRED
- [ ] Update office location in Contact section
- [ ] Add Google Scholar link (currently placeholder)
- [ ] Test all links work
- [ ] Proofread all content
- [ ] Test on mobile device
- [ ] Optional: Add paper PDFs if available

---

## 🔄 Making Updates

```bash
# 1. Edit files (index.html, CSS, etc.)

# 2. Commit and push
git add .
git commit -m "Description of changes"
git push

# 3. GitHub Pages auto-rebuilds in 2-5 minutes
```

---

## 🎨 Customization Tips

### Add a New Section

1. Add HTML in `index.html`:
```html
<section id="new-section" class="section">
    <div class="container">
        <h2 class="section-title">New Section</h2>
        <!-- Your content -->
    </div>
</section>
```

2. Add to navigation:
```html
<li class="nav-item"><a href="#new-section" class="nav-link">New Section</a></li>
```

### Change Font

Edit `index.html` in the `<head>`:

```html
<link href="https://fonts.googleapis.com/css2?family=YourFont:wght@300;400;600&display=swap" rel="stylesheet">
```

Then update CSS:

```css
:root {
    --font-primary: 'YourFont', sans-serif;
}
```

---

## 🌐 External Resources Used

- **Font Awesome** - Icons (https://fontawesome.com)
- **Google Fonts** - Poppins & Roboto
- **Pure HTML/CSS/JS** - No frameworks, no build process!

---

## 📊 Your Content Summary

### Publications
- ✅ Caffeine (Middleware 2025)
- ✅ TheoremView (ECIR 2025)
- ✅ MERIT (ISAI 2025)
- ✅ DIVERGEMENT (AusDM 2025 - under review)

### Experience
- 🎓 PhD Student - University of Oregon (2023-Present)
- 🔬 Research Fellow - ISRO (2023)
- 💼 Production Engineer - Cisco (2021-2022)
- 📊 ML Engineer - Chubb (2020-2021)

### Links
- 📧 Email: neilshar@uoregon.edu
- 💻 GitHub: https://github.com/neil7
- 💼 LinkedIn: https://www.linkedin.com/in/neilsharma11/
- 🎓 Google Scholar: [Add your link]

---

## 🐛 Troubleshooting

### Profile image not showing

- Make sure file is named exactly `profile.jpg`
- Check it's in `assets/images/`
- Try clearing browser cache (Cmd/Ctrl + Shift + R)

### Navigation not working on mobile

- Check that `assets/js/main.js` is loaded
- Look for JavaScript errors in browser console (F12)

### Changes not appearing after push

- Wait 5 minutes for GitHub Pages to rebuild
- Hard refresh: Cmd/Ctrl + Shift + R
- Check GitHub Actions tab for build errors

---

## 📞 Support

- **GitHub Issues**: https://github.com/neil7/neil7.github.io/issues
- **Email**: neilshar@uoregon.edu

---

## 📝 License

This website design is free to use. Content © Neil Sharma.

---

## 🎓 About

**Neil Sharma**  
PhD Student in Computer Science  
University of Oregon | Distopia Lab  
Research: Privacy-Preserving Federated Learning

---

**Last Updated**: November 2024

**Template Version**: 2.0 (Modern Single-Page Design)

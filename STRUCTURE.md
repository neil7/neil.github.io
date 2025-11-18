# Website Directory Structure

Complete file structure for neil7.github.io

```
neil7.github.io/
│
├── 📄 index.md                      # Homepage with profile and introduction
├── 📄 _config.yml                   # Jekyll site configuration
├── 📄 Gemfile                       # Ruby dependencies
├── 📄 .gitignore                    # Git ignore rules
│
├── 📄 README.md                     # Complete documentation
├── 📄 SETUP_GUIDE.md               # Step-by-step deployment guide
├── 📄 NEXT_STEPS.md                # Quick start and checklist
├── 📄 STRUCTURE.md                 # This file - directory overview
├── 📄 CNAME.example                # Custom domain template (optional)
│
├── 📁 _pages/                       # Individual website pages
│   ├── 📄 about.md                 # About me - academic journey
│   ├── 📄 research.md              # Research projects and interests
│   ├── 📄 publications.md          # Publications list with details
│   ├── 📄 experience.md            # Work and research experience
│   ├── 📄 teaching.md              # Teaching experience and philosophy
│   └── 📄 contact.md               # Contact information
│
├── 📁 _data/                        # Structured data files
│   ├── 📄 publications.yml         # Publications database (YAML)
│   └── 📄 projects.yml             # Research projects database (YAML)
│
├── 📁 _bibliography/                # Academic references
│   └── 📄 references.bib           # BibTeX bibliography file
│
└── 📁 assets/                       # Static assets
    ├── 📁 pdf/                      # PDF files
    │   └── 📄 Neil_Sharma_CV.pdf   # Your CV/Resume ✅
    │
    ├── 📁 images/                   # Images and photos
    │   ├── 📄 README.md            # Image upload instructions
    │   └── 📷 profile.jpg          # ⚠️  ADD YOUR PHOTO HERE
    │
    └── 📁 css/                      # Stylesheets
        └── 📄 custom.css           # Custom styles and colors
```

---

## 📊 File Count Summary

- **Core Configuration**: 2 files (\_config.yml, Gemfile)
- **Content Pages**: 7 files (index + 6 pages)
- **Data Files**: 3 files (2 YAML + 1 BibTeX)
- **Documentation**: 4 files (README, guides)
- **Assets**: 3 files (CV, CSS, image README)

**Total**: 19 files ready for deployment

---

## 📝 File Descriptions

### Root Level Files

| File | Purpose | Status |
|------|---------|--------|
| `index.md` | Homepage with profile and introduction | ✅ Ready |
| `_config.yml` | Jekyll configuration and site metadata | ✅ Ready |
| `Gemfile` | Ruby dependencies for Jekyll | ✅ Ready |
| `.gitignore` | Files to exclude from Git | ✅ Ready |
| `README.md` | Main documentation | ✅ Ready |
| `SETUP_GUIDE.md` | Deployment instructions | ✅ Ready |
| `NEXT_STEPS.md` | Quick start guide | ✅ Ready |
| `STRUCTURE.md` | This directory overview | ✅ Ready |
| `CNAME.example` | Custom domain template | ⚠️ Optional |

### Content Pages (_pages/)

| File | Purpose | Status |
|------|---------|--------|
| `about.md` | Extended biography and background | ✅ Ready |
| `research.md` | Research projects and areas | ✅ Ready |
| `publications.md` | Publication list with 4 papers | ✅ Ready |
| `experience.md` | Industry and research experience | ✅ Ready |
| `teaching.md` | Teaching experience and philosophy | ✅ Ready |
| `contact.md` | Contact information and social links | ✅ Ready |

### Data Files

| File | Purpose | Status |
|------|---------|--------|
| `_data/publications.yml` | Structured publication data | ✅ Ready |
| `_data/projects.yml` | Research projects database | ✅ Ready |
| `_bibliography/references.bib` | BibTeX references | ✅ Ready |

### Assets

| File | Purpose | Status |
|------|---------|--------|
| `assets/pdf/Neil_Sharma_CV.pdf` | Your curriculum vitae | ✅ Copied |
| `assets/images/profile.jpg` | Profile photo | ⚠️ **NEEDS ADDING** |
| `assets/css/custom.css` | Custom styling | ✅ Ready |

---

## ⚠️ Action Required

### Must Add Before Launch:
1. **Profile Photo**: `assets/images/profile.jpg`
   - Recommended: 400x400px or larger
   - Format: JPG or PNG
   - Professional headshot

### Optional (Can Add Later):
- Paper PDFs in `assets/pdf/`
- Additional images in `assets/images/`
- Slide decks in `assets/pdf/`
- Research diagrams in `assets/images/`

---

## 🔍 What Each Section Does

### Homepage (index.md)
- Hero section with photo and bio
- Research interests
- Recent news
- Quick links to profiles
- CV download button

### About Page
- Extended biography (250 words)
- Academic journey timeline
- Research philosophy
- Industry experience highlights
- Personal interests

### Research Page
- Current research (Caffeine project)
- Research areas (4 main areas)
- Past projects (6 projects)
- Collaboration interests
- Future directions

### Publications Page
- 4 publications with full details:
  1. Caffeine - Middleware 2025 DS
  2. TheoremView - ECIR 2025
  3. MERIT - ISAI 2025
  4. DIVERGEMENT - AusDM 2025 (under review)
- Each with: abstract, keywords, download links

### Experience Page
- Research positions (3 positions)
- Industry experience (2 companies)
- Teaching assistant role
- Technical skills list
- Awards and certifications

### Teaching Page
- Current TA position
- Topics taught (Git, Docker, CI/CD)
- Teaching philosophy
- Lab materials and resources
- Student support information
- Future teaching goals

### Contact Page
- Email and office location
- Professional profiles
- Research inquiry categories
- Office hours
- FAQ section
- Response expectations

---

## 📦 What Gets Deployed

When you push to GitHub, these files go live:

### Included in Deployment:
✅ All content files (\_pages/\*.md)  
✅ Configuration (\_config.yml)  
✅ Data files (\_data/\*.yml)  
✅ Assets (images, PDFs, CSS)  
✅ Bibliography (references.bib)  
✅ Homepage (index.md)  

### Excluded from Deployment:
❌ Documentation files (README.md, guides)  
❌ Development files (Gemfile.lock, \_site/)  
❌ System files (.DS_Store, etc.)  
❌ Editor files (.vscode/, etc.)  

See `.gitignore` for complete exclusion list.

---

## 🎨 Customization Points

Easy things you can customize:

1. **Colors**: Edit `assets/css/custom.css`
   ```css
   :root {
     --primary-color: #0066cc;  /* Change this */
     --secondary-color: #003366; /* And this */
   }
   ```

2. **Navigation**: Edit `_config.yml`
   ```yaml
   header_pages:
     - _pages/about.md
     - _pages/research.md
     # Add or remove pages here
   ```

3. **Social Links**: Edit `_config.yml`
   ```yaml
   github_username: neil7
   linkedin_username: neilsharma11
   ```

4. **Content**: Just edit the markdown files in `_pages/`

---

## 📈 Site Growth Plan

As your career progresses, you can add:

### Short Term (Next 3 Months)
- [ ] Add paper PDFs as they're accepted
- [ ] Update CV regularly
- [ ] Add presentation slides
- [ ] Update recent news section

### Medium Term (6-12 Months)
- [ ] Add blog section for research insights
- [ ] Create project showcase with screenshots
- [ ] Add student testimonials (if teaching)
- [ ] Set up Google Analytics

### Long Term (1+ Years)
- [ ] Add research group page (if you start a group)
- [ ] Create resources/datasets section
- [ ] Add photo gallery from conferences
- [ ] Launch custom domain

---

## 🔄 Maintenance Schedule

Recommended update frequency:

| Item | Frequency | Next Update |
|------|-----------|-------------|
| Publications | Immediately upon acceptance | When needed |
| CV | Every semester | Every 4-6 months |
| Recent News | Monthly | 1st of each month |
| Teaching Info | Each semester | Start of term |
| Research Page | Quarterly | Every 3 months |
| Contact Info | As needed | When it changes |

---

## 📏 Size Estimates

Approximate file sizes (for reference):

- Total website: < 5 MB (very lightweight!)
- Each page: 5-15 KB (fast loading)
- CV PDF: ~100-500 KB
- Profile image: ~50-200 KB (recommended)
- Paper PDFs: ~500 KB - 2 MB each

Your site will load very fast! ⚡

---

## ✅ Quality Checklist

All files have:
- [x] Proper YAML front matter
- [x] Consistent formatting
- [x] Professional content
- [x] Working internal links
- [x] Responsive design
- [x] SEO optimization
- [x] Clean, readable code

---

## 🎯 Ready for Deployment!

All structural elements are in place. Just add your photo and deploy!

**Next**: See `NEXT_STEPS.md` for deployment instructions.


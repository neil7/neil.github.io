# Neil Sharma - Academic Website

Personal academic website for Neil Sharma, PhD student in Computer Science at University of Oregon.

🌐 **Live Site**: [https://neil7.github.io](https://neil7.github.io)

---

## About

This website showcases my research in privacy-preserving federated learning, machine unlearning, and natural language processing. Built with Jekyll and hosted on GitHub Pages.

---

## 🚀 Quick Start

### Prerequisites

- Ruby (version 2.7 or higher)
- Bundler gem
- Git

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/neil7/neil7.github.io.git
   cd neil7.github.io
   ```

2. **Install dependencies**
   ```bash
   bundle install
   ```

3. **Run locally**
   ```bash
   bundle exec jekyll serve
   ```

4. **View in browser**
   Open [http://localhost:4000](http://localhost:4000)

---

## 📁 Repository Structure

```
neil7.github.io/
├── _config.yml              # Site configuration
├── index.md                 # Homepage
├── _pages/                  # Individual pages
│   ├── about.md            # About me
│   ├── research.md         # Research projects
│   ├── publications.md     # Publications list
│   ├── experience.md       # Work experience
│   ├── teaching.md         # Teaching experience
│   └── contact.md          # Contact information
├── _data/                   # Structured data files
│   ├── publications.yml    # Publications data
│   └── projects.yml        # Projects data
├── _bibliography/           # BibTeX references
│   └── references.bib      # Bibliography file
├── assets/                  # Static assets
│   ├── pdf/                # PDF files (CV, papers)
│   ├── images/             # Images
│   └── css/                # Custom stylesheets
├── Gemfile                  # Ruby dependencies
├── .gitignore              # Git ignore rules
└── README.md               # This file
```

---

## 🛠️ Setup for GitHub Pages

### Step 1: Create GitHub Repository

1. Go to [GitHub](https://github.com) and create a new repository
2. Name it **exactly**: `neil7.github.io` (replace `neil7` with your GitHub username)
3. Make it public
4. Don't initialize with README (we already have one)

### Step 2: Push Your Website

```bash
# Initialize git (if not already done)
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit: Academic website"

# Add remote repository
git remote add origin https://github.com/neil7/neil7.github.io.git

# Push to GitHub
git push -u origin main
```

If your default branch is `master` instead of `main`, use:
```bash
git push -u origin master
```

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** > **Pages**
3. Under **Source**, select branch `main` (or `master`) and folder `/ (root)`
4. Click **Save**
5. Wait 2-5 minutes for deployment
6. Your site will be live at `https://neil7.github.io`

---

## 📝 Updating Content

### Adding a New Publication

1. **Edit `_data/publications.yml`**:
   ```yaml
   - title: "Your Paper Title"
     authors: "Neil Sharma and Co-Authors"
     venue: "Conference Name"
     year: 2025
     status: "accepted"
     links:
       pdf: "assets/pdf/paper.pdf"
       code: "https://github.com/..."
   ```

2. **Edit `_bibliography/references.bib`**:
   ```bibtex
   @inproceedings{key2025,
     title={Your Paper Title},
     author={Sharma, Neil and Others},
     booktitle={Conference},
     year={2025}
   }
   ```

3. **Add PDF** to `assets/pdf/`

### Updating Your CV

1. Replace `assets/pdf/Neil_Sharma_CV.pdf` with your updated CV
2. Commit and push changes

### Adding Images

1. Add images to `assets/images/`
2. Reference in markdown: `![Alt text](../assets/images/photo.jpg)`

### Modifying Pages

Edit files in `_pages/` directory. Each page uses markdown with YAML front matter:

```markdown
---
layout: page
title: Page Title
permalink: /page-url/
---

Your content here...
```

---

## 🎨 Customization

### Changing Colors

Edit `assets/css/custom.css` to modify the color scheme:

```css
:root {
  --primary-color: #0066cc;
  --secondary-color: #003366;
  --accent-color: #00a8e8;
}
```

### Modifying Navigation

Edit `_config.yml` to change navigation menu:

```yaml
header_pages:
  - _pages/about.md
  - _pages/research.md
  - _pages/publications.md
  - _pages/experience.md
  - _pages/teaching.md
  - _pages/contact.md
```

### Adding Google Analytics

In `_config.yml`, uncomment and add your tracking ID:

```yaml
google_analytics: UA-XXXXXXXXX-X
```

---

## 📚 Adding Blog Posts (Optional)

To add a blog section:

1. Create `_posts/` directory
2. Add posts with naming: `YYYY-MM-DD-title.md`
3. Add blog link to navigation

Example post:

```markdown
---
layout: post
title: "My First Blog Post"
date: 2024-11-18
categories: research
---

Your blog content here...
```

---

## 🔧 Troubleshooting

### Site not loading after push

- Wait 2-5 minutes for GitHub Pages to build
- Check GitHub Actions tab for build errors
- Ensure repository name is exactly `username.github.io`

### Images not showing

- Check file paths (case-sensitive on Linux/Mac)
- Ensure images are in `assets/images/`
- Use relative paths: `../assets/images/file.jpg`

### Jekyll build errors locally

```bash
# Update dependencies
bundle update

# Clear cache and rebuild
bundle exec jekyll clean
bundle exec jekyll serve
```

### Ruby version issues

Use a Ruby version manager like `rbenv` or `rvm`:

```bash
# Install rbenv
brew install rbenv

# Install Ruby 3.0+
rbenv install 3.0.0
rbenv local 3.0.0
```

---

## 📋 TODO: Before Going Live

- [ ] Add professional profile photo (`assets/images/profile.jpg`)
- [ ] Update all placeholder links (Google Scholar, paper PDFs)
- [ ] Add your actual papers to `assets/pdf/`
- [ ] Update office hours and office location in `_pages/contact.md`
- [ ] Set up Google Analytics (optional)
- [ ] Test all internal links
- [ ] Test on mobile devices
- [ ] Add any additional co-authors to publications
- [ ] Update social media links with actual profiles
- [ ] Proofread all content

---

## 🚢 Deployment Workflow

### Regular Updates

```bash
# Make your changes to files
git add .
git commit -m "Description of changes"
git push origin main
```

GitHub Pages will automatically rebuild your site in 2-5 minutes.

### Testing Before Deployment

Always test locally first:

```bash
bundle exec jekyll serve
# Test at http://localhost:4000
# If looks good, then push to GitHub
```

---

## 📄 License

This website template is free to use. Content is © Neil Sharma.

---

## 🤝 Contributing

If you find any issues or have suggestions:
1. Open an issue on GitHub
2. Submit a pull request
3. Email me at neilshar@uoregon.edu

---

## 📞 Contact

**Neil Sharma**  
PhD Student, Computer Science  
University of Oregon  
Email: neilshar@uoregon.edu  
Website: [https://neil7.github.io](https://neil7.github.io)

---

## 🙏 Acknowledgments

- Built with [Jekyll](https://jekyllrb.com/)
- Hosted on [GitHub Pages](https://pages.github.com/)
- Inspired by academic websites from [academicpages](https://academicpages.github.io/) and similar templates

---

**Last Updated**: November 2024


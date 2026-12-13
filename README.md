# 💼 Personal Portfolio Website

A fully responsive personal portfolio website built using HTML, CSS, and JavaScript, designed to showcase my skills, projects, and professional background as a B.Tech Computer Science graduate.

🔗 **Live Demo (AWS CloudFront, HTTPS):** https://d39o7s61e71qb2.cloudfront.net
🔗 **Also on GitHub Pages:** https://saikiran58ravula.github.io/portfolio-website/

## 📌 Overview

This portfolio highlights my work in software development, UI/UX design, and machine learning. It features a clean, modern interface with smooth navigation, interactive sections, and a functional contact form, built entirely from scratch without any front-end frameworks.

## ✨ Features

- 🎨 Clean, modern UI with custom design and animations
- 📱 Fully responsive layout, optimized for mobile, tablet, and desktop
- 🍔 Mobile slide-in navigation menu
- 🗂️ Interactive tabbed sections (Skills / Experience / Education)
- 🖼️ Dynamic portfolio/work showcase with hover effects
- 📩 Functional contact form integrated with Google Sheets (via Apps Script)
- ⚡ Smooth scroll behavior and hover transitions throughout
- ☁️ Deployed on AWS with a private S3 bucket behind CloudFront (see below)

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure & semantic markup |
| CSS3 | Styling, layout (Flexbox/Grid), responsive design |
| JavaScript | Interactivity: tab switching, mobile menu, form handling |
| Font Awesome | Icons |
| Google Apps Script | Contact form backend (Google Sheets integration) |
| AWS S3 | Private storage for the static site files |
| AWS CloudFront | CDN, HTTPS, HTTP-to-HTTPS redirect |
| CloudFront OAC | Lets only CloudFront read the private bucket |
| AWS CLI | Deployment and cache invalidation |

## ☁️ AWS Deployment Architecture

```
Visitor → CloudFront (CDN + HTTPS) → Origin Access Control (OAC) → Private S3 bucket
```

- **S3:** private bucket `saikiran-portfolio-site-2026` (region `ap-southeast-2`) with **Block Public Access ON**, ACLs disabled, versioning and SSE-S3 encryption enabled.
- **CloudFront:** serves the site globally, redirects HTTP to HTTPS, uses `index.html` as the default root object, supports HTTP/2 and HTTP/3.
- **OAC (Origin Access Control):** the bucket policy allows `s3:GetObject` only for this CloudFront distribution, so the bucket is never publicly exposed.
- **HTTPS:** uses CloudFront's default `*.cloudfront.net` certificate.

### ✅ Verification

```bash
# Site served through CloudFront over HTTPS
curl -I https://d39o7s61e71qb2.cloudfront.net
# → HTTP/2 200, via: CloudFront

# HTTP redirects to HTTPS
curl -I http://d39o7s61e71qb2.cloudfront.net
# → 301 Moved Permanently, Location: https://...

# Direct access to the bucket is blocked
curl -I "https://saikiran-portfolio-site-2026.s3.ap-southeast-2.amazonaws.com/index.html"
# → 403 Forbidden
```

<!-- Add screenshots of the three outputs above here, e.g.:
![CloudFront 200](screenshots/cloudfront-200.png)
![HTTP to HTTPS redirect](screenshots/redirect-301.png)
![Direct S3 403](screenshots/s3-403.png)
-->

### 🚀 Deploying updates

```bash
aws s3 sync . s3://saikiran-portfolio-site-2026 \
  --exclude ".git/*" \
  --exclude "README.md" \
  --delete

aws cloudfront create-invalidation \
  --distribution-id <DISTRIBUTION_ID> \
  --paths "/*"
```

The invalidation clears CloudFront's edge cache so visitors see the new files immediately.

## 📂 Project Structure

```
portfolio-website/
│
├── index.html                 # Main HTML file
├── style.css                  # Stylesheet
├── script.js                  # JavaScript
├── *.png / *.jpeg             # Profile photos, project images, logo
├── SAIKIRANRESUME.final.pdf   # Downloadable resume
└── README.md
```

## 🚀 Sections

- **Home:** Introduction with profile image and short tagline
- **About:** Background, skills, experience, and education in tabbed view
- **Services:** Overview of UI/UX, Web Design, and App Design offerings
- **Portfolio:** Showcase of key projects with hover overlays
- **Contact:** Contact details, social links, downloadable resume, and live contact form

## 📋 Featured Projects (linked from Portfolio section)

- **Breast Cancer Segmentation:** Deep learning model using U-Net & TensorFlow for tumor detection in medical imaging
- **Talking Dictionary:** Python (Tkinter) desktop app with text-to-speech word lookup

## ⚙️ Getting Started

To run this project locally:

```bash
git clone https://github.com/Saikiran58ravula/portfolio-website.git
cd portfolio-website
```

Then open `index.html` in your browser, or serve it locally:

```bash
python3 -m http.server 8000
```

No build steps or dependencies required.

## 📬 Contact

**Saikiran Ravula (Sunny)**
📧 saikiransunny58@gmail.com
📞 +91 9347117805
🔗 [LinkedIn](https://linkedin.com/in/saikiran-ravula1) | [GitHub](https://github.com/Saikiran58ravula)

## 📄 License

This project is open source and free to use.

# Aya Zayed: Teaching Portfolio

A one-page portfolio for an online coding and computer science instructor teaching ages 6 to adult. It shows what I teach with real example lessons, my work experience, and my education.

**Live site:** https://YOUR-USERNAME.github.io/teaching-portfolio/

## What is on the page

- **Hero:** a runnable notebook-style code cell showing what students leave with.
- **At a glance:** 500+ students, 3+ years of teaching, ages 6 to adult, 4.9/5 rating.
- **What I teach:** Scratch and MakeCode, Minecraft: Education Edition, Python, data analysis, AI fundamentals, cybersecurity, web development, ICDL and English, design and communication. Each has an age range and an example.
- **Work experience:** teaching and technical roles, newest first.
- **Education and credentials:** degree, certifications, languages and tools.
- **Contact:** email and LinkedIn.

## Run it locally

There is no build step and nothing to install. Open `index.html` in a browser.

## Deploy to GitHub Pages

1. Create a public repository, for example `teaching-portfolio`.
2. Upload `index.html` and `README.md` to the `main` branch.
3. Go to **Settings > Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.

## Edit the content

Everything lives in `index.html`:

- Subject cards are the `<article class="subject">` blocks in the `#subjects` section.
- Jobs are the `<li>` items in the `#experience` timeline.
- Education and certifications are in `#education`.
- Colours are the CSS variables at the top of the `<style>` block, including a dark-mode set.

## Design notes

Single HTML file with inline CSS and JavaScript. It loads fonts from Google Fonts, supports light and dark mode, respects reduced-motion settings, and works on phones.

## Author

Aya Mohamed Zayed, Cairo, Egypt
Email: ayazayedofficial@gmail.com | LinkedIn: linkedin.com/in/ayazayed414

Content © Aya Zayed. All rights reserved.

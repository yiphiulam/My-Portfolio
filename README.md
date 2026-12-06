# Yip Hiu Lam (Yuri Yip) — Creative Portfolio

[![Live Website](https://img.shields.io/badge/Live%20Site-yiphiulam.github.io%2FMy--Portfolio-0077D0?style=for-the-badge&logo=githubpages&logoColor=white)](https://yiphiulam.github.io/My-Portfolio/)
[![Deploy to GitHub Pages](https://github.com/yiphiulam/My-Portfolio/actions/workflows/static.yml/badge.svg)](https://github.com/yiphiulam/My-Portfolio/actions/workflows/static.yml)
[![Built With](https://img.shields.io/badge/Built%20With-HTML5%20%7C%20CSS3%20%7C%20JS%20%7C%20GSAP-1a1a1a?style=flat-square)](#tech-stack)

> *"Bridging human-centered interaction design and AI-assisted workflows to turn complex technical concepts into intuitive, impactful user experiences."*

**UI/UX & Visual Designer | Brand & Social Media Marketing | AI-Assisted Workflows**

Welcome to the repository for **Yip Hiu Lam (葉曉琳 · Yuri Yip)**'s personal portfolio website. Designed and built as a fast, lightweight, zero-framework static web experience, this site showcases multidisciplinary design works spanning **UI/UX, web & mobile design, campaign key visuals, digital marketing, editorial/package design, 3D animation, and academic research**.

🌐 **Live Site:** [https://yiphiulam.github.io/My-Portfolio/](https://yiphiulam.github.io/My-Portfolio/)

---

## ✨ Key Features

- **Custom Inertial Cursor & Magnetic Interactions**: Smooth custom cursor with magnetic button attraction and a dynamic marquee pill cursor (`VIEW PROJECT`) when hovering over portfolio cards.
- **Animated Ocean Wave Background**: Lightweight 3-layer animated light-blue SVG wave background powered by pure CSS (`transform: translateX`) with zero layout blocking.
- **Bento Grid Profile (`About Me`)**: Modern responsive Bento layout presenting executive profile, core strengths, AI-assisted workflow stack, language proficiencies, and certifications.
- **Experience & Education Timeline (`My Journey`)**: Dual-column interactive timeline covering internships, part-time design roles, and academic background (NTUT M.D. in Interaction Design, MCUT B.S. Honors in Visual Communication Design, HKDI).
- **Honors & Academic Publications**: Dedicated showcase for national & international design awards, hackathon prizes, and peer-reviewed conference papers (IEEE GCCE, APMAR, TANET & ICS, etc.).
- **28 Curated Projects with Interactive Detail Modal**: Filter-free visual grid featuring 28 projects across UI/UX, branding, marketing, editorial, 3D, and multimedia. Clicking any card opens a rich modal with project brief, role, tools/skills tags, UN SDGs alignment badges (where applicable), and a full design gallery.
- **Smooth Motion & Resilience**: Powered by GSAP + ScrollTrigger and `IntersectionObserver`, with graceful fallbacks and responsive breakpoints for desktop, tablet, and mobile devices.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Core** | HTML5, CSS3 (Custom Properties, Grid, Flexbox, Keyframe Animations), Vanilla JavaScript (ES6+) |
| **Animations** | [GSAP 3.12](https://gsap.com/) + `ScrollTrigger`, `IntersectionObserver` |
| **Typography & Icons** | Google Fonts (`Outfit`, `Playfair Display`, `Noto Sans TC`), [Font Awesome 6](https://fontawesome.com/) |
| **Analytics** | Google Analytics (`gtag.js`) |
| **CI/CD & Hosting** | GitHub Actions (`.github/workflows/static.yml`) & GitHub Pages |

---

## 📁 Project Structure

```text
My-Portfolio/
├── .github/
│   └── workflows/
│       └── static.yml       # Automated GitHub Pages deployment workflow
├── assets/                  # Project thumbnails, detail galleries, profile photo & SDG icons
├── index.html               # Semantic page structure (Hero, About, Journey, Honors, Projects, Contact)
├── index.css                # Complete styling, Bento grid, ocean waves, cursor & responsive rules
├── app.js                   # Preloader, cursor physics, scroll animations & 28-project modal data
└── README.md                # Project documentation
```

---

## 🚀 Running Locally

Because this is a pure static site with no build step required, you can preview it locally in seconds:

```bash
# 1. Clone the repository
git clone https://github.com/yiphiulam/My-Portfolio.git
cd My-Portfolio

# 2. Start a local static server (Python 3)
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000) in your browser.  
*(Alternatively, open the folder in VS Code and launch `index.html` using the **Live Server** extension.)*

---

## ☁️ Deployment

This repository uses **GitHub Actions** (`.github/workflows/static.yml`) to deploy directly to **GitHub Pages**:
- Every push to the `main` branch automatically triggers a fresh deployment.
- Manual redeploys can also be triggered anytime from the **Actions → Deploy static content to Pages → Run workflow** tab on GitHub.

---

## 📬 Connect with Me

- **Portfolio:** [https://yiphiulam.github.io/My-Portfolio/](https://yiphiulam.github.io/My-Portfolio/)
- **LinkedIn:** [linkedin.com/in/hiulamyip424](https://linkedin.com/in/hiulamyip424)
- **GitHub:** [github.com/yiphiulam](https://github.com/yiphiulam)
- **Email:** [yiphiulam424@gmail.com](mailto:yiphiulam424@gmail.com)

---

© 2026 Yip Hiu Lam (Yuri Yip). All rights reserved.

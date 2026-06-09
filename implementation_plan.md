# Sujen Maharjan — Interactive Portfolio Website

## Goal

Build a premium, interactive, and animated single-page portfolio website using the information from Sujen's CV. The site will be fully static (HTML + CSS + JS) so it can be hosted for free on **GitHub Pages**, **Netlify**, or **Vercel**.

---

## CV Data Extracted

| Field | Value |
|---|---|
| **Name** | Sujen Maharjan |
| **Location** | Teku, Kathmandu |
| **Phone** | 9803053875 |
| **Email** | sujenmaharjan54@gmail.com |
| **GitHub** | github.com/Kage-Isha |
| **Degree** | Bachelor of Information Management (BIM), 2022–2026 (In Progress) |
| **School** | National College of Computer Studies (NCCS), Paknajol, Kathmandu |

**Skills:** C, Java, Python, HTML, CSS, JavaScript, PHP, Next.js, React, Django, Tailwind CSS, MySQL, SQLite, PostgreSQL, REST API, JWT Auth, WebSocket, Playwright, Git, GitHub

**Projects:** Flight Booking System, BIM Student Platform, Movie Ticket Booking System, Coffee Shop Website

---

## Design Vision

- **Theme:** Dark-mode-first with vibrant gradient accents (deep navy → electric purple → cyan)
- **Typography:** Google Fonts — "Inter" for body, "Space Grotesk" for headings
- **Animations:** Scroll-reveal animations, parallax effects, typing effect on hero, animated skill bars, hover card effects, floating particles background
- **Layout:** Single-page with smooth-scroll navigation, sticky header with blur effect

---

## Proposed Changes

### Website Structure (Single-Page Sections)

#### [NEW] [index.html](file:///c:/Users/Acer/Desktop/portfolio/index.html)
Main HTML file with all sections:

1. **Navigation Bar** — Sticky, glassmorphism effect, hamburger menu on mobile
2. **Hero Section** — Full viewport, typing animation for roles ("Full-Stack Developer", "BIM Student", "Problem Solver"), floating particle background, CTA buttons (Download CV, Contact Me)
3. **About Me Section** — Profile summary with animated stats counters (4+ Projects, 7+ Languages, 2+ Years Learning)
4. **Skills Section** — Skill cards organized into categories (Languages, Frameworks, Databases, Tools) with animated progress indicators and hover effects
5. **Projects Section** — Interactive project cards with glassmorphism, tech stack tags, hover reveal descriptions, and links. Each project showcased with:
   - Flight Booking System
   - BIM Student Platform
   - Movie Ticket Booking System
   - Coffee Shop Website
6. **Education Section** — Timeline layout with scroll-reveal animations
7. **Certifications & Training** — Card-based display
8. **Achievements Section** — Card-based with icons
9. **Contact Section** — Contact form (with Formspree/EmailJS integration), social links, and location info
10. **Footer** — Social links, copyright, scroll-to-top button

#### [NEW] [styles.css](file:///c:/Users/Acer/Desktop/portfolio/styles.css)
Complete CSS with:
- CSS custom properties (design tokens) for colors, spacing, typography
- Dark theme color palette with gradient accents
- Glassmorphism cards with backdrop-filter
- Responsive grid layouts (mobile-first)
- Smooth scroll behavior
- Keyframe animations: fade-in, slide-up, float, pulse, typing cursor, glow
- Hover transitions on all interactive elements
- Media queries for tablet and mobile breakpoints

#### [NEW] [script.js](file:///c:/Users/Acer/Desktop/portfolio/script.js)
JavaScript for interactivity:
- **Intersection Observer** for scroll-triggered reveal animations
- **Typing effect** in the hero section cycling through roles
- **Animated counters** that count up when scrolled into view
- **Mobile hamburger menu** toggle
- **Smooth scroll** to sections on nav click
- **Active nav link highlighting** based on scroll position
- **Particle/floating dots** background animation using Canvas
- **Scroll-to-top** button with smooth behavior
- **Form submission** handler (Formspree integration)
- **Dynamic navbar** background on scroll

---

## Key Design Features

### Animations & Interactions
| Feature | Implementation |
|---|---|
| Typing effect | JS cycling through role strings with cursor blink |
| Scroll reveal | IntersectionObserver triggering CSS class toggles |
| Floating particles | HTML Canvas with animated dots + connections |
| Skill progress bars | CSS width animation triggered on scroll |
| Counter animation | JS requestAnimationFrame counting up to target |
| Card hover effects | CSS transform: scale, box-shadow glow, gradient shift |
| Smooth scroll | CSS scroll-behavior + JS scrollIntoView |
| Parallax hero | CSS background-attachment or JS scroll-based transform |
| Nav blur effect | backdrop-filter: blur on scroll |

### Responsiveness
- **Desktop:** Multi-column grid layouts, full particle background
- **Tablet (≤1024px):** Adjusted grid columns, slightly smaller typography
- **Mobile (≤768px):** Single column, hamburger menu, reduced animations for performance

---

## Hosting Strategy

The portfolio is **100% static** (no server needed), making it deployable to:

1. **GitHub Pages** (recommended) — Push to `main` branch, enable Pages in repo settings
2. **Netlify** — Drag and drop the folder or connect GitHub repo
3. **Vercel** — Import repo, auto-deploy

> [!TIP]
> For the contact form, we'll use [Formspree](https://formspree.io/) (free tier) or [EmailJS](https://www.emailjs.com/) so no backend is needed.

---

## File Structure
```
portfolio/
├── index.html          # Main HTML (all sections)
├── styles.css          # All styles + animations
├── script.js           # All interactivity + animations
└── SujenMaharjan.pdf   # Original CV (downloadable)
```

---

## Open Questions

> [!IMPORTANT]
> 1. **Profile Photo:** Do you have a profile photo you'd like to use in the hero/about section? If not, I'll generate one or use an avatar placeholder.
> 2. **Contact Form:** Should the contact form actually send emails (via Formspree free tier), or just be visual?
> 3. **GitHub Project Links:** Should the project cards link to your actual GitHub repos? If so, please share the repo URLs for each project.
> 4. **Color Preference:** I'm planning a dark navy/purple/cyan gradient theme. Any color preferences?

---

## Verification Plan

### Automated Tests
- Open the portfolio in the browser and verify all sections render correctly
- Test all animations trigger on scroll
- Test responsive layout at mobile, tablet, and desktop breakpoints
- Test navigation links and smooth scrolling
- Test contact form submission

### Manual Verification
- Visual review of the complete website in browser
- Record a demo video of the interactive experience

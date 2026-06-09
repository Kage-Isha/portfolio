# 🚀 Hosting Guide — Sujen Maharjan Portfolio

Your portfolio is **100% static** (HTML + CSS + JS), so it can be hosted for **FREE** with zero configuration.

---

## Option 1: GitHub Pages (Recommended — Free)

### Steps:
1. **Create a GitHub repository:**
   - Go to [github.com/new](https://github.com/new)
   - Name it: `portfolio` (or `sujen-portfolio`)
   - Set it to **Public**
   - Click "Create repository"

2. **Push your code:**
   ```bash
   cd C:\Users\Acer\Desktop\portfolio
   git init
   git add .
   git commit -m "Initial portfolio commit"
   git branch -M main
   git remote add origin https://github.com/Kage-Isha/portfolio.git
   git push -u origin main
   ```

3. **Enable GitHub Pages:**
   - Go to your repo → **Settings** → **Pages**
   - Source: **Deploy from a branch**
   - Branch: `main`, folder: `/ (root)`
   - Click **Save**

4. **Your site is live at:** `https://kage-isha.github.io/portfolio/`

> ⏱️ It may take 1-2 minutes to deploy the first time.

---

## Option 2: Netlify (Free — Drag & Drop)

1. Go to [app.netlify.com](https://app.netlify.com)
2. Sign up with GitHub
3. **Drag and drop** the entire `portfolio` folder onto the page
4. Done! You'll get a URL like `https://random-name.netlify.app`
5. (Optional) You can set a custom subdomain in site settings

---

## Option 3: Vercel (Free)

1. Go to [vercel.com](https://vercel.com)
2. Sign up with GitHub
3. Click **"Add New" → "Project"**
4. Import your GitHub repository
5. Click **Deploy**
6. Your site will be live at `https://your-project.vercel.app`

---

## 📸 Adding Your Profile Photo

To personalize the About section:

1. Take a **professional photo** with these specs:
   - **Type:** Headshot or upper-body shot
   - **Background:** Clean, neutral (solid wall, blurred background)
   - **Lighting:** Well-lit, natural light preferred
   - **Posture:** Facing camera, confident smile
   - **Dress:** Smart casual or professional
   - **Size:** At least **600 × 800 pixels** (portrait/3:4 ratio)
   - **Format:** JPG or PNG

2. Save it as `assets/profile.jpg` in the portfolio folder

3. Open `index.html` and find this block (around line 130):
   ```html
   <!-- <img src="assets/profile.jpg" alt="Sujen Maharjan profile photo"> -->
   <div class="about-image-placeholder">
   ```

4. **Uncomment** the `<img>` tag and **delete** the placeholder `<div>`:
   ```html
   <img src="assets/profile.jpg" alt="Sujen Maharjan profile photo">
   ```

---

## 📧 Making the Contact Form Send Real Emails

The contact form currently shows a success animation but doesn't actually send emails. To enable real email sending:

### Using Formspree (easiest):
1. Go to [formspree.io](https://formspree.io) and sign up for free
2. Create a new form and get your form endpoint (e.g., `https://formspree.io/f/xrgjevkl`)
3. In `index.html`, change the `<form>` tag:
   ```html
   <form class="contact-form" id="contact-form" action="https://formspree.io/f/YOUR_ID" method="POST">
   ```
4. In `script.js`, update the `initContactForm` function to use fetch:
   ```js
   form.addEventListener('submit', async (e) => {
     e.preventDefault();
     const response = await fetch(form.action, {
       method: 'POST',
       body: new FormData(form),
       headers: { 'Accept': 'application/json' }
     });
     // handle response...
   });
   ```

---

## 🔗 Updating Project Links

Update the GitHub links in `index.html` to point to each project's actual repository:
- Search for `https://github.com/Kage-Isha` in the file
- Replace each one with the specific repo URL

---

## 📁 File Structure
```
portfolio/
├── index.html           ← Main website
├── styles.css           ← All styles & animations
├── script.js            ← Interactivity & effects
├── SujenMaharjan.pdf    ← Downloadable CV
├── HOSTING_GUIDE.md     ← This guide
└── assets/
    ├── profile.jpg      ← YOUR PHOTO (add this!)
    ├── flight-booking.png
    ├── student-platform.png
    ├── movie-booking.png
    └── coffee-shop.png
```

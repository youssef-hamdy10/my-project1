# Portfolio Website - React Project
**Course:** Web Applications Development (CSC 326 / CS495)
**University:** Future University in Egypt

---

## 📁 Project Structure

```
portfolio-website/
├── public/
│   └── index.html
├── src/
│   ├── assets/
│   │   └── img/
│   │       ├── logo.svg              ← Your logo
│   │       ├── nav-icon1.svg         ← LinkedIn icon (replace with actual)
│   │       ├── nav-icon2.svg         ← Instagram icon (replace with actual)
│   │       ├── nav-icon3.svg         ← Facebook icon (replace with actual)
│   │       ├── header-img.svg        ← Banner image (replace with yours)
│   │       ├── contact-img.svg       ← Contact section image
│   │       ├── meter1.svg            ← Skills carousel image 1
│   │       ├── meter2.svg            ← Skills carousel image 2
│   │       ├── meter3.svg            ← Skills carousel image 3
│   │       ├── project-img1.png      ← Project screenshot 1
│   │       ├── project-img2.png      ← Project screenshot 2
│   │       ├── project-img3.png      ← Project screenshot 3
│   │       ├── color-sharp.png       ← Background decoration left
│   │       ├── color-sharp2.png      ← Background decoration right
│   │       ├── banner-bg.png         ← Banner background
│   │       └── footer-bg.png         ← Footer background
│   ├── components/
│   │   ├── NavBar.js      ← Part 1: Navigation bar with scroll effect
│   │   ├── Banner.js      ← Part 2: Hero section with typing animation
│   │   ├── Skills.js      ← Part 3: Skills carousel section
│   │   ├── ProjectCard.js ← Part 4: Reusable project card component
│   │   ├── Projects.js    ← Part 4: Projects section with tabs
│   │   ├── Contact.js     ← Part 5: Contact form
│   │   ├── Newsletter.js  ← Part 5: Newsletter subscription
│   │   └── Footer.js      ← Part 6: Footer with social icons
│   ├── App.js
│   ├── App.css
│   └── index.js
└── package.json
```

---

## 🚀 Setup & Run

### Step 1 — Install dependencies
```bash
npm install react@18.2.0 react-dom@18.2.0
npm install react-bootstrap bootstrap
npm install react-bootstrap-icons
npm install react-multi-carousel
npm install react-on-screen
npm install animate.css
```

Or just run:
```bash
npm install
```

### Step 2 — Start the development server
```bash
npm start
```
Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 🖼️ Replace Placeholder Images

The project comes with placeholder SVG/PNG images. Replace them with real ones:

| File | What to replace with |
|------|----------------------|
| `nav-icon1.svg` | LinkedIn logo SVG |
| `nav-icon2.svg` | Instagram logo SVG |
| `nav-icon3.svg` | Facebook logo SVG |
| `header-img.svg` | Your profile image or illustration |
| `project-img1/2/3.png` | Screenshots of your actual projects |
| `logo.svg` | Your personal logo |

---

## 📝 Customize Your Content

### In `Banner.js`:
- Change `Hi! I'm Tagen` → your name
- Update `toRotate` array with your job titles
- Update the description paragraph

### In `Skills.js`:
- Replace skill names (`Web Development`, `Brand Identity`, etc.)
- Add more skill items in the Carousel

### In `Projects.js`:
- Update `projects` array with your real project titles and descriptions
- Replace project images

### In `Contact.js`:
- Connect to a real backend (e.g., EmailJS or Formspree) in `handleSubmit`

### In `Footer.js`:
- Update social media `href` links

---

## 📦 Add CV Download (Part 6)

1. Place your CV file in the `public/` folder as `cv.pdf`
2. The Download CV button in `Banner.js` already handles the download

---

## 🌐 Deploy to GitHub Pages (Part 6)

```bash
# Install gh-pages
npm install gh-pages --save-dev

# Add to package.json "homepage" field:
# "homepage": "https://YOUR_USERNAME.github.io/portfolio-website"

# Deploy
npm run deploy
```

---

## 📦 Components Summary

| Part | Component | Description |
|------|-----------|-------------|
| 1 | `NavBar` | Fixed navbar, scroll effect, active link tracking |
| 2 | `Banner` | Hero with typing animation, Download CV button |
| 3 | `Skills` | Responsive carousel of skills |
| 4 | `Projects` + `ProjectCard` | Tabbed project showcase with hover effects |
| 5 | `Contact` + `Newsletter` | Contact form + email subscription |
| 6 | `Footer` | Logo, social icons, copyright |

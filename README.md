# Alok Pandit — MERN Stack Developer Portfolio

> MERN Stack Developer · Full Stack Engineer · REST API Builder
> Built with Vanilla HTML, CSS and JavaScript — No Frameworks

🌐 **Live Portfolio:** https://portfoolio-web.netlify.app/

---

## 🚀 About This Portfolio

Personal developer portfolio showcasing skills, projects, and experience as a **MERN Stack Developer**.

Built to be **modern, fast, responsive, and professional** — without heavy frontend frameworks.

**Focus areas:**
- Clean UI/UX with glassmorphism dark theme
- High performance (no bundlers, no bloat)
- Modern CSS animations + AOS scroll effects
- Modular JavaScript architecture
- JSON-based dynamic content (projects & testimonials)

---

## ✨ Key Features

| Feature | Description |
| --- | --- |
| 🎨 Premium Dark UI | Glassmorphism theme with purple/teal gradient highlights |
| 📱 Fully Responsive | Mobile-first layout with proper breakpoints (1024 / 768 / 480px) |
| 🍔 Hamburger Menu | Slide-in mobile nav with overlay, close-on-outside-click, ESC key support |
| ⌨️ Typewriter Effect | Cycles through MERN Stack Developer roles |
| 🧠 Skills Filter Tabs | Frontend / Backend / Tools category filtering |
| 💬 Testimonials Marquee | Infinite auto-scrolling rows loaded from JSON |
| 📬 Contact Form | Validated form with animated success state |
| 📥 Resume Download | Direct PDF download link (navbar + hero + footer) |
| 🔢 Animated Counters | Stats count up when scrolled into view |
| 🔄 AOS Animations | Smooth entrance animations via AOS.js |
| ⬆️ Back To Top | Floating button appears after 400px scroll |
| ⚡ Page Loader | Splash screen before content renders |
| 🧩 JSON Data System | Projects & testimonials loaded dynamically via fetch() |

---

## 👨‍💻 Developer Information

**Name:** Alok Pandit
**Role:** MERN Stack Developer · Full Stack Engineer

**Specializations:**
- Full Stack MERN Web Development
- RESTful API Design & Development
- JWT Authentication & Authorization
- Real-time Applications with Socket.IO
- Scalable Web Applications

**Tech Stack:**

| Layer | Technologies |
| --- | --- |
| Frontend | HTML5, CSS3, JavaScript, React.js, React Router, Tailwind CSS |
| Backend | Node.js, Express.js, Mongoose, JWT, REST APIs |
| Database | MongoDB, PostgreSQL |
| Real-time | Socket.IO, WebSockets |
| Tools | Git, GitHub, Postman, Docker, VS Code |

---

## 🧱 Project Structure

```
Portfolio_Website/
│
├── index.html                  ← Main portfolio page
├── all-projects.html           ← Full projects listing page
├── project-details.html        ← Individual project detail page
├── README.md
│
└── assets/
    ├── alok-pandit-resume.pdf  ← Resume (PDF download)
    │
    ├── css/
    │   └── style.css           ← All styles, design system, responsive breakpoints
    │
    ├── js/
    │   ├── main.js             ← Core logic (navbar, typing, counters, testimonials)
    │   ├── projects.js         ← Projects loader + filter
    │   └── animations.js       ← Particle canvas + extra animations
    │
    ├── data/
    │   ├── projects.json       ← Project data source
    │   └── testimonials.json   ← Testimonials data source
    │
    └── images/
        ├── hero-avatar.png     ← Profile photo
        └── projects/           ← Project screenshot images
```

---

## 🎨 Design System

All design tokens are CSS custom properties in `style.css`:

```css
:root {
  --primary:      #6C63FF;   /* Purple */
  --secondary:    #9B5DE5;   /* Violet */
  --accent:       #00F5D4;   /* Teal */
  --bg-dark:      #0F0F1A;   /* Page background */
  --card-dark:    #1B1B2F;   /* Card background */
  --card-darker:  #13132A;   /* Section background */
  --text-light:   #F5F5F5;
  --text-muted:   #A0A0B8;
  --grad-primary: linear-gradient(135deg, #6C63FF, #9B5DE5);
}
```

---

## 🖋 Typography

| Font | Usage |
| --- | --- |
| **Poppins** | Body text, headings, UI |
| **Fira Code** | Code snippets, monospace labels |

Both loaded via Google Fonts CDN.

---

## 📱 Responsive Breakpoints

| Breakpoint | Layout |
| --- | --- |
| > 1024px | Full desktop layout (2-column grids) |
| ≤ 1024px | Tablet — single column, stacked sections |
| ≤ 768px | Mobile — hamburger nav, single column |
| ≤ 480px | Small mobile — tighter spacing, 2-col skills |

---

## 🧩 JSON Data — Projects

```json
{
  "id": 1,
  "title": "Panic Outfits",
  "category": "web",
  "description": "MERN stack e-commerce platform",
  "tags": ["React", "Node.js", "MongoDB"],
  "image": "assets/images/projects/panic.jpg",
  "live": "https://example.com",
  "github": "https://github.com/example",
  "featured": true
}
```

## 💬 JSON Data — Testimonials

```json
{
  "name": "Rahul Kumar",
  "company": "Panic Outfits",
  "image": "",
  "review": "Alok built our entire e-commerce platform in record time."
}
```

Testimonials render as **3 auto-scrolling marquee rows**:
- Row 1 → Left
- Row 2 → Right
- Row 3 → Left

---

## ⚙️ Running Locally

**Option 1 — VS Code Live Server (Easiest)**
Install the Live Server extension → right-click `index.html` → Open with Live Server.

**Option 2 — Python**
```bash
python -m http.server 3000
```

**Option 3 — Node.js**
```bash
npx http-server . -p 3000
```

Then visit: `http://localhost:3000`

> ⚠️ Opening `index.html` directly with `file://` will cause JSON fetch to fail — testimonials and projects will fall back to hardcoded data.

---

## 🔧 Customization

| What to change | Where |
| --- | --- |
| Profile photo | `assets/images/hero-avatar.png` |
| Resume PDF | `assets/alok-pandit-resume.pdf` |
| Add projects | `assets/data/projects.json` |
| Add testimonials | `assets/data/testimonials.json` |
| GitHub activity graph | Update username in `index.html` GitHub section |
| Social links | Search for `github.com` and `linkedin.com` in `index.html` |
| Color theme | CSS variables in `assets/css/style.css` → `:root` |

---

## 🐛 Bugs Fixed (v2.0)

| Issue | Fix Applied |
| --- | --- |
| Resume not downloading | Renamed PDF from `alok_pandit_resume.pdf` → `alok-pandit-resume.pdf` to match all HTML links |
| Contact section broken layout | Fixed missing closing `</div>` on `.contact-info` — LinkedIn link was outside the info wrapper |
| Hamburger menu not working on some browsers | Replaced non-standard `@media (width <= Npx)` with standard `@media (max-width: Npx)` |
| Hamburger z-index too low | Raised from `1100` → `1200` so it stays above mobile nav panel (z: 1080) |
| Typing animation had wrong roles | Removed Blockchain/Web3 entries, replaced with MERN-stack relevant roles |
| Mobile nav missing Resume link | Added Resume download button at bottom of mobile nav panel |

---

## 🚀 Planned Improvements

- [ ] Blog / Articles section
- [ ] Dark / Light mode toggle
- [ ] GitHub live stats via API
- [ ] Project case study pages
- [ ] Contact form EmailJS integration
- [ ] PWA support (offline capability)

---

## 📄 License

MIT License — Free to use and adapt. Attribution appreciated.

---

## ❤️ Author

**Alok Pandit** — MERN Stack Developer

- 🌐 Portfolio: https://portfoolio-web.netlify.app/
- 💼 LinkedIn: https://www.linkedin.com/in/alok-pandit-21012024ar/
- 🐙 GitHub: https://github.com/rrrsahil

---

<p align="center">Built with ❤️ &amp; ☕ by <strong>Alok Pandit</strong></p>

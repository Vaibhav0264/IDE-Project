# Institute of Digital Risk (IDR) — Brand & Homepage

A complete brand identity and responsive single-page website for the **Institute of Digital Risk**, an industry-led training and deployment institute focused on digital, cyber and AI risk.

---

## 📁 Project Files

```
IDR-project/
├── index.html          ← Complete responsive homepage (all HTML, CSS, JS in one file)
├── idr-logo-full.svg   ← Logo: icon + "IDR / Institute of Digital Risk" wordmark
├── idr-logo-icon.svg   ← Logo: icon only (for favicon / mobile header use)
└── README.md           ← This file
```

---

## 🚀 How to Run

No build tools, no dependencies, no server required.

1. **Unzip** the project folder
2. **Open `index.html`** in any modern browser (Chrome, Firefox, Safari, Edge)
3. That's it — the site is fully self-contained

> For the Google Fonts to load (`Playfair Display` + `DM Sans`), an internet connection is required. The site degrades gracefully to system serif/sans-serif fonts if offline.

---

## 🎨 Logo Design

### Files
| File | Use Case |
|------|----------|
| `idr-logo-full.svg` | Website header, letterhead, presentations, print |
| `idr-logo-icon.svg` | Favicon, mobile headers, app icons, social avatars |

### Design Rationale
The logo centres on an **isometric cube** — a geometric form implying structure, multi-dimensional thinking and resilience under load, all core to digital risk discipline. The **alert badge** (exclamation circle) grafted onto the cube's top-right corner directly signals risk awareness without over-literalising it. The **orange / black palette** conveys urgency and authority without the coldness of pure blue-tech — orange is a warning colour co-opted as a brand strength. **Playfair Display** serif pairs with DM Sans body text to balance institutional gravitas with modern clarity.

### Colour Palette
| Name | Hex | Usage |
|------|-----|-------|
| IDR Orange | `#FF6200` | Primary brand, CTAs, accents |
| Orange Dark | `#CC4E00` | Hover states, depth |
| Orange Light | `#FF8533` | Gradients, secondary accents |
| Black | `#0D0D0D` | Background, body |
| Charcoal | `#181818` | Section backgrounds, cards |
| White | `#FFFFFF` | Text, icons |

### Typography
| Role | Font | Weight |
|------|------|--------|
| Display / Headings | Playfair Display | 600, 700, 900 |
| Body / UI | DM Sans | 300, 400, 500, 600 |

---

## 🖥️ Homepage Sections

### 1. Hero
- Animated floating isometric cube with glow effect
- Pulsing "live" status badge for the Founding Cohort
- Headline: *"Advancing the Future of Digital Risk"*
- Subheading explaining IDR's training and deployment model
- Two CTAs: **Explore Programmes** (→ Services) and **Hire Talent** (→ Contact)
- Stat row: 3+ Service Pillars · UK University Partner · 360° Risk Coverage · 4-Step Pipeline

### 2. About IDR
- Two-column layout: content left, pipeline card right
- 2 paragraphs covering IDR's industry-led model and UK university partnership
- Feature list with icons
- Visual pipeline card: Train → Hire → Innovate → Deploy

### 3. Services (Three Pillars)
- **Academy** — Bootcamps, CPD, certifications
- **Innovation & Incubation** — AI governance, IP development, R&D
- **Advisory Services** — NIST, ISO 27001, NIS2 implementation
- Each card opens a **full-detail modal** on click with bullet list of inclusions and a CTA

### 4. Community / Who We Serve
- Four interactive audience cards (click to open detail modal):
  - 🎓 Students & Graduates
  - 📈 Early-Career Professionals
  - 🏛️ Organisations & Employers
  - 🔬 Experienced Practitioners
- Sector pills: Financial Services, Critical Infrastructure, Healthcare, Defence & Government, Legal & Compliance, Energy & Utilities, Insurance, Technology

### 5. Contact / Register Interest
- Two-column: info left, form right
- Form fields: First Name, Last Name, Email, Organisation, Interest (dropdown), Message
- **Client-side validation** with per-field inline error messages
- On successful submission: animated success state with follow-up options
- Email: hello@instituteofdigitalrisk.com

---

## ⚙️ Technical Specification

| Requirement | Implementation |
|-------------|----------------|
| Semantic HTML5 | `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>` |
| Responsive layout | CSS Grid + Flexbox; breakpoints at 1024px and 768px |
| Sticky navigation | `position: fixed` with scroll-triggered blur/border effect |
| Smooth scrolling | `scroll-behavior: smooth` + `href="#section-id"` anchors |
| Active nav highlight | IntersectionObserver tracks current section, highlights matching nav link |
| Hover states | All buttons, nav links, cards, pills have distinct hover transitions |
| No CSS frameworks | Pure vanilla HTML/CSS/JS — zero Bootstrap, Tailwind or other libraries |
| Accessible contrast | Orange on dark backgrounds meets WCAG AA contrast ratios |
| ARIA labels | All interactive elements labelled; modals use `role="dialog"` + `aria-modal` |
| Keyboard navigation | All cards/modals accessible via keyboard (Enter/Space to open, Escape to close) |
| Google Fonts | Playfair Display + DM Sans loaded via `<link>` |

---

## 🧩 Interactive Features

| Feature | Description |
|---------|-------------|
| Sticky nav | Applies glass-blur background on scroll; transparent over hero |
| Nav active state | Current section highlighted in nav as user scrolls |
| Mobile hamburger | Full-screen overlay menu on ≤768px; body scroll locked when open |
| Scrolling ticker | Marquee of disciplines; pauses on hover |
| Scroll fade-in | All sections animate in with `IntersectionObserver` |
| Service modals | Click any service card → modal with full detail list + CTA |
| Community modals | Click any audience card → modal with tailored pathway detail |
| Modal keyboard | Escape key closes any open modal |
| Form validation | Required field checks with inline errors; email format validation |
| Form success state | Animated checkmark confirmation on valid submission |
| Back-to-top button | Appears after 400px scroll; smooth scrolls to top |
| Floating cube | CSS keyframe animation; glowing radial background effect |

---

## 🎯 Assignment Checklist

| Deliverable | Status |
|-------------|--------|
| ✅ Logo — icon only SVG | `idr-logo-icon.svg` |
| ✅ Logo — icon + text SVG | `idr-logo-full.svg` |
| ✅ Logo design rationale (3–4 sentences) | See Logo Design section above |
| ✅ Hero section with headline, subheading, CTA | Section 1 |
| ✅ About IDR — 2 paragraphs, UK university mention | Section 2 |
| ✅ Service pillars — 3 cards (Academy, Innovation, Advisory) | Section 3 |
| ✅ Pipeline visualisation (Train–Hire–Innovate–Deploy) | Pipeline card in About |
| ✅ Community / who we serve section | Section 4 |
| ✅ Contact form (name, email, message + interest type) | Section 5 |
| ✅ Semantic HTML5 | Throughout |
| ✅ Responsive (mobile + desktop) | CSS Grid/Flex + breakpoints |
| ✅ Sticky nav with smooth scroll | JavaScript scroll handler |
| ✅ Accessible colour contrast | Orange on dark, WCAG AA |
| ✅ Google Fonts | Playfair Display + DM Sans |
| ✅ Hover states on buttons and nav | All interactive elements |
| ✅ No CSS frameworks | Pure vanilla CSS |

---

## 🌐 Browser Support

Tested and compatible with:
- Chrome 100+
- Firefox 100+
- Safari 15+
- Edge 100+

Uses: CSS custom properties, CSS Grid, `backdrop-filter`, `IntersectionObserver`, `scroll-behavior` — all widely supported in modern browsers.

---

*Built for the Institute of Digital Risk — advancing the future of digital risk education and deployment.*

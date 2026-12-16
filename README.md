# WeIntern - Responsive Company Website

A fully responsive, multi-page company website built as part of the **WeIntern Full Stack Development Internship (Week 2, Task 1)**.

**Live Demo:** [Add your live link here](https://week2responsive-company-website.vercel.app/)

---

## Features

- 4 pages: **Home, About, Services, Contact**
- Responsive navigation bar with a hamburger menu on mobile
- Consistent footer with quick links and social icons on every page
- Mobile-first layouts built with CSS Grid and Flexbox
- Contact form with custom JavaScript validation
- Consistent typography, color scheme, and branding using CSS variables
- Semantic HTML5 (`header`, `nav`, `main`, `section`, `article`, `footer`)

---

## Tech Stack

| Area | Technology |
|------|------------|
| Markup | HTML5 |
| Styling | CSS3 (Flexbox, Grid, Media Queries, CSS Variables) |
| Scripting | JavaScript (ES6+) |
| Icons | Font Awesome 6 (CDN) |
| Version Control | Git and GitHub |

No frameworks or libraries are used, so the site stays lightweight and loads fast.

---

## Project Structure

```
company-website/
├── index.html          # Home page
├── about.html          # About page
├── services.html       # Services page
├── contact.html        # Contact page
├── css/
│   └── style.css       # All styles
├── js/
│   └── script.js       # Navbar toggle + form validation
├── screenshots/        # Mobile, tablet, desktop screenshots
└── README.md
```

---

## How to Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/pragatiAgrawalTech8/week2_Responsive-Company-Website
   ```
2. Open the folder:
   ```bash
   cd company-website
   ```
3. Open `index.html` in any browser (or use the **Live Server** extension in VS Code).

No installation or build step is required.

---

## Pages Overview

| Page | Description |
|------|-------------|
| **Home** | Hero section, features grid, and call-to-action |
| **About** | Company story, mission and vision, stats, and team section |
| **Services** | Grid of six service cards with a call-to-action |
| **Contact** | Contact details and a validated contact form |

---

## Form Validation Rules

| Field | Rule |
|-------|------|
| Full Name | Required, minimum 3 characters |
| Email | Required, must match a valid email format |
| Phone | Optional, but if filled it must be a valid 10-digit Indian mobile number |
| Subject | Required |
| Message | Required, minimum 10 characters |

Errors are shown when a user leaves a field and again on submit. Input is trimmed, so spaces alone count as empty.

---

## Responsive Breakpoints

| Device | Width | Layout |
|--------|-------|--------|
| Mobile | below 600px | Single column, hamburger menu |
| Tablet | 600px - 991px | 2-column grids |
| Desktop | 992px and above | 3-4 column grids, full navbar |

The site is built **mobile-first**: default styles target mobile, and media queries (`min-width`) add layouts for larger screens.

---

## Design Decisions

**Color scheme**
- Primary blue (`#2563eb`) for buttons, links, and highlights, since blue conveys trust and professionalism.
- Dark navy (`#0f172a`) for the header and footer, which gives strong contrast and a modern look.
- Light grey (`#f8fafc`) for alternating section backgrounds, which separates sections without harsh lines.
- All colors are stored as CSS variables in `:root`, so the whole theme can be changed from one place.

**Typography**
- System font stack (`Segoe UI`, `Tahoma`, `Arial`, `sans-serif`) for fast loading with no external font download.
- Clear size hierarchy: large bold headings, comfortable body text with `line-height: 1.6`.

**Layout**
- CSS Grid for card sections (features, services, team, footer), because it adapts easily to different column counts.
- Flexbox for the navbar, buttons, and card internals, because it is ideal for one-directional alignment.
- A reusable `.container` (max-width 1200px) keeps content readable on large screens.

**Performance**
- Gradients, CSS shapes, emojis, and initials-based avatars are used instead of images, so pages load quickly.
- Font Awesome is loaded through a CDN, so no icon images are downloaded.
- A single CSS file and a single JS file are shared by all pages.

**Reusability and consistency**
- Shared classes (`.btn`, `.page-banner`, `.section-title`, `.cta`) give every page the same look.
- Navbar and footer are identical on all pages, with an `active` class marking the current page.

**Accessibility**
- Semantic HTML tags, `aria-label` on icon-only buttons and links, and `aria-expanded` on the hamburger button.
- Every form input has a linked `<label>`.

---

## Screenshots

Screenshots of all pages are available in the `screenshots/` folder.


---

## Author

**Your Name**
Full Stack Development Intern, WeIntern Pvt Ltd
GitHub: [pragatiAgrawalTech8](https://github.com/pragatiAgrawalTech8/week2_Responsive-Company-Website)
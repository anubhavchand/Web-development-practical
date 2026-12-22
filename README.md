# Web Development Portfolio — HTML, CSS & JavaScript Projects







A curated collection of **5 responsive, self-contained web applications and websites** built using semantic **HTML5**, modern **CSS3** (Flexbox, CSS Grid, Media Queries, custom SVGs), **Tailwind CSS**, and **Vanilla JavaScript**. Each project is packaged as a single standalone `.html` file that runs directly in any modern browser with zero build steps.

---

## Student Information

| Field | Details |
| :--- | :--- |
| **Name** | Anubhav Chand |
| **RU ID** | `RU-26-01803` |
| **Course** | B.Tech AI/ML – IBM |
| **GitHub** | [github.com/anubhavchand](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fanubhavchand) |

---

## Projects Overview

| # | Project Name | File | Tech Stack | Key Highlights |
| :-: | :--- | :--- | :--- | :--- |
| **1** | **Spiti Valley Travel Guide** | `index.html` | HTML5, Custom CSS3, SVG | Sticky Tibetan prayer-flag ribbon, SVG mountain hero, responsive attraction cards |
| **2** | **Interactive Simple Calculator** | `interactive_simple_calculator.html` | HTML5, Tailwind CSS, Vanilla JS | 4 arithmetic operations, division-by-zero protection, live expression preview |
| **3** | **TechNova 2026 Event Registration** | `online_event_registration_page.html` | HTML5, Tailwind CSS, Vanilla JS | Constraint validation, radio-card tracks, Terms modal, Registration ID generator |
| **4** | **CS 204 College Course Page** | `cs_204_responsive_college_course_page.html` | HTML5, Custom CSS3, Vanilla JS | Flexbox & CSS Grid breakpoints, interactive Prerequisites, Syllabus & Enrollment modals |
| **5** | **TechSphere 2027 Tech Fest Website** | `techsphere_2027_college_event_website.html` | HTML5, Pure CSS3, SVG (Zero JS) | Pure CSS mobile hamburger nav, 2-day schedule tables, custom SVG highlight gallery |

---

## Project Details

### 1. Spiti Valley — Travel Information Webpage
**File:** `index.html`

A visually rich travel guide highlighting **Spiti Valley, Himachal Pradesh**, designed with semantic HTML5 and custom CSS3 without external frameworks.

- **Visual Design:** Features a sticky 5-color Tibetan prayer-flag ribbon at the top, a multi-stop gradient hero banner, and a layered inline SVG Himalayan mountain silhouette.
- **Attraction Cards:** Responsive CSS Grid layout showcasing **Key Monastery (Ki Gompa)**, **Chandratal Lake**, and **Langza Village**, each with custom color accents, inline SVG icons, and smooth hover lift animations.
- **Typography & Semantics:** Uses semantic landmarks (`<header>`, `<main>`, `<section>`, `<footer>`) alongside rich text formatting (`<mark>`, `<u>`, `<em>`, `<strong>`) and quick travel badges (`Altitude: ~12,500 ft`, `Best Time: May – October`).

---

### 2. Interactive Simple Calculator
**File:** `interactive_simple_calculator.html`

A sleek, responsive web calculator built with **Tailwind CSS** and modular **Vanilla JavaScript** focusing on clean UX and robust error handling.

- **Core Operations:** Supports Addition (`+`), Subtraction (`−`), Multiplication (`×`), and Division (`÷`) through cleanly separated JavaScript functions (`add`, `subtract`, `multiply`, `divide`).
- **Smart Validation & Formatting:** Prevents empty or invalid numeric entries, handles **division by zero** gracefully with clear error styling, and cleans up JavaScript floating-point precision artifacts (`toPrecision(12)`).
- **Accessible Feedback:** Uses an `aria-live="polite"` display panel that dynamically switches between neutral, success (emerald), and error (rose) states, complete with an expression preview and a one-click **Clear / Reset** button.

---

### 3. TechNova 2026 — Online Event Registration Page
**File:** `online_event_registration_page.html`

A full-featured event registration portal for **TechNova 2026: Annual College Tech & Cultural Fest** (March 14–16, 2026 at Main Auditorium & Innovation Block).

- **Form & Validation:** Combines the HTML5 Constraint Validation API with custom inline error messages and live error clearing as users type. Collects Full Name, Email Address, Phone Number (regex-validated 10-digit format with optional country code), and Date of Birth (`1950`–`2012`).
- **Interactive Track Selection:** Radio-button cards for four competition tracks: **Coding & Hackathon**, **Robotics & Hardware**, **UI/UX Design Challenge**, and **Cultural & Debate**.
- **Terms Modal & Confirmation Flow:** Includes an accessible **Event Terms & Conditions** modal (closable via Escape key, backdrop click, or an **I Agree** button that checks the box automatically). Valid submissions transition to a confirmation summary card displaying a generated Registration ID (e.g., `TN26-4829`), a **Copy** button, and a **Register Another Participant** reset flow.

---

### 4. CS 204: Modern Web Development — Responsive College Course Page
**File:** `cs_204_responsive_college_course_page.html`

An academic course webpage for **Horizon College — Department of Computer Science** (*CS 204: Modern Web Development & Responsive Design*, 4 Credits, Fall Semester).

- **Responsive Layout System:** Built with CSS custom properties, a **Flexbox** header/navigation bar, and a **CSS Grid** layout that smoothly adapts across desktop (3 columns), tablet (`<= 960px`, 2 columns), and mobile (`<= 768px`, 1 column).
- **Course Sections:** Covers **Course Overview**, **Curriculum & Modules** (14-week progression), and **Schedule & Instructor** (Prof. Elena Vance, Ph.D., Mon & Wed 10:00 AM – 11:30 AM, Innovation Hall Room 305).
- **Interactive Modals:** Includes three JavaScript-powered dialogs for viewing **Prerequisites**, inspecting the **Course Syllabus** grading breakdown, and completing **Course Registration** (with Full Name, Student ID, Preferred Lab Section selector, and instant enrollment confirmation).

---

### 5. TechSphere 2027 — Annual College Tech & Innovation Fest Website
**File:** `techsphere_2027_college_event_website.html`

A complete multi-section event landing page for **TechSphere 2027** (March 12–13, 2027 at Central Auditorium & Innovation Lawn), engineered entirely with **pure HTML5 and CSS3 (zero JavaScript)**.

- **Pure CSS Responsive Navigation:** Sticky glassmorphism top bar featuring a CSS-only checkbox hamburger menu for mobile screens and smooth anchor scrolling across sections.
- **Custom SVG Artwork:** Includes an inline futuristic orbital network graphic in the hero section and custom SVG illustrations for the three flagship highlights: **6-Hour Hackathon**, **Robotics Expo**, and **Tech Talks**.
- **Structured Content Sections:** Features an **About** quick-info grid (Date & Time, Venue, 500+ Participants, Free Registration), **Two-Day Event Schedule** tables for March 12 and March 13, an **Event Organizing Desk** contact card, quick/social links, and a **Back to Top** footer.

---

## Repository Structure

```text
.
├── README.md
├── index.html                                  # Spiti Valley Travel Information Webpage
├── interactive_simple_calculator.html          # Interactive Simple Calculator
├── online_event_registration_page.html         # TechNova 2026 Event Registration Page
├── cs_204_responsive_college_course_page.html  # CS 204 Responsive College Course Page
└── techsphere_2027_college_event_website.html  # TechSphere 2027 College Tech Fest Website
```

---

## Getting Started

Because every project is a self-contained HTML file, no package installation or build tool is required.

### 1. Clone the Repository
```bash
git clone https://github.com/anubhavchand/<your-repo-name>.git
cd <your-repo-name>
```

### 2. Run Locally
- **Direct Browser Launch:** Double-click any `.html` file to open it directly in Chrome, Edge, Firefox, or Safari.
- **VS Code Live Server:** Open the folder in VS Code, right-click any `.html` file, and choose **Open with Live Server**.

> **Note:** `interactive_simple_calculator.html` and `online_event_registration_page.html` load Tailwind CSS and Google Fonts via CDN, so an active internet connection is recommended for full styling.

### 3. Deploy with GitHub Pages
1. Push all files to your GitHub repository.
2. Go to **Settings → Pages** in your repository.
3. Under **Branch**, select `main` and `/ (root)`, then click **Save**.
4. Your primary page (`index.html`) will go live at `https://anubhavchand.github.io/<your-repo-name>/`, and each additional project will be accessible at `https://anubhavchand.github.io/<your-repo-name>/<filename>.html`.

---

## Skills & Concepts Demonstrated

- **Semantic HTML5 & Accessibility:** Proper landmark hierarchy, ARIA attributes (`aria-live`, `aria-modal`, `aria-label`), form labels, and keyboard-friendly dialogs.
- **Modern CSS3 Layouts:** CSS Custom Properties, Flexbox, CSS Grid, responsive media queries, pure CSS mobile menus, hover micro-interactions, and inline SVG graphics.
- **Utility-First Styling:** Rapid responsive UI development with Tailwind CSS.
- **Vanilla JavaScript:** DOM manipulation, event delegation with `addEventListener`, HTML5 Constraint Validation API, dynamic state transitions, and clipboard copy functionality.

---

## Author

**Anubhav Chand**  
RU ID: `RU-26-01803` | Course: **B.Tech AI/ML – IBM**  
GitHub: [@anubhavchand](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fanubhavchand)

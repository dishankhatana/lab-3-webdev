# My Portfolio — Dishan Khatana

A clean, responsive personal portfolio webpage built using pure HTML5 and CSS3. It showcases an introduction, developer profile, skills, and beginner web development projects without relying on external frameworks or JavaScript.

## Features

- **Fixed Navigation Header**: Sticky top navigation bar with smooth anchor scrolling (`#about`, `#skills`, `#projects`, `#contact`) and animated underline hover effects.
- **Hero Section**: Introduces Dishan Khatana with responsive typography (`clamp()`) and an interactive circular initials badge (`DK`).
- **Responsive Grid Layouts**:
  - **Skills Section**: 3-column CSS Grid displaying current proficiency levels in HTML, CSS, and Responsive Design.
  - **Projects Section**: 2-column CSS Grid highlighting completed beginner web projects.
- **Interactive Micro-Animations**: Smooth CSS transitions and hover states across navigation links, skill cards, project cards, and the profile badge.
- **Accessibility & Mobile Support**:
  - Semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`) with ARIA labels.
  - Mobile-friendly layout adjustments for screens narrower than `650px`.
  - Respects user system settings via `@media (prefers-reduced-motion: reduce)`.

## Technologies Used

- **HTML5** (Semantic structure)
- **CSS3** (Flexbox, CSS Grid, Custom Transitions, Media Queries)

## Project Structure

```text
├── home.html    # Main portfolio webpage containing HTML structure and embedded CSS
└── README.md    # Project documentation

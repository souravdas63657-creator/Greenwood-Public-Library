# Greenwood Public Library

A minimal, editorial-style landing page for **Greenwood Public Library**, built with semantic HTML and **Tailwind CSS CLI**. This project demonstrates modern UI/UX patterns—including large light-weight typography, asymmetrical bento grids, newspaper-style text columns, and hardware-accelerated hover transitions—without external CSS frameworks or custom web fonts.

## ✨ Features & Sections

1. **Minimal Sticky Navbar** — Frosted-glass backdrop blur (`backdrop-blur-md`), status badge ("Open Sat"), animated pseudo-element link underlines, and a color-inverting "Visit Us" pill button.
2. **Editorial Hero** — Spacious light-weight serif headline, dual CTAs, hover-zoom feature image, staggered entry animations, and a 4-column stats bar.
3. **Interactive Sections Grid** — 6 library wing cards with distinct pastel hover backgrounds and `group-hover` text transitions.
4. **Gallery Grid** — 2×2 responsive image grid with `overflow-hidden` scale effects and floor/location tags.
5. **Values Bento Grid** — Asymmetrical column-span layout with subtle pastel surfaces (`slate`, `emerald`, `amber`, `rose`, `violet`, `zinc`) and interactive hover states.
6. **Editorial About** — Newspaper-style multi-column prose using Tailwind's `columns-1 sm:columns-2` utility.
7. **Membership Plans** — 4-column responsive grid featuring an intro card and Basic, Student (with an absolute-positioned "Popular" badge), and Family image-header cards.
8. **Testimonial** — Editorial quote with a circular avatar transitioning smoothly from `grayscale` to full color on hover.
9. **Contact CTA Block** — Rounded, tinted `bg-emerald-50` block with address, hours, directions, and `mailto:` link.
10. **Events Grid** — 4-column blog-style grid with hover-zoom thumbnails and dates.
11. **Multi-Column Footer** — Brand, Pages, Sections, and Details columns, inline SVG social circles, and a bottom legal bar.

## 🛠️ Tech Stack

- **HTML5** (Semantic markup)
- **Tailwind CSS CLI** (Native utility classes + custom `@keyframes` for staggered fade-up animations)
- **System Typography** (Zero external font dependencies)

## 📁 Project Structure

```text
greenwood-public-library/
├── dist/
│   └── output.css       # Compiled Tailwind CSS
├── src/
│   └── input.css        # Tailwind directives & custom keyframes
├── index.html           # Main landing page
├── package.json
└── README.md

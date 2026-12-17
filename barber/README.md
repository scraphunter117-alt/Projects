# Kopitiam Cuts — Module 1 UX/UI Project

Landing page for a fictional barber shop in Tampines, Singapore.
Simple on purpose: plain HTML + CSS + Bootstrap basics only. No JavaScript at all.

## Target user, problem, solution (for oral)
- Target user: busy men in Tampines/east Singapore who need a haircut.
- Problem: they do not know the price, how long the queue is, or which barber they will get.
- Solution features: price list up front, barber profiles to choose from, booking enquiry form, opening hours and location.

## Files
- `index.html` — all content and structure
- `style.css` — our own styles
- `assets/hero.jpg` — AI-generated champion (hero) image
- `assets/logo.png` — AI-generated logo
- `assets/bootstrap.min.css` — Bootstrap 5 framework (local copy, so the page works offline)

## Handout checklist → where it is
| Requirement | Where |
|---|---|
| Business landing page, target user + problem + features | Hero text + green problem strip in `index.html` |
| Inner site navigation | Navbar links: Home / Services / Barbers / FAQ / Visit / Book (`href="#services"` etc.) |
| HTML validation, no errors | Validated with html5lib strict parser: no errors |
| 3+ element types beyond body/head/html/p/div/a | header, nav, main, section, article, h1–h3, img, ul/li, table, form, input, select, textarea, button, address, footer |
| Font property change | `style.css` body font-family + headings serif font |
| ID selector | `#mainNav` and `#siteFooter` in `style.css` |
| Class selector | `.btn-brass`, `.hero`, `.price` etc. in `style.css` |
| Padding | `.btn-brass`, `.hero`, `.section-pad` |
| Margin | `.hero h1`, `.section-title`, `.price` |
| Border (box model) | `.service-card.featured` gold border |
| Media query affecting layout | `@media (max-width: 768px)` in `style.css`: smaller hero, stacked flex row, full-width buttons, stacked nav |
| Bootstrap: 3+ components | Navbar, Cards (services + barbers), Badge ("Most popular"), Table, Form controls, Buttons |
| Bootstrap: 1 layout tool | Grid: `.row` + `.col-md-6 .col-lg-3` columns |
| Responsive layout (Flexbox / Bootstrap rows-columns) | Bootstrap grid for cards/form; Flexbox `.problem-flex`, `.footer-flex`, `.hours-list li` |
| AI champion image | `assets/hero.jpg` (prompt below) |
| AI logo image | `assets/logo.png` (prompt below) |
| Mobile + desktop up to 1580px | Bootstrap container + media query; checked at 390px and 1440px |

## AI image prompts used
- Hero: "Wide hero photograph for a Singapore barber shop landing page: warm vintage-modern barbershop interior, a barber giving a precise fade haircut to a seated customer in a leather barber chair, dark green and brass tones, warm pendant lighting, mirrors and shelves of grooming products in background, shallow depth of field, photorealistic, no text"
- Logo: "Minimal logo emblem for a barber shop called KOPITIAM CUTS: crossed straight razor and scissors inside a circular badge, brass gold line art on deep dark green background, vintage barbershop style, clean vector logo, the words KOPITIAM CUTS curved under the emblem"

## Notes for oral
- The booking form is front-end only: it has no backend, so submitting does not send data. Say this honestly if asked.
- Bootstrap is loaded from a local file in `assets/`, not a CDN, so the page still works without internet.
- No JavaScript is used. Navigation is plain anchor links; the layout is CSS + Bootstrap grid/Flexbox.

## Deployment plan (not done yet — needs Mohamad approval)
- Option A (safest): new folder `barber/` in the existing Projects repo → https://scraphunter117-alt.github.io/Projects/barber/ — does not touch BodyLog root or /bawang/.
- Option B: separate new GitHub repo `kopitiam-cuts` with GitHub Pages → cleaner for LMS link.
- Submit via LMS: GitHub link + ZIP of this folder (index.html, style.css, assets/, README.md).

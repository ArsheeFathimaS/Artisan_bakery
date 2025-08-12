# Artisan Bakery Website

A clean, responsive bakery website that demonstrates **Ben Shneiderman’s 8 Golden Rules of Interface Design** in a real project. Built as a learning and showcase project for usable, delightful UI on the web.

> **Focus:** Applying usability principles (consistency, feedback, error-prevention, etc.) in a simple, production‑ready static site.

---

## ✨ Features

- Responsive layout for mobile, tablet, and desktop
- Clear navigation with consistent styles and behavior
- Menu/Products section with appetizing imagery and pricing
- About / Story section for brand narrative
- Contact / Order form with basic validation
- Smooth scrolling, focus states, and accessible semantics
- Lightweight assets and fast load times

---

## 🧭 Site Map / Pages

- **Home** — Hero banner, featured items, quick CTAs
- **Menu** — Categorized items (breads, pastries, cakes), prices, tags (veg/eggless)
- **About** — Story, values, hygiene and process highlights
- **Contact / Order** — Address, map, timings, form to enquire/place a custom order
- **Footer** — Links, social, email, phone, opening hours

*(Adjust the list above to match your actual pages.)*

---

## 🧑‍🍳 Applying Shneiderman’s 8 Golden Rules

1. **Strive for Consistency**  
   - Uniform colors, typography, and button styles across all pages.  
   - Reused components: header, footer, cards, and input fields.

2. **Seek Universal Usability**  
   - Responsive grid; tap‑friendly targets; alt text for images.  
   - Legible contrast ratios; supports keyboard navigation.

3. **Offer Informative Feedback**  
   - Hover states, active link styles, and form validation messages.  
   - Loading indicators (if used for async actions).

4. **Design Dialogs to Yield Closure**  
   - After form submit, show a clear success/thank‑you message.  
   - Order/enquiry flow ends with confirmation and next steps.

5. **Prevent Errors**  
   - Constrain inputs (eg. email/phone patterns), disable submit until valid.  
   - Clear labels and placeholders; required field indicators.

6. **Permit Easy Reversal of Actions**  
   - Editable form fields; reset/clear button where appropriate.  
   - Non‑destructive navigation; back to top and back links.

7. **Support Internal Locus of Control**  
   - Predictable navigation, visible CTAs, and no surprise popups.  
   - Users can start, pause, and resume tasks on their terms.

8. **Reduce Short‑Term Memory Load**  
   - Clear visual hierarchy, chunked content, and descriptive headings.  
   - Persistent navigation and breadcrumbs (if multi‑level).

---

## 🛠 Tech Stack

- **Frontend:** HTML5, CSS3, JavaScript (Vanilla)  
- **Styling:** CSS modules/utility classes (optionally Bootstrap/Tailwind)  
- **Tooling:** None required (static site). You can serve locally with any static server.

---

## 🚀 Getting Started

### Option A — Open directly (static)
1. Download or clone the repo:
   ```bash
   git clone https://github.com/ArsheeFathimaS/Artisan_bakery.git
   cd Artisan_bakery
   ```
2. Open `index.html` in your browser.

### Option B — Run a local static server (optional)
```bash
# Using Node (serve) 
npx serve .

# Or Python 3
python -m http.server 5173
```

Then visit `http://localhost:5173` (or the port shown in your terminal).

---

## 📂 Suggested Folder Structure

```
Artisan_bakery/
├─ index.html
├─ pages/
│  ├─ menu.html
│  ├─ about.html
│  └─ contact.html
├─ assets/
│  ├─ css/
│  │  └─ styles.css
│  ├─ img/
│  │  ├─ hero.jpg
│  │  └─ products/...
│  └─ js/
│     └─ main.js
└─ README.md
```

*(Adjust to match your actual files.)*

---

## 🎯 Accessibility & UX Checklist

- [ ] Sufficient color contrast (WCAG AA)  
- [ ] Keyboard navigable (Tab order, :focus styles)  
- [ ] Alt text on meaningful images  
- [ ] Labels tied to inputs (`<label for>` / `id`)  
- [ ] Forms announce errors clearly and inline  
- [ ] Headings follow a logical structure (H1 → H2 → H3)  
- [ ] Touch targets ≥ 44×44 px on mobile  
- [ ] No content shifts during load (CLS kept low)

---

## 🧪 Testing (Manual)

- Validate HTML/CSS using W3C validators.  
- Test on Chrome, Firefox, Safari, Edge.  
- Test on iOS Safari and Android Chrome (small, medium, large viewports).  
- Try keyboard‑only navigation and screen reader quick scan.

---

## 📸 Screenshots

> Add screenshots or a short GIF here to showcase the UI and micro‑interactions.

```
/assets/img/screenshots/home.png
/assets/img/screenshots/menu.png
/assets/img/screenshots/contact.png
```

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!  
1. Fork the repo  
2. Create a branch (`feat/new-section`)  
3. Commit changes (`git commit -m "Add new section"`)  
4. Push and open a Pull Request

---

## 📝 License

This project is licensed under the **MIT License**. See `LICENSE` for details.

---

## 🙏 Acknowledgements

Inspired by **Ben Shneiderman’s 8 Golden Rules of Interface Design** and general UX best practices.

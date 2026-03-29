"# Drone-Product" 
# DJI Mavic 4 Pro — Product Page

A responsive product landing page for the DJI Mavic 4 Pro drone, built with pure HTML and CSS — no frameworks, no JavaScript.

---

## Project Structure

```
dji-mavic-4-pro/
├── index.html
├── css/
│   ├── style.css      # Main styles & CSS variables
│   └── media.css      # Responsive breakpoints
└── images/
    ├── imgi_1_hero-img-CYauTLx2.png
    ├── imgi_6_related-products-1-D4JR6uDa.png
    ├── imgi_7_related-products-2-OSxMogX9.png
    ├── imgi_8_related-products-3-DDld9RDW.png
    ├── imgi_9_related-products-4-bI1kHqI6.png
    ├── download (1).svg   # Visa
    ├── download (2).svg   # PayPal
    └── download (28).svg  # Mastercard
```

---

## Sections

| Section | Description |
|---|---|
| **Navbar** | Fixed navigation with smooth underline hover effect |
| **Home / Hero** | Product image, price, discount badge, and CTA buttons |
| **Compare** | Feature comparison table against 3 competitors |
| **Rating & Reviews** | Sticky rating sidebar + customer review cards |
| **Related Products** | 4 accessory cards with hover zoom effect |
| **Footer** | Social links, quick links, and payment method logos |

---

## Technologies Used

- HTML5
- CSS3 (Custom Properties, Float layout)
- Google Fonts — Exo (100–900)
- Font Awesome 6.5.1 — icons

---

## Responsive Breakpoints

| Breakpoint | Layout |
|---|---|
| `> 1024px` | Desktop — multi-column layouts |
| `≤ 1024px` | Tablet/Mobile — single column, stacked sections |

---

## CSS Variables (`:root`)

```css
--main-color: #8E51FF
--text-color: #333
--footer-color: #99a1af
--span-color: #a684ff
--bg-section: #f5f3ff
--bg-cell: #ede9fe
--text-cell: #7008e7
--star-color: #fdc700
--border-color: #ddd6ff
--anchor-color: #7f22fe
--winner-color: #00c951
--border-radius-pill: 50px
--border-muted: #e5e5e5
--transition-base: all 0.3s ease
```

---

## Reusable Utility Classes

| Class | Purpose |
|---|---|
| `.centered-icon` | Centers an icon inside a positioned parent using `position: absolute` |
| `.badge-pill` | Pill-shaped label — used on product tags, discounts, and table badges |
| `.clear` | Float clearfix |

---

## How to Run

No build tools needed. Open `index.html` directly in any browser.

```bash
# Clone the repo
git clone https://github.com/your-username/dji-mavic-4-pro.git
cd dji-mavic-4-pro

# Open in browser
open index.html
```

Or use the **VS Code Live Server** extension — right-click `index.html` → Open with Live Server.

---

## Author

DJI Mavic 4 Pro Product Page — 2025

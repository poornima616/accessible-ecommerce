# Anji Shop — Accessible & Responsive E-Commerce Application

![Anji Shop Banner](https://images.unsplash.com/photo-1483985988355-763728e1935b?w=1200&q=80)

> A fully functional, accessible, and responsive e-commerce web application built with vanilla HTML5, CSS3, and JavaScript (ES6+). Designed and developed by **Poornima**.

---

## Project Overview

Anji Shop is a premium e-commerce platform featuring a complete shopping flow — from product discovery to order confirmation — built entirely without frontend frameworks. Priced in **Indian Rupees (₹)** and designed with WCAG 2.0 AA compliance.

- **Semantic HTML5** and document structure
- **CSS architecture** with custom properties and responsive layouts
- **Vanilla JavaScript** ES6+ with modular code organization
- **Web Accessibility** (WCAG 2.0 AA compliance)
- **UX/UI Design** patterns from real commercial platforms
- **Browser APIs** (LocalStorage, URLSearchParams, History)

---

##  Features

###  Shopping Experience
- **Home Page** — Hero banner, featured products, category grid, best sellers, customer reviews, newsletter signup
- **Product Listing** — 16 sample products with search, category filter, price range filter, and 5 sort options
- **Product Details** — Full product info, quantity selector, related products, stock status
- **Shopping Cart** — Persistent cart with quantity controls, removal, subtotal/tax/shipping calculation
- **Checkout** — Multi-section form with real-time validation, order summary, and payment simulation
- **Order Confirmation** — Order summary, order ID, estimated delivery date

###  Authentication (Demo)
- **Registration** — Full form validation, password strength meter, duplicate email detection
- **Login** — Email & password validation, session persistence in LocalStorage
- **Logout** — Session clearing with redirect
- **Password Visibility Toggle** on all password fields
- **Auto-login after registration**

###  Product Features
- 16 curated products across 6 categories (Electronics, Clothing, Footwear, Bags, Home, Sports)
- Product badges (Best Seller, New, Sale, Top Rated, etc.)
- Discount percentage display
- Star ratings and review counts
- Stock availability status

###  Filtering & Search
- Full-text search across product name, description, and category
- Filter by 6 categories
- Filter by 5 price ranges
- Sort by: Default, Price Low→High, Price High→Low, Top Rated, Name A→Z, Name Z→A
- Real-time filtering with debounced search
- URL parameter support (e.g., `products.html?cat=electronics`)
- "No results" state with reset option

---

## Accessibility Features (WCAG 2.0)

| Feature | Implementation |
|---------|----------------|
| **Skip Navigation** | "Skip to main content" link, visible on focus |
| **Semantic HTML** | `<header>`, `<nav>`, `<main>`, `<footer>`, `<article>`, `<section>`, `<aside>`, `<fieldset>` |
| **Heading Hierarchy** | Correct H1→H6 order on every page |
| **Alt Text** | Descriptive alt attributes on all images |
| **ARIA Labels** | `aria-label`, `aria-labelledby`, `aria-describedby` throughout |
| **ARIA Live Regions** | Cart count, product count, toast notifications, form errors |
| **ARIA States** | `aria-expanded`, `aria-current`, `aria-invalid`, `aria-required` |
| **Keyboard Navigation** | Full tab-order support, ESC to close mobile nav |
| **Visible Focus Indicators** | 3px solid outline on all interactive elements |
| **Color Contrast** | Minimum 4.5:1 ratio for all text |
| **Non-Color Communication** | Error icons + text, not just red borders |
| **Form Labels** | Explicit `<label for>` on every form field |
| **Error Messages** | `role="alert"` with descriptive text, field-specific |
| **Screen Reader Nav** | Landmark roles, `role="list"`, `role="listitem"` |
| **High Contrast Mode** | Respects `prefers-contrast: high` media query |
| **Reduced Motion** | Respects `prefers-reduced-motion: reduce` |
| **Print Styles** | Clean print layout removing decorative elements |
| **Touch Targets** | Minimum 44×44px interactive area |

---

## 📱 Responsive Design

| Breakpoint | Width | Layout |
|-----------|-------|--------|
| Mobile S | 320px | Single column, stacked nav |
| Mobile | 320–480px | 2-column product grid |
| Tablet | 481–768px | 3-col categories, stacked checkout |
| Laptop | 769–1024px | 2-col product+filters layout |
| Desktop | 1025–1280px | Full 4-col product grid |
| Large | 1280px+ | Expanded hero with image |

**Features:**
- Hamburger mobile navigation with overlay
- Responsive CSS Grid and Flexbox throughout
- `clamp()` for fluid typography
- Flexible images with `object-fit`
- Touch-friendly button sizes (`min-height: 44px`)
- No horizontal scrolling at any breakpoint

---

##  Project Structure

```
accessible-ecommerce/
│
├── index.html              # Home page
├── products.html           # Product listing page
├── product-details.html    # Individual product page
├── cart.html               # Shopping cart
├── login.html              # User login
├── register.html           # User registration
├── checkout.html           # Checkout form
├── order-success.html      # Order confirmation
│
├── css/
│   ├── style.css           # Main stylesheet (design system + components)
│   ├── responsive.css      # Media queries and breakpoints
│   └── accessibility.css   # Accessibility-specific styles
│
├── js/
│   ├── products.js         # Product data, card builder, utility functions
│   ├── app.js              # Shared app logic: nav, cart, toast, auth nav
│   ├── cart.js             # Cart page: render, quantity, remove
│   ├── auth.js             # Registration, login, form validation
│   └── checkout.js         # Checkout form, order placement
│
├── assets/
│   └── images/             # (Product images served from Unsplash CDN)
│
└── README.md
```

---

##  Getting Started

### Prerequisites
- Any modern web browser (Chrome, Firefox, Safari, Edge)
- No build tools, Node.js, or npm required

### Running Locally

**Option 1 — Direct File Open:**
```
Double-click index.html to open in your browser
```

**Option 2 — VS Code Live Server (Recommended):**
```bash
# Install Live Server extension in VS Code
# Right-click index.html → "Open with Live Server"
```

**Option 3 — Python HTTP Server:**
```bash
cd accessible-ecommerce
python -m http.server 3000
# Open http://localhost:3000
```

**Option 4 — Node.js serve:**
```bash
npx serve .
```

---

##  Testing Guide

### Manual Testing Checklist

#### Registration & Login
- [ ] Register with valid email and password (8+ chars, 1 uppercase, 1 number)
- [ ] Verify error messages appear for invalid inputs
- [ ] Check password strength bar updates as you type
- [ ] Log in with registered credentials
- [ ] Verify greeting appears in navbar
- [ ] Log out and verify session is cleared

#### Shopping Flow
- [ ] Browse home page, click featured product
- [ ] Add product to cart from card button (quick add)
- [ ] Add product to cart from details page with quantity > 1
- [ ] Check cart count badge updates
- [ ] Open cart, change quantities, remove items
- [ ] Verify subtotal/total recalculates
- [ ] Proceed to checkout, fill form
- [ ] Submit order, verify order confirmation page

#### Search & Filters
- [ ] Type in search bar on products page
- [ ] Select a category filter
- [ ] Select a price range
- [ ] Change sort order
- [ ] Reset all filters
- [ ] Test URL params: `products.html?cat=electronics`

#### Keyboard Navigation
- [ ] Tab through entire home page
- [ ] Open/close mobile nav with keyboard
- [ ] Add to cart using Enter key
- [ ] Navigate form with Tab/Shift+Tab
- [ ] Use ESC to close mobile menu

#### LocalStorage Persistence
- [ ] Add items to cart, close browser, reopen — cart should persist
- [ ] Log in, close browser, reopen — session should persist
- [ ] Place order, check `shop_last_order` in DevTools → Application → LocalStorage

---

## 🛠️ Technologies Used

| Technology | Purpose |
|-----------|---------|
| **HTML5** | Semantic markup, accessibility attributes |
| **CSS3** | Custom properties, Grid, Flexbox, animations |
| **JavaScript ES6+** | Modules, destructuring, arrow functions, template literals |
| **LocalStorage** | Cart persistence, user sessions, order data |
| **Font Awesome 6.5** | Icon library |
| **Google Fonts** | Inter (body) + Poppins (headings) |
| **Unsplash CDN** | Product and banner images |

---

##  Design System

### Color Palette
| Token | Value | Use |
|-------|-------|-----|
| `--primary` | `#6366f1` | Buttons, links, accents |
| `--primary-dark` | `#4f46e5` | Hover states |
| `--secondary` | `#f59e0b` | Stars, highlights |
| `--success` | `#10b981` | Success messages |
| `--error` | `#ef4444` | Error messages |

### Typography
- **Display (headings):** Poppins 600/700/800
- **Body:** Inter 400/500/600

### CSS Architecture
- **CSS Custom Properties** for all design tokens
- **BEM-inspired naming** for component classes
- **Mobile-first responsive** with progressive enhancement
- **No external CSS framework** — fully hand-crafted

---

##  Future Improvements

- [ ] Product image gallery with thumbnail carousel
- [ ] Wishlist / saved items feature
- [ ] Product reviews and ratings system
- [ ] User profile / order history page
- [ ] Advanced search with autocomplete
- [ ] Dark mode (respects `prefers-color-scheme`)
- [ ] Product comparison feature
- [ ] Real backend integration (Node.js / Firebase)
- [ ] PWA support with service worker
- [ ] Advanced analytics with GA4
- [ ] Multi-language (i18n) support
- [ ] Real payment integration (Stripe)

---

##  Screenshots

> Open each page in a browser to view the live application:
> - Home: `index.html`
> - Products: `products.html`
> - Details: `product-details.html?id=1`
> - Cart: `cart.html`
> - Checkout: `checkout.html`

---

##  Contributing

This is a portfolio project. Feel free to fork it and use it as a base for your own projects.

---

##  License

MIT License — Free to use for personal and commercial projects.

---

<div align="center">

**Built  by Poornima for accessibility, clean code, and great UX**

*@ 2026 Anji Shop. All Rights Reserved. Designed & Developed by Poornima*

</div>


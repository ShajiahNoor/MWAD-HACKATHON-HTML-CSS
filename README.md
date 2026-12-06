# Sahulat — One App for Everyday Services (Home Services UI)

**Track:** MWAD-Batch-24 (Modern Web & App Development — Basic Level)  
**Event:** Saylani IT FemHack 2026  

---

## Project Overview

**Sahulat** is a responsive customer-facing front-end web application designed for Pakistan's everyday super app. Built using **HTML5, CSS3, Bootstrap 5.3, and Font Awesome**, the project follows the **Sahulat Light Mode Design System** (`#1E7A3E` Sahulat Green, `#2E9B4F` Fresh Green, `#1D5FA8` Sahulat Blue, `#0F2A4A` Ink, and `#F3F8F4` Mint Surface) with the **Inter** font family.

---

## Overall Code & File Structure

The codebase is organized cleanly into semantic HTML and modular stylesheets without external backend dependencies:

```text
sahulat-home-services/
├── index.html          # Complete 6-section customer journey (Header to Footer)
├── style.css           # Sahulat Design System variables, cards, forms & status chips
├── responsive.css      # Flexbox helpers & media queries for 1280px, 768px & 375px
├── README.md           # Project documentation, screenshots & AI declaration
└── assets/
    └── images/
        ├── sit-logo.png
        ├── hero-bg.jpg
        ├── footer-bg.jpg
        ├── bilal-ahmed.jpg
        ├── usman-tariq.jpg
        ├── kamran-siddiqui.jpg
        ├── sanaullah-khan.jpg
        ├── zeeshan-raza.jpg
        ├── farhan-hashmi.jpg
        ├── screenshot-desktop-1280.png
        ├── screenshot-tablet-768.png
        └── screenshot-mobile-375.png
```

---

## Key Screens & Features Implemented

1. **Sticky Navigation Header (`index.html`, `style.css`):** Fixed top header featuring the Saylani IT (`SIT`) + Sahulat logo and smooth-scroll navigation links accessible from every section.
2. **Landing Page (`#landing`):** High-contrast hero banner with search & area selector, Sahulat quality guarantee card, quick platform stats bar, and 4 everyday service category cards (*Home Services, Health, Bills & Top-ups, Education*).
3. **Provider Listing (`#providers`):** Responsive 2-column grid of verified home service specialists with category filter pills, dropdown filters, ratings, areas served, and profile photos.
4. **Provider Profile (`#profile`):** Detailed specialist view showcasing years of experience, transparent PKR price range, areas served, and a direct **Book Now** button.
5. **Booking Form (`#booking`):** Validated booking request form (*Full Name, Pakistani Phone Format `03XX-XXXXXXX`, Area, Date, Time Slot, and Notes*) using HTML5 attributes (`required`, `pattern`, `minlength`) and CSS `:user-invalid` / `:valid` feedback states.
6. **My Bookings (`#my-bookings`):** Service request tracker displaying status chips (*Confirmed, Pending, Completed, Cancelled*).
7. **Floating Back-to-Top Button:** Quick-return button fixed at the bottom-right corner for smooth navigation.

---

## How to Run Locally

1. Download or clone this repository:
   ```bash
   git clone https://github.com
   ```
2. Open the project folder and double-click **`index.html`** (or launch via **VS Code Live Server**) in any web browser.
3. No server setup or package installation is required.

---

## Responsive Screenshots

| Desktop (`1280px`) | Tablet (`768px`) | Mobile (`375px`) |
| :---: | :---: | :---: |
| ![Desktop View](./assets/images/screenshot-desktop-1280.png) | ![Tablet View](./assets/images/screenshot-tablet-768.png) | ![Mobile View](./assets/images/screenshot-mobile-375.png) |

---

## AI Usage Declaration

In accordance with the Saylani IT FemHack 2026 rules, AI tools were used strictly for:
* **Debugging & Fixing Mistakes:** Identifying and resolving minor HTML/CSS layout, responsiveness, and syntax mistakes during development.
* **Generating Profile Images:** Creating the individual service provider profile portraits stored in `./assets/images/`.

All overall code architecture, design system implementation, styling, and responsiveness testing (`375px`, `768px`, `1280px`) were built, assembled, and verified by the participant.

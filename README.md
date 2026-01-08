# Website Redesign Project: Hi-Tech Sky Energy

## 1. Project Objective

This project is a complete redesign of the 4-page static website for Hi-Tech Sky Energy, built with a new "Eco-Modern" theme. The objective was to modernize the design, improve user experience, and ensure the site is fully responsive across all devices (mobile, tablet, and desktop).

## 2. Technologies Used

* **HTML5:** For semantic structure.
* **CSS3 (Custom):** For all custom styling.
* **Bootstrap 5.3.3:** For the core layout, grid system, and components.
* **Bootstrap Icons:** For modern, lightweight iconography.
* **Google Fonts:** To import the 'Merriweather' (serif) and 'Lato' (sans-serif) font families.

## 3. Summary of Major Changes & Improvements

This design was built from the ground up with a new philosophy.

### 🎨 Global Changes (Site-Wide)

* **Color Palette:** A new "Eco-Modern" theme was implemented.
    * **Primary:** `#00695C` (a deep, professional green)
    * **Body Background:** `#FDFBF6` (a soft, creamy off-white)
    * **Footer:** `#2a2a2a` (a soft dark color)
* **Typography:** A new font-stack was imported to create a more elegant feel.
    * **Headings:** 'Merriweather' (a strong serif)
    * **Body Text:** 'Lato' (a clean sans-serif)
* **Navigation Bar (Header):**
    * Redesigned using the `.navbar-custom` class to be white with a prominent **3px solid green bottom border** and a modern box-shadow.
* **Footer:**
    * Re-structured to a **3-column layout** (Company Info, Links, Contact).
    * Social media icons were redesigned as circular links.
* **Buttons:**
    * All buttons were redesigned to be **pill-shaped** (`border-radius: 50px`) for a softer, modern aesthetic.

### 📄 Page-Specific Improvements

#### **i. Home Page (`index.html`)**

* **Hero Section:** A **split-screen static hero** (text on left, image on right) was implemented for a modern, direct landing.
* **Carousel Requirement:** The image slider was moved to its own "Featured Projects" section with a dark background.
* **Card Design:** A new `.card-custom` style was created, featuring a flat design with the icon inside the card body.

#### **ii. About Us Page (`about.html`)**

* **Page Header:** A **full-width dynamic hero section** (`.page-hero-section`) with a background image and dark overlay was added.
* **Stats Section:** A **high-contrast stats bar** (`.stats-section`) was created on a solid green background for a bold, clean look.
* **Team Section:** New **`.team-card`** styling was created, featuring **circular profile images**.

#### **iii. Products & Gallery Page (`gallery.html`)**

* **Page Header:** Uses the same dynamic `.page-hero-section` as the About page for thematic consistency.
* **Card Design:** A new **`.gallery-card-custom`** was designed. This card features the title as a **text overlay** on the bottom of the image and a subtle **zoom-on-hover** effect.

#### **iv. Contact Us Page (`contact.html`)**

* **Layout:** The page structure was re-ordered to feature the **Google Map at the top** of the content, rather than the bottom.
* **Styling:**
    * The contact form uses a new `.form-control-custom` style for its inputs.
    * The contact details are presented in a clean, self-contained box (`.contact-details-custom`).
* **Functionality:** A JavaScript-powered **success alert** on form submission is retained to meet the project requirements.
# Daily Limited Motors - Project Documentation

This documentation provides an overview of the structural, design, and functional elements of the website developed for **Daily Limited Motors**, a premium car sales dealership.

---

## 1. Project Structure

The project consists of three interconnected HTML files and is completely self-contained, requiring no external frameworks, libraries, or stylesheets.

```
c:\Web app\
│
├── index.html        # Home Page (dealership highlights, stats, company quote)
├── inventory.html    # Inventory Page (vehicle listings, interactive filtering, specifications table)
├── contact.html      # Contact Page (showroom hours, interactive inquiry form, details block)
└── README.md         # Project Documentation (this file)
```

---

## 2. Page Specifications

### A. Home Page (`index.html`)
The home page acts as the entry point for customers.
- **Hero Banner:** A showcase section containing dynamic heading typography, a subtitle, call-to-action buttons, and a structured image placeholder box where dealership promotional imagery can be placed.
- **Features Grid:** Highlights the key selling points (Certified Vehicles, Flexible Financing, Expert Support) using card layouts.
- **Company Blockquote:** An elegant quote block emphasizing the company mission statement.
- **Quick Statistics Grid:** Renders dealership achievements (Veholes Sold, Customer Satisfaction Rate, Years in Business).
- **Dealership Details:** A custom definition list (`<dl>`) showing the address, sales phone number, accepted payment methods, and dealer license number.

### B. Inventory Page (`inventory.html`)
The inventory page lists the current showroom stock.
- **Vehicle Classification Filter:** An interactive navigation bar using client-side JavaScript to display/hide vehicles dynamically based on their category tag (`sedan`, `suv`, `sports`).
- **Vehicle Card Grid:** Multiple vehicle display cards presenting specifications (Year, Engine, Mileage, Transmission, Price) and call-to-action buttons targeting the inquiry form.
- **Specifications Table:** A comparative structure listing the fuel economy, horsepower, drivetrain, and pricing for easy scanning.
- **Purchase Requirements List:** An unordered list outlining the documents needed for buying a vehicle.

### C. Contact Page (`contact.html`)
The contact page handles showroom communication and operational hours.
- **Showroom Details:** Details about the address, representative contact number, and general email inbox.
- **Hours of Operation:** A collection of HTML5 `<details>` and `<summary>` elements to expand and collapse business hours based on week, Saturday, and Sunday rules.
- **Inquiry Form:** A feedback form containing inputs for name, email address, phone number, a radio button group for contact preferences, a dropdown menu for vehicle interests, and a text area for message inquiries.
- **Map Section:** A placeholder container for inserting local showroom navigation maps.

---

## 3. Design & Styling System

The user interface uses a consistent modern CSS system styled directly within the `<style>` block of each HTML page.

### Color Palette (CSS Variables)
- **Background (`--bg`):** Slate dark (`#0f172a`)
- **Surface Panels (`--surface`):** Light slate (`#1e293b`)
- **Cards (`--card`):** Soft gray-blue (`#334155`)
- **Accent Color (`--accent`):** Warm gold (`#f59e0b`)
- **Accent Hover (`--accent-hover`):** Darker gold (`#d97706`)
- **Text Color (`--text`):** Cool white (`#f8fafc`)
- **Muted Text (`--text-muted`):** Blue-gray (`#94a3b8`)

### Typography
The font family is set to `'Montserrat', 'Segoe UI', Helvetica, Arial, sans-serif` for clean readability across modern browsers. Headings use bold letter spacing, while paragraphs are formatted with a comfortable line-height of `1.6`.

### Responsiveness (Layout)
All pages are designed with responsiveness in mind:
- **Flexbox & Grid Layouts:** Flexible box components adjust naturally as screen width changes.
- **CSS Media Queries:** Optimize navigation bars, grids, forms, and tables on smaller mobile screens.

---

## 4. How to View and Modify

### Viewing the Site
To view the website locally, open [index.html](file:///c:/Web%20app/index.html) in any web browser. Navigating between pages is supported via the top navigation bar.

### Adding Car Images
Image placeholders have been set up in both the main home banner and the inventory cards. To load actual images:
1. Place your vehicle image files (e.g., `jpeg`, `png`, or `webp` formats) inside a folder named `assets`.
2. Locate the `.image-placeholder-box` or `.car-image-placeholder` classes in the HTML files.
3. Replace the placeholder containers with `<img>` tags pointing to the correct image paths:
   ```html
   <img src="assets/my-car.jpg" alt="Car Description" class="your-image-style">
   ```

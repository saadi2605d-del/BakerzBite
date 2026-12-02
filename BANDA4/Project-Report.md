# Bakerz Bite — Project Report

**Project role:** Banda 4 — Website Content and Documentation  
**Project type:** Responsive bakery product showcase / front-end website  
**Repository:** https://github.com/saadi2605d-del/BakerzBite  
**Prepared for:** Bakerz Bite Team

## 1. Project Overview

Bakerz Bite is a front-end bakery website that presents bakery products in a simple storefront interface. Visitors can explore the homepage, browse product categories, open product details, view merchandise and gallery sections, read bakery information and FAQs, use the site map, and submit a star-rated feedback form.

The current implementation is a client-side website. It does not include a server-side order-processing system, payment gateway, customer account system or database-backed feedback service.

## 2. Project Objectives

- Present bakery products in an attractive and organized layout.
- Allow visitors to browse product categories without reloading the page.
- Show product descriptions, prices, images and ingredient information in a modal.
- Provide About Us, Contact Us and FAQ information.
- Offer a site map and a customer feedback interface.
- Support common desktop, tablet and mobile screen sizes.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Website structure and content |
| CSS3 | Custom styling and responsive presentation |
| Bootstrap | Grid, navbar, carousel, modal, accordion and responsive utilities |
| JavaScript | Interactive website behaviour |
| jQuery | Event handling, section transitions and DOM updates |
| JSON | Product catalogue data loaded from data.json |
| Local Storage | Stores the browser's visit counter |
| Git / GitHub | Version control and team collaboration |

## 4. Main Website Features

1. **Single-page navigation:** Navigation links show and hide content sections without a full page reload.
2. **Homepage carousel:** Rotating bakery banner images and promotional text.
3. **Visitor counter:** Counts visits in the current browser using localStorage.
4. **Live ticker:** Displays date, Pakistan time and a location label.
5. **Product catalogue:** Loads product records from data.json.
6. **Category filters:** Filters products by bakery category.
7. **Product detail modal:** Displays the selected product's image, description, price and ingredients.
8. **Merchandise, Gallery and Offers:** Additional storefront sections.
9. **About Us and FAQs:** Bakery description, mission, promise, values and common visitor questions.
10. **Contact and feedback:** Contact details plus a five-star feedback form.
11. **Site Map:** Internal navigation shortcuts to the website sections.

## 5. Website Structure

```text
BakerzBite/
├── index.html       Main website and page sections
├── style.css        Custom website styling
├── app.js           Interactive behaviour and product rendering
├── data.json        Product catalogue data
├── assets/          Local supporting assets and libraries
└── images/          Website image assets
```

## 6. Navigation / User Flow

```mermaid
flowchart TD
    A[Open Bakerz Bite] --> B[Homepage]
    B --> C{Choose a section}
    C --> D[Products]
    C --> E[About Us]
    C --> F[FAQs]
    C --> G[Contact Us]
    C --> H[Gallery / Offers / Merchandise]
    D --> I[Choose category]
    I --> J[View product card]
    J --> K[Open product details]
    K --> L[Read price and ingredients]
    G --> M[Enter feedback]
    M --> N[Select star rating]
    N --> O[Submit feedback]
```

## 7. Product Loading Flow

```mermaid
flowchart TD
    A[Page loads] --> B[JavaScript requests data.json]
    B --> C{Request successful?}
    C -- Yes --> D[Store product records]
    D --> E[Render product cards]
    E --> F[Apply category filter]
    F --> G[Display matching products]
    C -- No --> H[Show loading error message]
```

## 8. How to Run the Website

### Option A — Visual Studio Code Live Server (recommended)

1. Download or clone the repository.
2. Open the project folder in Visual Studio Code.
3. Make sure the files and folders remain in their existing relative locations.
4. Install the **Live Server** extension if it is not already installed.
5. Right-click `index.html` and select **Open with Live Server**.
6. The website opens in the browser. Use the navigation menu to test the sections.

### Option B — Local HTTP server

If Python is installed, open a terminal in the project folder and run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000` in a browser.

Opening `index.html` directly with a `file://` URL may prevent the product JSON request from working correctly. Use a local HTTP server instead.

## 9. Testing Checklist

- [ ] Homepage and carousel display correctly.
- [ ] Navigation opens each section without a full page reload.
- [ ] Product catalogue loads from data.json.
- [ ] Every category filter displays the expected products.
- [ ] Product detail modal opens and shows the selected product information.
- [ ] About Us and FAQ sections display correctly.
- [ ] Contact links open the relevant email or phone application.
- [ ] Feedback form requires a star rating before submission.
- [ ] Site map links open the correct sections.
- [ ] Layout is checked at desktop, tablet and mobile widths.
- [ ] Test in Chrome, Edge and Firefox.

## 10. Known Limitations

- The current project is a front-end demonstration; online checkout and payment processing are not implemented.
- Feedback is displayed in the current page session and is not saved to a backend database.
- The visitor count uses browser localStorage, so it is specific to that browser/device and is not a global analytics count.
- Contact information should be verified by the project team before public use.
- Product images and descriptions should be reviewed against the catalogue before final deployment.

## 11. Banda 4 Contribution

Banda 4 is responsible for preparing and integrating the About Us description, Contact Us information and FAQs, and preparing the project report, README and demonstration guide. The work is kept in a separate branch so existing team contributions on the main branch remain unchanged until reviewed.

## 12. Conclusion

Bakerz Bite brings the team's front-end work together in a responsive bakery storefront. The documentation explains its purpose, technologies, main features, navigation flow, setup instructions and testing steps so that another team member or evaluator can understand and run the project.

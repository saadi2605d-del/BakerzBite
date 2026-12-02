# Bakerz Bite — Full Project Documentation

## 1. Project introduction
Bakerz Bite is a responsive bakery storefront website. It presents bakery products by category and provides interactive navigation, product details, visitor information, date/time information, and customer feedback UI.

## 2. Technologies used
- **HTML5:** website structure and content sections.
- **CSS3:** layout, colours, responsive rules, transitions, and hover effects.
- **JavaScript:** page navigation, product rendering, filtering, modal behavior, visitor counter, ticker, and feedback interactions.
- **JSON:** product catalogue stored in `data.json`.
- **Bootstrap:** responsive grid and UI components such as navigation, carousel, modal, and accordion.

## 3. Main project files
| File / folder | Purpose |
|---|---|
| `index.html` | Main page structure, navigation, content sections, and UI components |
| `style.css` | Theme, layout, responsive design, and visual effects |
| `app.js` | Dynamic functionality and event handling |
| `data.json` | Product records used by the product catalogue |
| `assets/` | Supporting assets |
| `images/` | Website images |

## 4. Product catalogue
The catalogue is loaded from `data.json` using JavaScript. The observed data file contains 300 product records distributed across these categories:

| Category | Products |
|---|---:|
| Cakes | 75 |
| Pastries & Cupcakes | 60 |
| Breads & Buns | 57 |
| Cookies & Biscuits | 40 |
| Donuts | 32 |
| Savory & Snacks | 36 |
| **Total** | **300** |

Each product record includes fields such as ID, name, category, price, description, stock status, rating, and image reference.

### Product rendering and details
1. JavaScript requests `data.json`.
2. Product records are used to build product cards.
3. Category controls filter the displayed products.
4. Selecting a product opens a Bootstrap modal with its details.

**Data note:** The inspected JSON records do not contain a dedicated `ingredients` field. If the modal displays ingredient text, it uses a generic fallback rather than verified ingredients for each individual product. Add accurate per-product ingredient data before presenting it as factual allergen or ingredient information.

## 5. Single-page style navigation
Navigation elements use target attributes to show the corresponding page section without a full browser reload. The script hides the other sections, displays the selected section, applies a transition, and returns the view to the top. On small screens, the mobile navigation is also collapsed after a selection.

## 6. Visitor counter
The visitor counter stores its value in browser `localStorage` under the key `bakerz_visits`. This means it is a browser/device-specific counter, not a shared global count across all website visitors. Clearing browser storage or using another browser/device can change the displayed count.

## 7. Date, time, and location ticker
The ticker updates the date and time using the Asia/Karachi time zone. Its default location label is Karachi, Pakistan. If the visitor grants browser geolocation permission, the current implementation can display rounded latitude/longitude coordinates. It does not convert those coordinates into a readable city name. If permission is denied or unavailable, the Karachi fallback is used.

## 8. Customer feedback
The feedback interface validates that a rating has been selected and adds a review card to the page. The inspected implementation is front-end only; it does not send feedback to a server or database. Entries may disappear after a page refresh.

## 9. Visual design
The website uses a bakery-inspired palette and styling in `style.css`. The stylesheet contains theme rules and responsive styling. When multiple rules target the same element, the browser cascade and selector specificity determine which rule takes effect.

The About Us section should use a baking-related visual, such as a baker preparing dough, artisan bread, pastries, or a bakery workspace.

## 10. Current scope and limitations
- No complete checkout or online payment backend was identified in the inspected front-end.
- Feedback is not persisted to a database.
- Visitor count is local to a browser/device.
- Location display is not reverse-geocoded to a city name.
- Product ingredient details are not individually stored in the observed JSON data.
- Product image selection should be checked against product names to ensure each image accurately represents the product.
- Cross-browser testing should be performed in Chrome, Edge, and Firefox before submission.

## 11. Future improvements
- Add a backend/database for customer feedback and orders.
- Add secure checkout and payment integration if required.
- Store accurate ingredients and allergen information for each product.
- Use reverse geocoding only with an appropriate privacy notice and consent.
- Add automated checks for broken images, missing product data, and responsive layouts.
- Add accessibility checks for keyboard navigation, labels, contrast, and image alt text.

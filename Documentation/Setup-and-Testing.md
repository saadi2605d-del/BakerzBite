# Bakerz Bite — Setup and Testing Guide

## 1. Requirements
- A modern browser such as Chrome, Edge, or Firefox.
- Visual Studio Code (recommended).
- Live Server extension (recommended), or Python 3 for a simple local web server.

## 2. Run with VS Code Live Server
1. Download or clone the Bakerz Bite repository.
2. Open the project folder in Visual Studio Code.
3. Install the Live Server extension if it is not already installed.
4. Right-click `index.html`.
5. Select **Open with Live Server**.
6. The site opens in the browser.

## 3. Run with Python
Open a terminal in the project root and run:

```bash
python -m http.server 8000
```

Then open:

```
http://localhost:8000
```

Use a local HTTP server rather than opening `index.html` directly with a `file://` URL, because JavaScript fetch requests for `data.json` may be blocked by the browser.

## 4. Functional testing checklist
- [ ] Home page loads without console errors.
- [ ] Main navigation changes sections without a full page reload.
- [ ] Mobile navigation opens and closes correctly.
- [ ] Product catalogue loads all expected records.
- [ ] Each category filter displays the correct products.
- [ ] Product cards show the correct name, price, and matching image.
- [ ] Product modal opens and closes correctly.
- [ ] Visitor counter updates and persists in the same browser.
- [ ] Date/time ticker updates once per second.
- [ ] Location fallback works when geolocation is denied.
- [ ] Geolocation behavior works when permission is granted.
- [ ] Feedback form validates the rating selection.
- [ ] Feedback card appears after submission.
- [ ] About Us image is related to baking.
- [ ] FAQ accordion opens and closes.
- [ ] Contact information is correct.
- [ ] Footer links work.

## 5. Responsive testing
Check at least:
- Desktop width
- Tablet width
- Small mobile width

Confirm that navigation, product cards, images, buttons, and footer do not overflow horizontally.

## 6. Browser testing
Run the same checks in:
- Google Chrome
- Microsoft Edge
- Mozilla Firefox

Record actual results and any issues found. Do not mark the checklist complete until the relevant behavior has been tested.

## 7. Before submission
- Confirm contact details and business information.
- Verify product names and product-image matching.
- Replace generic ingredient text with verified product-specific data if ingredients are shown.
- Confirm whether the assignment requires screenshots, a live URL, or a recorded demo.
- Keep a copy of the final project and its documentation.

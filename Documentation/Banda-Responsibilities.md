# Bakerz Bite — Banda 1–4 Responsibilities

This file summarizes the team-role breakdown provided for the project. Match each role to the actual final implementation and your instructor's specification before submission.

## Banda 1 — JavaScript and main functionality
Typical responsibilities described for this role:
- Single-page style navigation: switch between content sections without a full page reload.
- Visitor counter near the website logo.
- Date, time, and location ticker.
- Product detail popup/modal showing product information.
- Product data loading and interactive behavior.

Implementation notes:
- Main interactions are handled in `app.js`.
- Product records are read from `data.json`.
- Visitor count uses browser local storage, so it is not a global analytics counter.
- The ticker uses Karachi as a fallback and browser geolocation for coordinates when permission is granted.
- Product ingredients should be verified; the observed product data does not provide individual ingredient lists.

## Banda 2 — Website styling and visual presentation
Typical responsibilities:
- Improve the overall visual theme without breaking existing functionality.
- Maintain consistent colours, typography, spacing, cards, navigation, footer, and section styling.
- Make the layout usable on mobile, tablet, and desktop.
- Keep the design polished and readable rather than excessive.

Primary file: `style.css`.

## Banda 3 — Product catalogue and product presentation
Typical responsibilities:
- Maintain product categories and catalogue records.
- Ensure product names, descriptions, prices, and images correspond correctly.
- Check category filtering and product detail presentation.
- Avoid mismatched product pictures or labels.

Primary data file: `data.json`, with product rendering in `app.js`.

## Banda 4 — Content and documentation
Typical responsibilities:
- Prepare clear About Us, FAQ, and Contact content.
- Organize project documentation and explain how to run the website.
- Prepare a project report and a demo walkthrough/script where required.
- Ensure contact details and claims are verified before public release.

## Team-wide quality checks
- Preserve each member's work when integrating changes.
- Check all navigation and interactive controls.
- Verify product/image matching.
- Test responsive layouts on multiple screen sizes.
- Test in Chrome, Edge, and Firefox.
- Do not claim a feature has been tested or completed unless it has actually been verified.

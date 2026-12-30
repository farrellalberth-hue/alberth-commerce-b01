# ALBERTH COMMERCE
A design-led fictional independent objects store. Use case: browse, save objects, manage bag, place a simulated order, and operate a local inventory/order studio.
## Run
Serve the directory with a static HTTP server; no dependency install required.
## Architecture
Single HTML/CSS/JavaScript page, browser localStorage for inventory, cart, wishlist and orders. No real payments, PII collection, merchant account, backend authentication or multitenancy. Admin studio is deliberately local, not a production authorization boundary.
## Design research
Apple: product-first hierarchy; Gentle Monster: campaign-led merchandising; Bang & Olufsen: cinematic photography. Original green / cream design and fictional products, not a reproduction of any brand.
## Recruiter case study
Problem: demonstrate a luxury product discovery and operational workflow without reducing the experience to a landing page. Solution: accessible product grid, category/search/sort, persistent shopping and inventory flows, sandbox orders, order status and CSV export. Responsive layouts and reduced-motion support. No real sales claims.

## Live deployment
https://alberth-commerce-b01-farrellalberth-hues-projects.vercel.app

QA: live browser verified search, wishlist, add to bag, sandbox checkout, stock decrement, inventory edit, fulfillment and reload persistence; 390px and 768px no horizontal overflow; no console errors observed. Local automated Chromium unavailable.

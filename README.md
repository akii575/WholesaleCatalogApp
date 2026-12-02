# Dolcevolta · Product Catalog & Order Management

A mobile-first web app built for a confectionery wholesaler. It lets the business browse and manage its product catalog, build orders from a shared cart, and issue Italian transport documents (*DDT*, documento di trasporto) ready to print or save as PDF.

![The app on PC, tablet and phone](docs/screenshots/showcase.png)

> Built by akii575 for a client and published as a portfolio project. **All rights reserved**: see [LICENSE](LICENSE).
> The user interface is in Italian. The screenshots use made-up test data, not real products or customers.

## Features

- **Product catalog**: search with suggestions, category filter, product cards with photos, prices, alternative price, packaging and notes, and a detail view for each product.
- **Catalog management (admin)**
  - Add, edit and delete products.
  - Bulk JSON import that updates existing products without losing their photos.
  - Bulk photo import that matches files to products by product code (`CAR-0007_1.png`, `CAR-0007_2.png`, …).
  - Photos are resized and converted to JPEG in the browser before upload.
- **Cart synced across devices**
  - The cart is saved in Firestore per account, with quantity controls and a VAT-inclusive total.
  - Products without a price are flagged and kept out of the total.
- **Checkout with a full DDT form**
  - Sections for sender, recipient and tax details; delivery address; goods lines; carrier; and logistics (packages, weight, shipping terms).
  - Optional batch, expiry and serial details for each line.
  - On phones, sections collapse and the first section with an invalid field opens automatically.
- **Atomic DDT numbering**: a Firestore transaction assigns a yearly progressive number (`YYYY/00001`), creates the order and empties the cart in a single write. Numbers are never reused.
- **Printable DDT**: an A4 layout modeled on the paper form, printed or saved as PDF from the browser.
- **Orders dashboard (admin)**
  - Live order history with filters.
  - Edit the recipient and items of an order, or cancel it.
  - Cancelled orders stay in the history and cannot be reactivated.
- **Offline-friendly**: Firestore's persistent local cache keeps the catalog readable on a weak connection.

## Security model

- Login is by email and password only; public sign-up is disabled.
- **Firestore security rules** (about 260 lines) enforce the roles.
  - Only admins listed in the `admins` collection can edit the catalog, use carts or manage orders.
  - Carts are isolated per user.
  - The DDT counter can only be incremented by one.
  - Server timestamps are checked against `request.time`.
- Clients can never edit the `admins` collection, so a logged-in user cannot promote themselves to admin.

## Screenshots

| | Phone | Tablet | PC |
| --- | --- | --- | --- |
| Catalog | <img src="docs/screenshots/phone-catalog.png" width="160"> | <img src="docs/screenshots/tablet-catalog.png" width="260"> | <img src="docs/screenshots/pc-catalog.png" width="300"> |
| Product detail | <img src="docs/screenshots/phone-product.png" width="160"> | <img src="docs/screenshots/tablet-product.png" width="260"> | <img src="docs/screenshots/pc-product.png" width="300"> |
| Cart | <img src="docs/screenshots/phone-cart.png" width="160"> | <img src="docs/screenshots/tablet-cart.png" width="260"> | <img src="docs/screenshots/pc-cart.png" width="300"> |
| Orders | <img src="docs/screenshots/phone-orders.png" width="160"> | <img src="docs/screenshots/tablet-orders.png" width="260"> | <img src="docs/screenshots/pc-orders.png" width="300"> |

## Tech stack

- **Frontend**: plain HTML, CSS and JavaScript (ES modules), with no framework and no build step.
- **Backend as a service**: Firebase Authentication and Cloud Firestore, with transactions, batched writes, real-time listeners and an offline cache.
- **Images**: Cloudinary, using an unsigned upload preset restricted to JPEG files under 2 MB.
- **Hosting**: any static host (Vercel, Netlify).

## Project layout

```
index.html        page structure: login, catalog, cart, checkout/DDT, orders dashboard
app.js            application logic (~3,000 lines)
style.css         mobile-first styles
firestore.rules   security rules
storage.rules     legacy Firebase Storage rules (photos now live on Cloudinary)
docs/screenshots  images used in this README
```

## Running it

1. Create a Firebase project. Enable **Email/Password** sign-in and create a **Firestore** database.
2. Replace the `firebaseConfig` block and the Cloudinary settings at the top of `app.js` with your own values. Firebase web config keys are not secrets; access is protected by the security rules.
3. Publish `firestore.rules` from the Firebase console.
4. Create an admin user.
   1. Create the user in Authentication.
   2. Add a document `admins/<UID>` with the field `abilitato: true`, using the Firebase console.
5. Serve the folder with any static server (for example VS Code Live Server), or deploy it to a static host. Add the host's domain under **Authentication → Authorized domains**.

The generated DDT is an operational document. It is not a certified accounting system.

---

© 2026 akii575 · All rights reserved. The "Dolcevolta" name belongs to its owner.

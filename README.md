# PluggedIn E-Store

PluggedIn is a responsive electronics e-commerce application focused on a clean shopping experience across phones, tablets, and desktop browsers.

**Live demonstration:** [plugged-in-5ce7c.web.app](https://plugged-in-5ce7c.web.app)

> This is the public portfolio repository. The production source code and credentials are intentionally kept private. Technical details are shared here for employment evaluation without granting permission to copy or reuse the implementation.

## Project highlights

- Mobile-first electronics storefront and product-detail experience
- Search, category, price, stock, and sorting controls
- Guest and authenticated shopping carts
- Email/password and Google authentication
- Secure server-side checkout with atomic stock updates
- Customer order history and administrator order management
- Customer-to-admin live support chat
- Light and dark themes
- SEO-friendly product and category pages with a generated sitemap
- Free first-party store assistant grounded in website and catalog content
- Administrator controls for the assistant popup and website knowledge crawler

## Store assistant

The store assistant is limited to PluggedIn-related questions. It can:

- explain what the store sells;
- answer from published product descriptions, prices, and stock;
- compare products and make budget-based recommendations;
- use the current product page as conversation context;
- explain ordering, delivery, warranty, payment, and account workflows;
- refuse unrelated general-knowledge questions;
- avoid inventing specifications that are not in the catalog.

Administrators can configure the assistant and rebuild its knowledge from the website's own sitemap, public pages, and live product catalog. Page content is not sent to an external chatbot service.

## Technology

- Semantic HTML5 and responsive CSS
- Browser-native JavaScript modules
- Firebase Authentication
- Cloud Firestore
- Cloud Functions for Firebase
- Firebase Hosting and Local Emulator Suite
- Node.js automated tests and build scripts

## Security and reliability

Checkout does not trust prices, totals, stock, roles, or account status submitted by the browser. A callable backend function validates the user and cart, reads authoritative products, calculates totals, updates stock atomically, and creates the order.

Firestore authorization rules apply least-privilege access to products, profiles, carts, orders, support chats, and assistant data. Local development uses Firebase emulators to avoid modifying production customer data.

Quality checks cover:

- cart normalization and quantity validation;
- phone-number validation;
- sale-price selection;
- assistant topic restrictions;
- product and comparison answers;
- product-page conversation context;
- missing-specification safety;
- assistant installation across public storefront pages;
- desktop and phone responsive behavior.

## Architecture

See [ARCHITECTURE.md](ARCHITECTURE.md) for a high-level description of the application boundaries and security model.

## Source availability

The full source repository is private to reduce unauthorized copying. It can be reviewed privately during a genuine interview process when appropriate. This public repository contains project documentation only and does not include credentials, customer information, backend exports, or reusable implementation source.

## License

Copyright (c) 2026 Antoun Charbel. All rights reserved.

This portfolio material may be viewed for employment evaluation. Copying, redistribution, modification, publication, or commercial reuse is not permitted. See [LICENSE](LICENSE).

# PluggedIn Architecture Overview

This document describes the system at a portfolio level without publishing the production implementation.

## Application boundaries

```text
Customer browser
  |-- Responsive storefront and product pages
  |-- Cart and account interface
  |-- Website-scoped store assistant
  |
  +--> Firebase Authentication
  +--> Cloud Firestore (authorized reads and user-owned data)
  +--> Callable checkout function
            |
            +--> Validates user, cart, quantities, and phone number
            +--> Reads authoritative product price and stock
            +--> Performs an atomic stock-and-order transaction

Administrator browser
  |-- Product, user, cart, order, and message management
  |-- Assistant appearance settings
  +-- Same-origin sitemap and catalog crawler
            |
            +--> Publishes sanitized assistant knowledge to Firestore
```

## Frontend

The frontend uses browser-native JavaScript modules rather than a large client framework. Shared concerns such as Firebase initialization, cart state, authentication status, theme state, notifications, responsive navigation, and account checks are kept in focused modules.

Product and category pages are generated from catalog data to provide stable URLs and searchable metadata while the live storefront can continue reading current product information from Firestore.

## Checkout trust model

The browser is treated as untrusted. It may request an order, but it cannot decide the authoritative price, total, stock level, role, or order status.

The trusted checkout function:

1. requires an authenticated and active customer;
2. validates product identifiers and quantities;
3. reads current products from Firestore;
4. selects valid sale prices on the server;
5. checks all requested stock;
6. updates stock and creates the order atomically;
7. applies duplicate-order protection.

Direct browser-side order creation is denied by Firestore Rules.

## Store assistant

The first-party assistant is deterministic and grounded in store data. It is not allowed to answer arbitrary general-knowledge questions. This design avoids per-message model costs and reduces hallucinated product claims.

An authenticated administrator can trigger a same-origin crawl from the admin dashboard. The crawler reads only public storefront pages, the sitemap, and the product catalog. Private admin, authentication, and live-chat pages are excluded. Published assistant settings and knowledge are publicly readable, while writes remain administrator-only.

## Data protection

- Customer profiles, carts, orders, and messages are not included in this repository.
- Environment files, generated Firebase configuration, service accounts, credentials, and database exports are excluded.
- Development on localhost connects to Firebase emulators.
- The public portfolio repository contains documentation only.

## Responsive design

The storefront and assistant were reviewed at desktop and phone breakpoints. Mobile interactions use touch-sized controls, constrained overlays, safe-area spacing, readable contrast, and layouts that avoid horizontal overflow.

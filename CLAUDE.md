# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

WITHAHN is a single-file travel product catalog and booking management app for Phu Quoc (Vietnam) tours. The entire application lives in `index.html` — there is no build system, no package manager, and no separate source files.

## Development

No build or install steps required. Open `index.html` directly in a browser, or serve it with any static file server:

```bash
python3 -m http.server 8000
# or
npx serve .
```

There are no tests, no linter configuration, and no CI pipeline.

## Architecture

The app is a **single-file vanilla JS SPA** with three CDN dependencies loaded at runtime:
- **TailwindCSS** — utility-class styling
- **Lucide** — icon library (initialized via `lucide.createIcons()` after every render)
- **Firebase SDK v11** (ES modules) — Firestore database + Anonymous Auth

### State & Rendering

All application state lives in a single mutable `state` object (defined around line 102). UI is re-rendered by calling `render()`, which overwrites `document.getElementById('app').innerHTML` with an HTML string built via template literals. There is no virtual DOM or diffing.

`setState(callback)` is the standard mutation pattern — it calls the callback with `state`, then calls `render()`.

All event handlers in the HTML must be globally accessible. They are exposed via `window.actions` (defined around line 254), which is the only global export.

### Routing

Hash-based routing using the browser History API:
- `#product=<firestoreDocId>` — product detail view
- `#new` — new product form (admin only)
- No hash — product list view

The `popstate` listener (line 154) handles back/forward navigation.

### Firebase / Backend

- **Project**: `withan-1120`
- **Auth**: Anonymous sign-in via `signInAnonymously`. The app is read-only for unauthenticated states; admin writes require the password gate.
- **Firestore collection**: `travel_products`
- **Real-time sync**: `onSnapshot` subscribes to the full collection on auth. Products are sorted client-side by `priority` (desc), then `createdAt` (desc).

Admin mode is a client-side password gate (base64-checked in `checkPassword()`). It does not use Firebase Auth roles — Firestore security rules must be configured in the Firebase Console separately to restrict writes.

### Product Data Schema

Each Firestore document in `travel_products` has this shape:

```js
{
  productName: string,
  category: string,          // displayed as a filter chip
  priority: number,          // higher = shown first in list
  heroImage: string,         // image URL
  operatingHours: string,
  description: string,       // supports \n for line breaks
  pricingOptions: [
    { id, name, price, unit, desc }
  ],
  policies: {
    cancellation: string,    // shown in "기타사항" tab
    refundInfo: string,
    usageMethod: string,
  },
  faq: [{ q, a }],
  details: { notes: string[] },
  createdAt: Timestamp,      // set via serverTimestamp()
  updatedAt: Timestamp,
}
```

### Views

The `render()` function has three branches based on `state`:

1. **List view** (`!state.selectedProductId`) — product grid with search bar, category chips, and sort toggle. Admin controls (add/delete buttons) appear when `state.isAdmin` is true.
2. **Detail view** (`state.selectedProductId && !state.isAdmin`) — hero image, pricing table, and tabbed content (info / policy / FAQ).
3. **Edit view** (`state.selectedProductId && state.isAdmin`) — form for editing all product fields, saves to Firestore via `actions.saveProduct()`.

### Key Utilities

- `getMinPrice(product)` — returns the lowest non-zero price from `pricingOptions`, used for the "최저가" display and price-ascending sort.
- `formatCurrency(amount)` — formats numbers as Korean Won with `Intl.NumberFormat('ko-KR')`.
- `showToast(message, type)` — renders a temporary notification overlay; auto-dismisses after 4 seconds.

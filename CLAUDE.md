# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev       # Start dev server (Vite, port $PORT or 5173, --strictPort)
npm run build     # Production build to dist/
npm run lint      # ESLint
npm run preview   # Preview production build
```

No test suite is configured. There are no unit or integration tests.

`npm run dev` does **not** serve the `api/` serverless functions, so the Shopify catalog (`/api/catalog-products`) fails under plain Vite. Use `vercel dev` (it injects `PORT`, which the `dev` script respects) when you need the catalog locally.

### Firebase Functions (in `functions/`)
```bash
cd functions && npm install
firebase deploy --only functions   # Deploy Cloud Functions
```

## Architecture Overview

This is a **React + Vite SPA** for CPQ (Configure, Price, Quote) — a quoting tool for sales teams (Jugando y Educando). App data lives in Firebase (Firestore + Auth + Storage); the Shopify product catalog is read from a Supabase replica through a Vercel API route (see *Product Catalog* below). There is no React Router; navigation is handled by a `route` state variable in [App.jsx](src/App.jsx) that switches between page components.

### Data Layer: Firestore Schema

All user data is namespaced under `usuarios/{userId}/`:

| Subcollection | Purpose |
|---|---|
| `cotizaciones/` | Quotes (each line stores a product snapshot — see below) |
| `productos/` | **Manual** products only (Shopify products live in Supabase) |
| `categorias/`, `atributos/` | Manual-catalog categories and attributes |
| `clientes/` | Clients |
| `condicionesPago/` | Payment conditions |
| `impuestos/` | Tax definitions |
| `settings/company` | Company branding/settings |
| `settings/features` | Feature toggles (e.g. show "Send by Email" button) |
| `configuracion/global` | Global config, including the active PDF style |
| `contadores/cotizacion_{tienda}` | Atomic per-store counter for quote numbering |

Quote numbers are generated atomically per store (`tienda`: `Barranquilla` or `Medellin`) via a Firestore transaction in [quoteNumbering.js](src/utils/quoteNumbering.js) — format `COT-BQ-XXXX` / `COT-MED-XXXX`. The number is only assigned once a store is selected in the quote form. `getNextQuoteNumber` in [firestoreUtils.js](src/utils/firestoreUtils.js) (`COT-XXXX`) is legacy and unused.

### Product Catalog (Shopify via Supabase + manual Firebase)

Read [docs/cpq-supabase-catalog-plan.md](docs/cpq-supabase-catalog-plan.md) before changing catalog, quote form, PDF, email, or catalog endpoints. Key rules:

- **Shopify is the single source of truth.** Supabase (`catalog_products` + `product_images`, owned by the OMS project) is a read-only replica synced by n8n. CPQ must never write to Supabase or Shopify.
- [api/catalog-products.js](api/catalog-products.js) is a GET-only Vercel function: verifies the Firebase ID token, queries Supabase with the server-only `SUPABASE_SERVICE_ROLE_KEY`, always filters `deleted_at IS NULL`, paginates and searches title/sku/vendor. Never expose Supabase keys with a `VITE_` prefix.
- [src/lib/catalogApi.js](src/lib/catalogApi.js) is the client: fetches the catalog and converts products into quote lines (`createQuoteLineFromCatalogProduct` / `createQuoteLineFromManualProduct`).
- Each quote line stores `source` (`shopify` | `manual`), `catalogProductId` / `manualProductId`, and a snapshot (sku, name, price, tax, image, `productSnapshotAt`). Saved quotes/PDFs/emails must only read these line fields, never the live catalog.
- Pricing: Shopify prices include 19% IVA. CPQ quotes at the **regular** price (`compareAtPrice` when it is greater than `price`) and stores `price` **before tax** on the line.
- The Catálogo page has two tabs: "Shopify sincronizado" ([SupabaseCatalogBrowser.jsx](src/componentes/catalogo/SupabaseCatalogBrowser.jsx), read-only) and "Productos manuales" (Firestore CRUD). The quote form search combines both sources.

### Authentication

Firebase Auth is initialized in two places: [App.jsx](src/App.jsx) and [AuthContext.jsx](src/context/AuthContext.jsx). The `useAuth()` hook (from [context/useAuth.js](src/context/useAuth.js)) is the standard way to access the current user throughout the app. All page-level components receive `db` (Firestore instance) and `navigate` as props.

### Module Structure

```
src/
  componentes/
    catalogo/     — Shopify catalog browser (read-only) + manual product CRUD
    clientes/     — Client management
    cotizador/    — Quote builder, PDF generation, email sending
    configuracion/ — Settings: conditions, taxes, PDF styles, company info
    dashboard/    — Stats, funnel chart, AI insights panel
    login/        — Firebase Auth login screen
    comunes/      — Shared UI primitives (AlertDialog, Notification, etc.)
  ui/             — shadcn/ui components + custom layout (AppSidebar, DataTable)
  context/        — AuthContext + useAuth hook
  lib/            — catalogApi (Supabase catalog client), utils (cn helper)
  utils/          — firestoreUtils, quoteStates, quoteNumbering, dashboardUtils
  hooks/          — use-mobile, useSelection, useSendQuoteEmail
```

### PDF Generation

Quotes are rendered to PDF using `@react-pdf/renderer`. There are four PDF style templates in [src/componentes/configuracion/estilos/pdf/](src/componentes/configuracion/estilos/pdf/): Bubble, Light, Striped, Wave. The active template is stored in `configuracion/global` (Settings → Estilos de Cotización). PDF generation happens in the browser; the PDF blob is passed as base64 to the Cloud Function for email attachment.

### Cloud Functions (`functions/index.js`)

- **`sendQuoteEmail`** (callable): Generates and sends quote emails via Resend. Requires `RESEND_API_KEY`, `FROM_EMAIL`, `FROM_NAME` configured as Firebase Function params. On success, updates the quote's `estado` to `"Enviada"` in Firestore.
- **`getCompanyLogo`** (HTTP): Fetches company logo from Firebase Storage and returns it as base64 to avoid CORS issues in PDF rendering.

### Quote States

Defined in [src/utils/quoteStates.js](src/utils/quoteStates.js): `Borrador` → `Enviada` → `Ganada` / `Perdida`. State transitions are validated; quotes can be reopened from Won/Lost back to Sent.

### Aliases

`@/` maps to `src/` (configured in [vite.config.js](vite.config.js)).

### Environment Variables

Copy `.env.example` to `.env.local` and fill in Firebase config values (`VITE_FIREBASE_*`). All frontend env vars must be prefixed with `VITE_`. Server-only vars for the `api/` functions (set in Vercel, never `VITE_`-prefixed): `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL`, `FIREBASE_PRIVATE_KEY` (Firebase Admin, to verify ID tokens), `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `OPENAI_API_KEY`, `BRAINTRUST_API_KEY`. Cloud Functions params go in `functions/.env`.

### Deployment

The frontend deploys to **Vercel** (see [vercel.json](vercel.json) and `.vercel/`). Firebase is used for Firestore, Auth, Storage, and Cloud Functions. The `api/` directory contains Vercel serverless functions:
- [generate-insights.js](api/generate-insights.js): dashboard AI insights (OpenAI `gpt-4o-mini`, traced with Braintrust). `versiones-generate-insights/` and `*.backup` are old variants, not deployed logic.
- [catalog-products.js](api/catalog-products.js): read-only Shopify catalog (see above).

### Maintenance Scripts (`scripts/`)

One-off Node scripts run with `node --env-file=.env.local scripts/<name>.mjs`. Destructive ones (`reconcile-manual-products.mjs --delete`, `delete-all-manual-products.mjs`, `enrich-historical-quote-images.mjs`) require an explicit `--confirm <TOKEN>` and support `--dry-run`; reports go to `catalog-cleanup-reports/`. Never run them without the user's explicit request.

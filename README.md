# Shohozkenabd: e-commerce platform (case study)

**Live:** https://shohozkenabd.com · **Role:** sole developer (pro bono, for a small retailer in Dhaka) · **Built:** Sep – Dec 2026, live since 4 Dec 2026

The source code is private because it belongs to the client. This repository explains what was built and how. A code walkthrough is available on request.

## What it is
A storefront and admin back-office for a Bangladeshi retailer, with guest checkout and Cash on Delivery.

- **Storefront:** categories, search, product variants with their own prices, image galleries, a server-side cart, COD checkout with Inside/Outside Dhaka delivery, and confirmation emails.
- **Admin:** products and stock with a movement history; the order lifecycle (confirm → ship → delivery outcome → courier payment); returns, refunds, replacements, scheduled delivery charges, reports and CSV export.

## Stack
Next.js 16 (App Router) · React 19 · TypeScript · PostgreSQL 17 · Prisma · Zod · Supabase Storage · Resend · Sentry · Vitest · React Testing Library · Playwright · GitHub Actions · Vercel

## Architecture
A modular monolith: one Next.js app with domain modules for catalog, cart, checkout, orders, inventory, shipping, payments, notifications and reports, plus 38 Prisma models and 21 migrations. Business rules live in the service layer, not in React components.

## Key decisions (from 40+ ADRs)
1. **The server is the only source of truth for money and stock.** The cart is a random token in an httpOnly cookie, and only its hash is stored. At checkout the server recalculates prices and takes stock in one transaction. Orders keep snapshots of what was bought, so later catalogue edits never change them.
2. **Courier COD in two steps.** Delivery outcome first, courier payment later, because couriers pay out days afterwards, in batches, minus their fee. A discrepancy is raised only when the customer paid a different amount.
3. **Rate limiting with no paid service.** A sliding window in PostgreSQL with per-key advisory locks. It stores hashed IP addresses only, and if it breaks it lets requests through rather than blocking shoppers.
4. **A rehearsed launch-day reset.** One SQL transaction with an explicit table list and opening stock loaded from a physical count. It was rehearsed on a copy of production, dry-run, and run after an encrypted backup. It refuses a second run.

## Quality
- 229 Vitest test files: unit, component, and integration against a real PostgreSQL.
- 42 Playwright specs against a production build with a throwaway database. They found 2 bugs before launch.
- CI on every pull request: lint, type-check, migrations, tests, build, end-to-end. 102 PRs merged.
- Lighthouse mobile: Performance 86, Accessibility 100, Best Practices 100, SEO 100. 48 pages indexed by Google.

## How it was built
I designed the system: requirements with the business owner, the data model, the architecture and the ADRs. An AI coding agent (Claude Code) implemented the features one at a time. I reviewed every change and schema against the business requirements before it merged through a pull request with CI.

**Contact:** kanon754@gmail.com · [Portfolio](https://aminur-rahman.vercel.app) · [LinkedIn](https://linkedin.com/in/aminur-rahman-kanon)

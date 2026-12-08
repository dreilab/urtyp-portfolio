# Urtyp V1 — Full-Stack Ecommerce Case Study

A production-oriented ecommerce platform built and maintained as a full-stack TypeScript application. This public repository presents sanitized architecture, commerce, CMS and quality evidence without exposing source code, credentials or customer data.

## Role and responsibility

**Full-stack developer** — frontend, CMS, integration and operational reliability.

The work covered the complete product lifecycle:

- Designed and maintained the localized SSR storefront.
- Built server-side commerce flows and protected the Stripe/Printful webhook boundary.
- Modelled and operated CMS content for products, pages, accounts, newsletters and orders.
- Improved SEO, internationalization, accessibility and production diagnostics.
- Added quality gates, browser checks and incident evidence around critical flows.

> This case study describes the final V1 system. The production source repositories are private; this portfolio includes reproducible public diagrams, specifications and sanitized screenshots.

## Technology

| Layer | Technology |
|---|---|
| Frontend | React 19, React Router 8.5, TypeScript, Tailwind CSS 4, Zod |
| CMS | Strapi 5.60, PostgreSQL |
| Payments | Stripe Checkout and webhooks |
| Fulfillment | Printful API and webhooks |
| Security | reCAPTCHA, HTTP security headers, CSRF protection, server-side sessions |
| Infrastructure | Render, Cloudflare CDN/WAF/cache |
| Quality | Vitest, Playwright, ESLint, TypeScript, production builds |
| Localization | English, Spanish, German and French |

## What I built

- **Localized ecommerce storefront** — SSR pages, CMS-driven layouts, local product discovery, carts, checkout and account areas.
- **Webhook reliability** — idempotent provider event handling, explicit order state transitions and duplicate-event protection.
- **Stripe checkout** — server-side session creation, validation, redirect safety and order/payment reconciliation.
- **Printful fulfillment** — product synchronization, shipping estimation and fulfillment status handling.
- **CMS operations** — structured content models, admin workflows, newsletters and commerce monitoring.
- **Production hardening** — SEO metadata, security headers, CSRF coverage, recovery scripts and health diagnostics.

## Verified delivery evidence

These are repository-level checks recorded during V1 validation:

- Frontend: 47 Vitest files / 280 tests passed.
- CMS: 49 Vitest files / 353 tests passed.
- Frontend typecheck, lint and production build passed.
- CMS build passed and CI workflows passed on the protected branches.
- Localized storefront and critical commerce routes received Playwright smoke coverage.
- Public artifacts were reviewed for secrets, customer PII and private infrastructure details.

Use the interactive artifacts below rather than treating commit counts or test totals as a substitute for production evidence.

## Production Lighthouse check

A desktop Lighthouse audit run against `https://urtyp.shop/en/home` on 2026-12-08 returned:

| Category | Score |
|---|---:|
| Performance | 74 |
| Accessibility | 90 |
| Best Practices | 81 |
| SEO | 92 |

Key lab metrics:

| Metric | Result |
|---|---:|
| First Contentful Paint | 2.0 s |
| Largest Contentful Paint | 2.7 s |
| Speed Index | 2.0 s |
| Total Blocking Time | 40 ms |
| Cumulative Layout Shift | 0 |
| Time to Interactive | 2.7 s |

- [Lighthouse HTML report](case-studies/urtyp-v1/performance/lighthouse-desktop-2026-12-08.html)
- [Lighthouse JSON data](case-studies/urtyp-v1/performance/lighthouse-desktop-2026-12-08.json)

Method: Lighthouse 13.0.1, desktop preset, Chrome headless. This is a point-in-time lab measurement, not a replacement for field Core Web Vitals or mobile measurements. It should be repeated over time and across localized routes for trend analysis.

## Public case studies

### 1. Runtime architecture

A source-backed architecture map of the browser, React Router SSR frontend, Strapi CMS, PostgreSQL and external providers.

![Urtyp V1 storefront](case-studies/urtyp-v1/architecture/urtyp-v1-widget-check.png)

- [Interactive architecture](case-studies/urtyp-v1/architecture/index.html)
- [Architecture source](case-studies/urtyp-v1/architecture/architecture.json)
- [Architecture preview](case-studies/urtyp-v1/architecture/preview.png)
- [Storefront home](case-studies/urtyp-v1/architecture/urtyp-v1-home.png)
- [Storefront shop](case-studies/urtyp-v1/architecture/urtyp-v1-shop.png)
- [Widget validation screenshot](case-studies/urtyp-v1/architecture/urtyp-v1-widget-check.png)

### 2. Checkout hardening

A specification of server-side validation, origin-derived redirects, reCAPTCHA, Stripe idempotency and duplicate Printful-event protection.

- [Checkout hardening specification](case-studies/urtyp-v1/checkout/spec.md)

### 3. Checkout flow

An interactive sequence of the real V1 checkout across the browser, React Router proxy, CMS, reCAPTCHA, Stripe, webhook and Printful.

- [Interactive checkout flow](case-studies/urtyp-v1/checkout/index.html)
- [Checkout sequence source](case-studies/urtyp-v1/sources/urtyp-v1-checkout.sequence.json)
- [Checkout preview](case-studies/urtyp-v1/checkout/preview.png)

### 4. Order lifecycle

An interactive lifecycle covering pending, paid, shipped, delivered, canceled, failed, expired and refunded states.

- [Interactive order lifecycle](case-studies/urtyp-v1/lifecycle/index.html)
- [Lifecycle source](case-studies/urtyp-v1/sources/urtyp-v1-lifecycle.lifecycle.json)
- [Lifecycle preview](case-studies/urtyp-v1/lifecycle/preview.png)

### 5. CMS data model

An interactive entity relationship diagram for commerce, identity and fulfillment records.

- [Interactive CMS model](case-studies/urtyp-v1/cms-model/index.html)
- [CMS model source](case-studies/urtyp-v1/sources/urtyp-v1-cms.erd.json)
- [CMS model preview](case-studies/urtyp-v1/cms-model/preview.png)
- [CMS baseline specification](case-studies/urtyp-v1/cms-model/spec.md)

## Engineering practices

- Server-side data loading and mutation boundaries.
- Explicit Zod and Conform validation for forms and server inputs.
- Strapi Document Service API for CMS access.
- Idempotent provider webhooks and recoverable order states.
- Safe success/cancel redirect handling derived from the request origin.
- Accessible React components and Tailwind 4 responsive styling.
- Vitest and Playwright coverage for critical application behavior.
- SEO, hreflang, localization and structured metadata.
- Sanitized runtime and incident evidence for operational decisions.

## CV summary

> Built and maintained a production ecommerce platform using React 19, React Router 8 SSR, Strapi 5 and PostgreSQL. Implemented Stripe checkout and Printful fulfillment, protected webhook-driven order transitions, delivered localized EN/ES/DE/FR storefront flows, and added Vitest, Playwright, CI and production hardening.

## Privacy and source access

This repository contains sanitized public artifacts only:

- No `.env` files or credentials.
- No customer PII or private database values.
- No private infrastructure addresses or secret configuration.
- Production source repositories remain private to protect operational and customer data.

The public artifacts intentionally omit internal deployment details that are not needed to evaluate the architecture or engineering decisions.

## Regeneration

The diagrams and previews were generated with Archify and validated with schema checks, strict delivery checks and browser checks. Source JSON remains reproducible and all HTML diagrams can be opened without a server.

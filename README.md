# Urtyp V1 — Case Study Portfolio

This repository presents the public technical case study of **Urtyp V1**, a production ecommerce platform.

## Project overview

Urtyp V1 combines:

- React Router 8.5 SSR frontend
- Strapi 5.60 CMS
- PostgreSQL
- Stripe checkout and webhooks
- Printful fulfillment webhooks
- reCAPTCHA
- Cloudflare CDN, WAF and caching
- Render deployment
- localized storefront for EN/ES/DE/FR
- admin, account, invoice, newsletter and operations features

## Portfolio highlights

- **Production-shaped architecture:** SSR storefront, Strapi CMS, PostgreSQL and external payment/fulfillment integrations.
- **Commerce reliability:** server-side checkout, reCAPTCHA, Stripe webhooks and idempotent fulfillment event handling.
- **Operational depth:** order lifecycle, webhook evidence, newsletter workflows and database safety rules.
- **Delivery quality:** localized UI, Vitest/Playwright coverage, CI and sanitized public documentation.

## Public case studies

### 1. Runtime architecture

A source-backed architecture map of the frontend, CMS, database, Stripe, Printful and edge layer.

![Urtyp V1 storefront](case-studies/urtyp-v1/architecture/urtyp-v1-widget-check.png)



- [Interactive HTML](case-studies/urtyp-v1/architecture/index.html)
- [Source JSON](case-studies/urtyp-v1/architecture/architecture.json)
- [Architecture preview](case-studies/urtyp-v1/architecture/preview.png)
- [Storefront home screenshot](case-studies/urtyp-v1/architecture/urtyp-v1-home.png)
- [Storefront shop screenshot](case-studies/urtyp-v1/architecture/urtyp-v1-shop.png)
- [Widget check screenshot](case-studies/urtyp-v1/architecture/urtyp-v1-widget-check.png)

### 2. Checkout hardening

A specification of checkout validation, origin-derived redirects, reCAPTCHA, Stripe idempotency and Printful duplicate-event protection.

- [Specification](case-studies/urtyp-v1/checkout/spec.md)

### 3. Checkout flow

An interactive sequence of the real V1 checkout: browser, React Router proxy, CMS, reCAPTCHA, Stripe, webhook and Printful.

- [Interactive HTML](case-studies/urtyp-v1/checkout/index.html)
- [Source JSON](case-studies/urtyp-v1/sources/urtyp-v1-checkout.sequence.json)
- [Flow preview](case-studies/urtyp-v1/checkout/preview.png)

### 4. Order lifecycle

An interactive lifecycle of the V1 order states: pending, paid, shipped, delivered, canceled, failed, expired and refunded.

- [Interactive HTML](case-studies/urtyp-v1/lifecycle/index.html)
- [Source JSON](case-studies/urtyp-v1/sources/urtyp-v1-lifecycle.lifecycle.json)
- [Lifecycle preview](case-studies/urtyp-v1/lifecycle/preview.png)

### 5. CMS data model

An interactive ERD of the CMS entities relevant to commerce, identity and fulfillment.

- [Interactive HTML](case-studies/urtyp-v1/cms-model/index.html)
- [Source JSON](case-studies/urtyp-v1/sources/urtyp-v1-cms.erd.json)
- [CMS model preview](case-studies/urtyp-v1/cms-model/preview.png)

### 6. CMS baseline

A specification of the stable CMS boundaries, Strapi document access, webhook idempotency and database safety rules.

- [Specification](case-studies/urtyp-v1/cms-model/spec.md)

## Engineering qualities

- Server-side data loading
- Explicit Zod validation
- Idempotent provider webhooks
- Safe success/cancel redirect URLs
- Accessible React/TypeScript UI
- Tailwind 4 production styling
- Playwright browser tests
- Vitest unit/integration tests
- SEO, localization and structured metadata
- Runtime observability and incident evidence

## Privacy

This portfolio contains sanitized public artifacts only:

- no `.env` files
- no credentials or tokens
- no customer PII
- no private database values
- no private infrastructure addresses

## Source repositories

- Frontend: private V1 React Router application
- CMS: private V1 Strapi application
- Operations: private knowledge base and monitoring tooling

Names and internal deployment details are intentionally omitted where they are not needed for the case study.

## Regeneration

The diagrams were generated with Archify and validated with:

- schema validation
- strict delivery checks
- browser checks

The source JSON remains reproducible and the HTML can be opened without a server.

# cms-baseline Specification

## Purpose

Defines the stable baseline of Urtyp V1 CMS: Strapi v5 boundaries, order/payment data, webhook idempotency, runtime DDL limits and database operation safety.

## Requirements

### Requirement: Strapi v5 document boundaries
The CMS SHALL expose content and mutations through Strapi v5 APIs and document services.

#### Scenario: CMS data is queried
- **WHEN** a frontend or admin action reads CMS data
- **THEN** it SHALL use the supported Strapi v5 API/Document Service boundary

### Requirement: Stripe webhook idempotency
The CMS SHALL prevent duplicate orders when a Stripe webhook or checkout create call repeats.

#### Scenario: Duplicate Stripe payment ID
- **WHEN** the same providerPaymentId is received twice
- **THEN** the CMS SHALL enforce provider_payment_id uniqueness

### Requirement: Printful webhook idempotency
The CMS SHALL ignore duplicate Printful events.

#### Scenario: Same Printful event ID
- **WHEN** provider printful and event_id match an existing lock
- **THEN** the webhook SHALL return received=true with duplicate=true

### Requirement: Runtime DDL is bounded
The CMS SHALL not introduce new runtime DDL for the application schema.

#### Scenario: Ops bootstrap runs
- **WHEN** existing bootstrap code encounters missing tables or indexes
- **THEN** existing behavior SHALL be recorded explicitly
- **AND** new changes SHALL use migrations instead of runtime DDL

### Requirement: Production data safety
The CMS SHALL require explicit scripts and confirmation for DB pull/backup operations.

#### Scenario: Database sync command
- **WHEN** a database pull or backup command runs
- **THEN** it SHALL use the existing safety scripts and environment checks

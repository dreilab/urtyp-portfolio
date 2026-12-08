# Checkout Hardening

## ADDED Requirements

### Requirement: Checkout request validation
The checkout proxy SHALL validate every cart, address, currency and shipping field before forwarding it to Strapi.

#### Scenario: Invalid payload
- **WHEN** a payload fails Zod validation
- **THEN** the proxy SHALL return HTTP 400
- **AND** it SHALL not create a Stripe session

### Requirement: Human verification
The checkout proxy SHALL verify reCAPTCHA before Stripe session creation.

#### Scenario: Failed reCAPTCHA
- **WHEN** reCAPTCHA verification fails
- **THEN** Stripe SHALL not receive a session creation request

### Requirement: Return URL safety
The checkout success and cancel URLs SHALL be derived from the server origin.

#### Scenario: User supplies an origin
- **WHEN** a checkout request contains a return URL parameter
- **THEN** the server SHALL ignore it
- **AND** SHALL derive URLs from the verified server origin

### Requirement: Stripe idempotency
The CMS SHALL prevent duplicate orders when Stripe webhooks or checkout creation repeat.

#### Scenario: Same providerPaymentId
- **WHEN** the same providerPaymentId is processed twice
- **THEN** the CMS SHALL create only one order

### Requirement: Printful webhook idempotency
The CMS SHALL ignore duplicate Printful webhook events.

#### Scenario: Same provider and event ID
- **WHEN** a Printful event matches an existing provider/event_id lock
- **THEN** the CMS SHALL return duplicate=true and SHALL avoid duplicate fulfillment side effects

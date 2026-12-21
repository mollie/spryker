# Changelog

---

## [2.0.1] - 2026-12-21

### Fixed
- The unique index on `spy_mollie_express_checkout_payment_refund` had a name longer than the 63-character database identifier limit and has been shortened. The uniqueness on `express_checkout_uuid` stays the same.

### Upgrading from 2.0.0
1. Update the package: `composer update mollie/spryker-payment`.
2. Run `console propel:install`. It generates and applies a migration that drops the old index and creates the renamed one.

---

## [2.0.0] - 2026-12-09

### Added
- Express Checkout: Apple Pay, Google Pay and PayPal buttons on the cart page, with automatic refunds when the order can't be created.
- Apple Pay Direct: Apple Pay inside the Spryker checkout, without a redirect to Mollie.
- Single-click payments: returning customers can pay with their saved cards.
- Payment links: created and managed from the Back Office, with an expiry date, allowed methods and redirect URL.
- Back Office Mollie panel with payment details, the installed package version, and settings for the express methods.
- Payment methods are filtered by currency, billing country and region, and pay later methods are supported.
- Optional idempotency keys on refund requests.
- Order lines are sent for all payment methods.

### Changed
- Upgraded `mollie/mollie-api-php` to `^3.14.0`.

### Fixed
- Payment methods filter on the cart page.
- VAT amount and discount lines in payment requests now add up to the order total.
- Non-Mollie payments are no longer affected by the Mollie checkout post-save plugin.

### Upgrading from 1.x
This release adds database tables, plugins, configuration and frontend components. Follow the [Integration Guide](docs/integration-guide.md) for the details of each step.

1. Update the package: `composer update mollie/spryker-payment`.
2. Add the new configuration keys you need ([Setup & Configuration](docs/integration-guide.md#2-setup--configuration)).
3. Import the new payment methods and update the OMS mapping ([Setting Up Mollie Payment Methods](docs/integration-guide.md#3-setting-up-mollie-payment-methods)).
4. Register the new plugins in your dependency providers ([Dependency Provider Configuration](docs/integration-guide.md#4-dependency-provider-configuration)).
5. Import the new glossary keys ([Glossary Keys and Translations](docs/integration-guide.md#5-glossary-keys-and-translations)).
6. Set up the features you want to use: [Single-Click Payments](docs/integration-guide.md#81-single-click-payments-saved-cards), [Apple Pay Direct](docs/integration-guide.md#92-apple-pay-direct), [Express Checkout](docs/integration-guide.md#10-express-checkout) and [Payment Links](docs/integration-guide.md#11-payment-links).
7. Regenerate and rebuild:

```bash
console transfer:generate
console propel:install
console data:import:payment-method
console data:import:payment-method-store
console data:import:glossary
console navigation:build-cache
console oms:process-cache:warm-up
console router:cache:warm-up
console router:cache:warm-up:backend-gateway
npm run yves
```

---

## [1.0.2] - 2026-06-11

### Fixed
- Non-Mollie payments behaved incorrectly when the Mollie package was installed.

---

## [1.0.1] - 2026-04-02

### Changed
- Added user agent strings to all Mollie API calls to improve support and debugging.
    - Includes platform version (e.g. Spryker/202507.0)
    - Includes plugin version (e.g. MollieSpryker/1.0.1)
    - Includes UAP identifier required by Mollie

---

## [1.0.0] - 2026-03-26

### Added
- Initial Phase 1 release

### Notes
- Reviewed and approved by Mollie
- Phase 2 development is ongoing on main branch
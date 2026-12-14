# 10. Non-Functional Requirements

## Performance
Search results < 2 s on mobile; p95 API < 500 ms; search suggestions < 300 ms; hold + create booking completes in a few seconds (excluding payment page).

## Scalability
Peaks on holidays, long weekends and sale events (multiples of average). Search is read-heavy and cached; booking/inventory are write-heavy and strongly consistent. Services scale independently. New cities = configuration.

## Availability and reliability
- 99.9% for search→book→pay path. Non-critical services (reviews, promotions, notifications) degrade gracefully.
- **No lost or duplicated bookings**: double submit, retry, or duplicate webhook yields exactly one booking and one charge (idempotency keys + unique constraints).
- **No double-booking**: inventory decrement is atomic and checked (`units_available >= n`).
- Events never lost (outbox); consumers idempotent.
- Backups with tested restore; zero-downtime deploys.

## Consistency
Booking, payment and refund always agree. Sagas with compensation: payment after expiry → refund; confirm failure → release + refund.

## Security
Hash passwords (bcrypt/argon2); short-lived tokens; RBAC enforced in services; object-level checks (guest only own bookings; hotel only own property); HTTPS; encryption at rest for PII; no card data; input validation; rate limits and lockouts on login/OTP; admin actions audit-logged; dependency scanning; no secrets in git.

## Privacy
Collect minimum; guest contact visible to hotel only for active/upcoming bookings; ID documents encrypted with retention limits; deletion/correction requests honoured subject to legal retention (invoices).

## Observability
Health, metrics (bookings/min, hold→confirm conversion, payment success rate, expired holds, inventory conflicts), structured logs with `requestId`, alerts for stuck PENDING_PAYMENT, payment success drop, outbox lag, error rate. Runbooks.

## Usability / accessibility
Mobile-first guest app; clear total price; WCAG AA contrast, keyboard navigation, alt text; meaningful errors; loading states.

## Compatibility
Latest two versions of Chrome, Safari, Edge, Firefox; Android/iOS browsers; slow networks (lazy images).

## Maintainability
Same structure in every service; automated tests at unit/integration/contract/E2E; versioned contracts; IaC.

## Compliance
Auditable financial records; GST invoices; property licence expiry tracking; guest ID rules (e.g. Form C for foreign nationals) in v1.

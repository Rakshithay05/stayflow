# 11. Scope and Roadmap

## Principles
Thin complete vertical slices; start with the core loop *search → hold → pay → confirm → stay → payout*; richness later.

## MVP – "the booking loop works"
**Guest:** register/login, search by destination+dates+guests, hotel page, room/rate selection, hold, pay online (+pay at hotel), confirmation, my trips, cancel with refund preview, basic notifications.
**Hotel:** onboarding + approval, property/room types/rate plans, availability and rate calendar, reservations list, check-in/out/no-show, basic report.
**Admin:** approve hotels, booking monitor, refunds, suspend users/hotels.
**Platform:** auth/roles, payment + refunds, notifications, monitoring, CI/CD.

## Version 1 – "a good experience"
Map search, reviews and replies, promotions, booking modification, payout statements, full reports, saved payment methods, OpenSearch, GST invoices, support tickets.

## Version 2 – "growth"
Channel manager integrations, multi-city/language, loyalty, dynamic pricing, packages (hotel+transfer), multi-room different types, group bookings, fraud detection, sponsored listings.

## Out of scope (for now)
Flights/trains/cabs, international payments/multi-currency, native apps, hotel PMS replacement, vacation-rental host tooling.

## First vertical slice (implemented as the golden code)
**"A guest books a room."** Quote → hold → create booking (idempotent) → payment-completed event confirms → guest sees booking → guest cancels with computed refund → hold expiry job. Touches REST, DB migration, outbox, Kafka, state machine, tests, React page.

## Open questions
Payment provider? Pay-at-hotel in MVP? Instant-confirm vs hotel-confirm? Launch city and tax slabs? Does the hotel set its own cancellation policy within platform bounds? Channel manager timeline?

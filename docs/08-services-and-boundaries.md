# 8. Services and Boundaries
Each service owns its data. A service never reads another's database; it calls an API or reacts to events.

## 8.1 Catalogue
| Service | Responsibility | Owns |
|---|---|---|
| **api-gateway** | Single entry; routing, JWT check, rate limit, request IDs, CORS | nothing |
| **auth-service** | Credentials, login, tokens, OTP, roles, lockout | credentials, tokens, roles |
| **user-service** | Guest/staff profiles, travellers, account status | profiles |
| **property-service** | Hotels, onboarding & approval, room types, amenities, photos, policies, rating summary | properties, room types, rate plans (definitions) |
| **inventory-service** | Per-night availability, holds, confirm/release, stop-sell, atomic decrement | availability, holds |
| **pricing-service** | Rate calendar, quotes, taxes/fees, promo application | rates, tax config, quotes |
| **search-service** | Destination/hotel search, filters, ranking (read model fed by events) | search index |
| **booking-service** ⭐ *golden* | Booking creation, lifecycle, cancellation calc, history, expiry | bookings, history, outbox |
| **payment-service** | Payment intents, webhooks, refunds, payouts/settlement | payments, refunds, payouts |
| **notification-service** | Email/SMS/push, templates, preferences | templates, message log |
| **review-service** | Reviews, replies, moderation | reviews |
| **promotion-service** | Coupons, eligibility, redemptions | promotions |

## 8.2 Frontend → services (via gateway)
Guest web: auth, user, search, property, pricing, booking, payment, review, promotion. Partner portal: auth, property, inventory, pricing, booking, payment (payouts), review. Admin: all.

## 8.3 Communication
- **REST** when an answer is needed now (quote, hold, create payment).
- **Events** (Kafka) when something happened (BookingConfirmed). Outbox pattern guarantees no lost events; consumers are idempotent.

## 8.4 Key events (see `contracts/events`)
| Event | Published by | Consumed by |
|---|---|---|
| UserRegistered | auth/user | notification, promotion |
| PropertyApproved / PropertyUpdated | property | search, notification |
| InventoryChanged | inventory | search |
| BookingCreated | booking | payment, notification |
| PaymentCompleted / PaymentFailed | payment | booking |
| BookingConfirmed | booking | inventory (confirm), notification, partner views, promotion |
| BookingExpired | booking | inventory (release) |
| BookingCancelled | booking | inventory (release), payment (refund), notification |
| BookingCheckedIn / CheckedOut / NoShow | booking | notification, review (eligibility), payment (payout eligibility) |
| RefundIssued | payment | notification |
| ReviewSubmitted | review | property (rating) |

## 8.5 Rules
- Contracts (OpenAPI, event schemas) live in `contracts/` and change carefully/backward-compatibly.
- Store copies of data you need for display (e.g. booking keeps hotel name, room name, price breakdown and policy snapshots).
- Booking → Inventory/Pricing calls need timeouts, retries (idempotent), and circuit breakers; Booking never confirms without a successful hold.

# 5. User Journeys

## J1. Search and view hotel
Guest → Gateway → **Search** (query index; Redis-cached) → **Pricing** (stay totals) → **Inventory** (availability). Search results are *eventually consistent*; price/availability are re-validated at hold time.

## J2. Book and pay (happy path)
1. Guest selects room + rate plan; Guest app calls **Booking** `POST /v1/bookings` with `Idempotency-Key`.
2. Booking asks **Pricing** for a quote (or validates a quote token) and **Inventory** to `hold` N nights x units (TTL 15 min).
3. Booking saves booking `PENDING_PAYMENT` + outbox `BookingCreated`.
4. **Payment** creates a payment intent with the provider; guest pays.
5. Provider webhook → Payment records `PaymentCompleted` (idempotent on provider ref) → event.
6. Booking consumes it → `CONFIRMED`, asks Inventory to `confirm` the hold → event `BookingConfirmed`.
7. **Notification** sends confirmation; **Partner** portal shows reservation.

## J3. Payment fails
Payment emits `PaymentFailed`; booking stays `PENDING_PAYMENT` while hold is valid; guest can retry. Hold expiry → Booking `EXPIRED`, Inventory `release`.

## J4. Hold expires / abandoned
Scheduler (every minute) finds `PENDING_PAYMENT` with `hold_expires_at < now` → `EXPIRED` + `BookingExpired` → Inventory releases. If payment succeeds *after* expiry: Payment refunds automatically (compensation) and guest is notified.

## J5. Sold out race
Two guests hold the last room. Inventory's atomic decrement lets one succeed; the other gets `409 INVENTORY_UNAVAILABLE` and is offered alternatives.

## J6. Guest cancels
Booking computes refund from the **policy snapshot** stored on the booking → `CANCELLED` + `BookingCancelled{refundAmount}` → Inventory releases nights; Payment refunds to original method; Notification informs both parties.

## J7. Hotel cancels / overbooking (rare)
Partner/admin cancels with reason; guest gets **full refund** regardless of policy; admin is alerted; guest offered relocation (v1).

## J8. Stay lifecycle
Front desk: `CONFIRMED → CHECKED_IN → CHECKED_OUT`. If guest does not arrive by end of check-in day: `NO_SHOW` (hotel marks or system at night audit per policy; charge per policy). `CHECKED_OUT` enables review and payout eligibility.

## J9. Hotel onboarding
Partner registers → admin approves → Property becomes searchable only when it has ≥1 room type, ≥1 rate plan and inventory.

## J10. Payout
Weekly: Payment collects `CHECKED_OUT` bookings → computes commission → settlement record → payout to hotel bank account; statement available in portal.

# 6. Business Rules
Defaults for planning; make them configuration.

## 6.1 Booking lifecycle
| Status | Meaning | Moved by |
|---|---|---|
| PENDING_PAYMENT | Room held, awaiting payment (or hotel confirmation for pay-at-hotel if instant-confirm is off) | Guest creates |
| CONFIRMED | Paid (or pay-at-hotel accepted); room guaranteed | System on payment |
| CHECKED_IN | Guest arrived | Hotel |
| CHECKED_OUT | Stay completed (terminal; payout and review eligible) | Hotel |
| CANCELLED | Cancelled by guest/hotel/admin | Guest/hotel/admin |
| EXPIRED | Hold lapsed without payment | System |
| NO_SHOW | Guest never arrived | Hotel/system |
| FAILED | Could not complete (e.g. payment after expiry, inventory conflict) | System/admin |

**Allowed:** PENDING_PAYMENT → CONFIRMED / EXPIRED / CANCELLED / FAILED; CONFIRMED → CHECKED_IN / CANCELLED / NO_SHOW; CHECKED_IN → CHECKED_OUT. Terminal: CHECKED_OUT, CANCELLED, EXPIRED, NO_SHOW, FAILED. No other jumps. Every change is logged with time, actor and reason.

## 6.2 Property availability
Searchable only if **Approved**, not suspended, with ≥1 active room type, rate plan and inventory. Stop-sell blocks new bookings only.

## 6.3 Stay rules
- Nights = check-out date − check-in date; min 1, max 30 (config). Check-in must be today or later (hotel time zone); max advance 365 days.
- Check-in/out times are hotel policy (default 14:00 / 11:00). Late arrivals after midnight keep the booking until night audit.
- Occupancy per room type: max adults, max children, max total; extra-bed rules.
- A booking holds **one room type + one rate plan** x 1–5 rooms in MVP.
- Rate plan constraints: min/max stay, closed-to-arrival, closed-to-departure, advance-purchase.

## 6.4 Pricing
**Total = Σ nightly room rates × rooms + extra-guest charges + taxes + convenience fee − discount**
- Nightly rate comes from the rate calendar (override > seasonal > weekday/weekend > base).
- **Taxes:** stay tax is slab based on the *per-room per-night tariff* (config; e.g. India GST: ≤ ₹7,500 → 12%, above → 18%). Computed at quote time and **snapshotted**.
- Prices shown to guests are all-inclusive totals. Money is in minor units (paise), `HALF_UP` rounding per line, never negative.
- **A quote is valid 10 minutes** and is re-validated at hold; prices copied into the booking at creation and never change afterwards.
- Discount never exceeds coupon max nor the room amount.

## 6.5 Inventory and holds
- Inventory is a count per room type per night. A **hold** decrements atomically for all nights or none.
- Hold TTL 15 minutes; confirm converts hold to sold; release returns it.
- Overbooking buffer is 0 in MVP.

## 6.6 Payment rules
- Methods: UPI, card, wallet, net banking; **pay at hotel** only if rate plan allows and booking total ≤ limit (e.g. ₹20,000) and guest not flagged.
- Booking is CONFIRMED only after verified payment success (webhook, signature checked). Callbacks are idempotent.
- Never charge twice for one booking. Card data never stored.
- Payment received after hold expiry → auto refund.
- Pay-at-hotel: card guarantee optional (v1); no-show fee per policy.

## 6.7 Cancellation policy (snapshotted on booking)
| Policy | Refund |
|---|---|
| FREE_CANCELLATION (until N hours before check-in, default 48h) | 100% before cutoff; after cutoff: first night charged |
| PARTIAL | e.g. 100% > 7 days; 50% 2–7 days; 0% < 2 days |
| NON_REFUNDABLE | 0% (taxes follow rules; convenience fee non-refundable) |
- Cutoff is measured against check-in time **in hotel time zone**.
- Hotel/platform-initiated cancellation: always 100%.
- Refund goes to the original method. Convenience fee refundable only on hotel/platform fault.
- Guests see exact refund before confirming cancel.

## 6.8 No-show
If not checked in by the end of check-in day (night audit), hotel may mark NO_SHOW; first night is charged (paid bookings: retained; pay-at-hotel: hotel claims). Inventory for remaining nights is released.

## 6.9 Hotel payouts
Payout = Room revenue (CHECKED_OUT, net of taxes collected on behalf of govt as per rules) − Commission − Refund/penalty attributable to hotel ± adjustments. Settled weekly (T+7 after check-out). Commission % set per hotel.

## 6.10 Refunds and disputes
Auto refund: hotel/platform cancel, payment-after-expiry, policy-eligible guest cancel. Requested: guest raises issue within 7 days after check-out (misrepresented room etc.); support approves full/partial/reject with mandatory reason. Decisions are audit-logged.

## 6.11 Promotions
Code, type (percent/flat), max discount, min booking value, validity, usage limits (total/per guest), hotel/city/first-booking restrictions. **One coupon per booking.** Discount applies to room amount only. Cancelled booking returns usage.

## 6.12 Reviews
1–5 per category + overall; only guests with a **CHECKED_OUT** booking, once, within 30 days. Hotel rating = average of recent reviews, shown after minimum count. Admin can hide abusive reviews.

## 6.13 Accounts and access
Roles: guest, hotel (owner, manager, front_desk), admin (support, ops, finance, marketing). Hotels see only their property's bookings. Guest contact details shared with hotel only for active/upcoming bookings. Suspended accounts cannot book or operate.

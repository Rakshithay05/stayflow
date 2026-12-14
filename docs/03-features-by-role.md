# 3. Features by Role

## 3.1 Guest
### Account
Register/login/logout, forgot password, profile, saved travellers (name, ID optional), saved payment preferences (provider-held).
### Discovery
- **Search** by destination (city, area, landmark, hotel name), dates, rooms and guests (adults, children with ages).
- **Results** list/map: photo, name, star class, rating, distance, amenities, **total price for stay** (and per night), "only 2 left" when low, free-cancellation badge.
- **Filters:** price, star, rating, amenities (wifi, pool, breakfast), property type, free cancellation, pay at hotel. **Sort:** popularity, price, rating, distance.
### Hotel page
Gallery, description, amenities, policies (check-in/out times, cancellation, children, pets), location map, room types each with rate plans (e.g. Room only, Breakfast included, Free cancellation vs Non-refundable) and live price/availability, reviews.
### Booking
- Select room + rate plan → **review** (price breakdown, policy, taxes) → traveller details → payment.
- **Hold:** inventory is held for 15 minutes during checkout; countdown shown.
- Pay online (UPI, card, wallet, net banking) or **pay at hotel** if allowed. Retry failed payment without losing the hold (until it expires).
- Confirmation with booking reference, voucher PDF, add-to-calendar.
### My trips
Upcoming/past/cancelled, booking detail, **cancel** (shows refund amount before confirming), **modify** (dates/guests – MVP: cancel and rebook; v1: modify), download invoice, contact hotel, rebook.
### Reviews
Rate cleanliness, service, location, value (1–5) and comment after check-out.

## 3.2 Hotel partner
- **Onboarding:** property details, address+map pin, photos, amenities, policies, documents (licence, GST), bank details → admin approval.
- **Room types:** name, occupancy rules, bed types, size, photos, amenities, number of units.
- **Rate plans:** base rate, meal plan, cancellation policy, pay-now/pay-at-hotel, min/max stay, weekday/weekend/seasonal rules.
- **Availability calendar:** per room type per night: units available, rate override, stop-sell, bulk edit.
- **Reservations:** list/calendar of bookings (New, Upcoming, In-house, Departures, Cancelled, No-show), guest details, special requests, internal notes.
- **Front desk actions:** check-in, check-out, mark no-show, add charges (extras), request modification.
- **Reports:** occupancy, ADR, revenue, lead time, cancellations, source.
- **Payouts:** statements by period with commission and deductions.
- **Reviews:** read and reply.

## 3.3 Admin
Approve/reject/suspend hotels; edit commission; user management; booking monitoring (stuck PENDING_PAYMENT, failed payments, overbooking alerts); manual cancel/modify; refunds and complaints queue; promotions; content moderation (photos, reviews); reports; audit log.

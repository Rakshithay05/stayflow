# 1. Product Overview

## 1.1 What StayFlow is
StayFlow is an online hotel booking platform. A traveller searches for hotels at a destination for given dates and guests, compares rooms and prices, books and pays, and receives a confirmation. The hotel sees the reservation, welcomes the guest and is paid by the platform.

It is a **two-sided marketplace plus operations**:
1. **Guests** who want a place to stay.
2. **Hotel partners** (hotels, guest houses, resorts) who sell rooms.
3. **Administrators** who onboard hotels, resolve disputes, refund and report.

## 1.2 Problems solved
**Guests:** unclear total price (taxes, fees), stale availability, uncertain cancellation terms, no single confirmation to rely on.
**Hotels:** empty rooms, phone/WhatsApp bookings that cause overbooking, no demand data, late payments.
**Platform:** must never sell the same room twice, take payment safely, and settle money fairly.

## 1.3 Revenue model
- **Commission** – percentage of room revenue (e.g. 12–20%, set per hotel by admin).
- **Convenience fee** – small fee per booking paid by guest.
- **Promotions** – discounts funded by platform or hotel.
- **Later:** sponsored listings, subscriptions.

## 1.4 The applications
| App | Used by | Device | One line |
|---|---|---|---|
| Guest web | Guests | Phone first | Search, book, pay, manage trips, review |
| Partner portal | Hotel owners, front-desk staff | Laptop/tablet | Rooms, rates, availability, reservations, payouts |
| Admin portal | Operations, support, finance | Desktop | Approve, monitor, refund, report |

## 1.5 A day in the life of one booking
1. Ananya searches "Goa, 20–23 Dec, 2 adults" and sees hotels with the **total price for the stay**.
2. She opens "Sea Breeze Resort", picks a Deluxe Sea View room on the Free-cancellation rate.
3. Checkout **holds** the room for 15 minutes; she pays by UPI.
4. Payment succeeds → booking **CONFIRMED**; she gets email/SMS with a booking reference.
5. Sea Breeze's front desk sees the reservation. On 20 Dec they mark her **CHECKED_IN**; on 23 Dec **CHECKED_OUT** (COMPLETED).
6. She reviews the stay. Later the hotel sees a payout; admin sees the booking in daily numbers.

## 1.3 Scope assumptions
- One country, INR, English UI. Prices shown inclusive of taxes at checkout.
- Hotels sell **room types** with **rate plans**; availability is a per-night count.
- Pay now (online) or pay at hotel where the hotel allows it.
- Web only. Hotels manage inventory in StayFlow (no channel manager in MVP).

## 1.4 Success looks like
- Search to confirmed booking in a few minutes.
- **Zero double-bookings**; zero charged-without-booking.
- Hotels respond to modifications/issues quickly; payouts are traceable to bookings.

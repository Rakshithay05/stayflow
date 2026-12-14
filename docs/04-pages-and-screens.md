# 4. Pages and Screens

All list pages: loading indicator, empty state, friendly error with retry. Protected pages redirect to login and return. Guest app is phone-first; partner/admin tablet/desktop-first.

# 4A. Guest Web
| Page | Purpose / content | Key actions | Special states |
|---|---|---|---|
| Home | Destination search (where, dates, guests), popular destinations, offers, "continue your search" | Search | No dates → defaults tomorrow, 1 night |
| Search results | Filter bar, sort, hotel cards (total price, rating, badges), map toggle | Filter, sort, open hotel | "No stays match" + clear filters; "Sold out for these dates – try nearby dates" |
| Hotel detail | Gallery, amenities, policies, room list with rate plans, reviews, map | Select room/rate | Sold out rooms disabled; price changed notice |
| Review booking | Price breakdown (room, taxes, fees, discount), policy summary, promo field | Apply coupon, continue | Hold countdown; rate no longer available |
| Traveller details | Lead guest (name, phone, email), special requests, GST details | Continue | Validation |
| Payment | Method choice, pay button, hold timer | Pay, retry, switch method | Hold expired → back to hotel with message |
| Confirmation | Reference, hotel, dates, amount, policy, voucher | View trip, download, add to calendar | Pending payment confirmation (polling) |
| My trips | Tabs Upcoming/Past/Cancelled | Open, cancel, rebook | "No trips yet" |
| Booking detail | Status timeline, stay info, charges, cancellation policy, refund status, invoice | Cancel (with refund preview), contact hotel | Refund pending/completed |
| Write review | Ratings + comment | Submit | Only after check-out, once |
| Profile | Details, travellers, password | Edit | |
| Help | Issue form for a booking, past requests | Submit | |

# 4B. Partner Portal
| Page | Content | Actions |
|---|---|---|
| Registration / status | Multi-step property onboarding; Pending/Approved/Rejected | Submit documents |
| Dashboard | Today arrivals/departures/in-house, occupancy, revenue, alerts (low inventory, unpaid) | Quick links |
| Reservations | List + calendar view, filters, detail drawer | Check-in, check-out, no-show, note |
| Availability and rates | Calendar grid by room type x date | Edit units, rate, stop-sell, bulk update |
| Room types and rate plans | CRUD | Create/edit/disable |
| Property profile | Info, photos, policies, amenities | Edit |
| Reports | Date range, occupancy/ADR/revenue charts | Export |
| Payouts | Statements, booking-level breakdown | Download |
| Reviews | Reviews list | Reply |
| Staff | Users and roles | Invite/remove |

# 4C. Admin Portal
Login (+2FA) · Dashboard (bookings, GMV, cancellations, pending approvals/refunds, alerts) · Hotels (approve/suspend/commission) · Guests · Booking monitor (filters; timeline; cancel, refund, force-confirm, release hold) · Refunds & complaints queue · Promotions · Content moderation · Payouts & reconciliation · Reports · Audit log.

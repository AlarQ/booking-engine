# Glossary / Ubiquitous Language

> Source: Miro board "Booking service" — vocabulary note.

- **Organization** — A business entity using the booking system to manage its resources, offerings, customers, bookings, payments, notifications, and complaints.
- **Customer** — A person or company that makes bookings within an organization. May have contact details, booking history, payment history, complaint history.
- **Reservation** — A reservation of a specific offering by a customer, assigned to a specific resource within a defined time range. The core transaction.
- **Payment** — A financial transaction related to a booking. Tracks amount, currency, provider, status, refunds, and whether paid / partially paid / failed.
- **Notification** — A message scheduled or sent by the system to a customer, resource, or org member. Via email, SMS, or other channels; usually triggered by booking events.
- **Complaint** — A customer issue, complaint, or dispute related to a booking, payment, resource, or offering. Tracks problem, communication, status, resolution.
- **Resource** — A bookable asset that can perform or host a booking: person, room, place, equipment, or any limited-capacity unit.
- **Availability** — Rules determining when a resource accepts bookings. Computed from working hours, breaks, days off, existing bookings, manual blocks, timezone rules.
- **Offering** — A bookable product or service. Defines what can be booked, how long it takes, under which conditions.
- **Pricing** — Rules determining the price of an offering. May depend on offering, resource, duration, date, time, customer type, or org-specific rules.

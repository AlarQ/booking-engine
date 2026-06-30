# Domain Model

> Source: Miro board "Booking service" — entity shapes + status enums.

## Entities

| Entity | Notes |
|--------|-------|
| **Account** | role: `customer`, `staff`, `support`, `admin` |
| **Reservation** | Core transaction. Has status enum (below). |
| **Payment** | Has status enum (below). |
| **Notification** | Message sent to customer/resource/org member. |
| **Complaint** | Customer issue/dispute linked to a reservation. Has status enum (below). |
| **Resource** | Bookable asset. Abstract over `Employee` and `Equipment`. |
| **Employee** | A kind of Resource (person). |
| **Equipment** | A kind of Resource (asset). |
| **Availability** | Computed rules of when a Resource accepts bookings. |
| **Calendar** | Belongs to a Resource; holds slots. |
| **Offering** | Bookable product/service. |
| **Pricing** | Price rules; belongs to an Offering. |

`Employee` + `Equipment` are grouped (dashed box) as concrete subtypes of **Resource**.
`Pricing` + `Offering` are grouped (dashed box).

## Status enums

```
Reservation.status : CREATED | PENDING_PAYMENT | CONFIRMED | CANCELLED | EXPIRED | COMPLETED | NO_SHOW
Payment.status     : PENDING | PAID | FAILED | REFUNDED          (+ PARTIALLY_REFUNDED per use cases)
Complaint.status   : OPEN | IN_REVIEW | WITHDRAWN | RESOLVED | REJECTED
```

## Relationships

- Reservation → Account (required)
- Reservation → Offering (required)
- Reservation → Resource (required; Resource must be assigned to the Offering)
- Payment → Reservation (belongs to)
- Complaint → Reservation (relates to)
- Pricing → Offering (belongs to)
- Calendar → Resource (belongs to)
- Availability reads Calendar slots

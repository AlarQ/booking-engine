# Business Rules

> Source: Miro board "Booking service" — business rules note.

1. Reservation must have an Account.
2. Reservation must have an Offering.
3. Reservation must have a Resource.
4. Selected Resource must be assigned to the selected Offering.
5. Reservation can be created only if Availability allows the selected slot.
6. Reservation start time must be before end time.
7. Reservation cannot overlap an unavailable Calendar slot.
8. A cancelled reservation cannot be completed.
9. An expired reservation cannot be confirmed without a new payment flow.
10. Payment must belong to a Reservation.
11. Complaint must relate to a Reservation.
12. Pricing must belong to an Offering.
13. Calendar must belong to a Resource.

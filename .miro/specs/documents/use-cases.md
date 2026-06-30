# Use Cases

> Source: Miro board "Booking service" — use-case notes (Reservation, Payment, Complaint, Notification, Service).

## Reservation

### Create reservation
- **Actor**: customer, staff, support, admin
- **Checks**: account can create; offering active; resource active; resource assigned to offering; calendar slot available; time matches offering duration
- **Result**: reservation created; slot blocked; status `CONFIRMED` or `PENDING_PAYMENT`
- **Side effects**: payment may be requested; notification may be sent

### Cancel reservation
- **Actor**: customer, staff, support, admin
- **Checks**: reservation exists; account can cancel; status allows cancellation; cancellation policy allows
- **Result**: status `CANCELLED`; calendar slot released
- **Side effects**: cancellation notification sent; refund may be requested

### Change reservation time
- **Actor**: customer, staff, support, admin
- **Checks**: reservation exists; account can change; status allows changes; new slot available; new time matches offering duration
- **Result**: time changed; old slot released; new slot blocked
- **Side effects**: change notification sent; reminders recalculated; price may be recalculated

### Change reservation resource
- **Actor**: staff, support, admin
- **Checks**: reservation exists; account can change resource; new resource active; new resource assigned to offering; new resource calendar has available slot
- **Result**: reassigned to new resource; old slot released; new slot blocked
- **Side effects**: change notification sent

### Complete reservation
- **Actor**: staff, support, admin
- **Checks**: reservation exists; status `CONFIRMED`; account can complete; reservation time has passed
- **Result**: status `COMPLETED`
- **Side effects**: optional completion notification

### Mark reservation as no-show
- **Actor**: staff, support, admin
- **Checks**: reservation exists; status `CONFIRMED`; account can mark no-show; reservation time has passed
- **Result**: status `NO_SHOW`
- **Side effects**: optional notification

## Payment

### Request payment
- **Actor**: system, staff, support, admin
- **Checks**: reservation exists; reservation requires payment; payment not already completed
- **Result**: payment created; status `PENDING`; reservation may become `PENDING_PAYMENT`
- **Side effects**: payment notification sent; provider request created

### Confirm payment
- **Actor**: payment provider, system, admin
- **Checks**: payment exists; status `PENDING`; provider confirms success
- **Result**: payment status `PAID`; reservation status `CONFIRMED`
- **Side effects**: confirmation notification sent; reminders scheduled

### Fail payment
- **Actor**: payment provider, system
- **Checks**: payment exists; status `PENDING`; provider reports failure
- **Result**: payment status `FAILED`; reservation remains `PENDING_PAYMENT` or becomes `EXPIRED`
- **Side effects**: payment-failed notification may be sent

### Expire unpaid reservation
- **Actor**: system
- **Checks**: reservation status `PENDING_PAYMENT`; payment not confirmed before deadline
- **Result**: reservation status `EXPIRED`; calendar slot released
- **Side effects**: expiration notification may be sent; pending payment may be cancelled

### Refund payment
- **Actor**: admin, support (if allowed)
- **Checks**: payment exists; status `PAID`; account can refund; refund policy allows
- **Result**: payment status `REFUNDED` or `PARTIALLY_REFUNDED`
- **Side effects**: refund notification sent

## Complaint

### Create complaint
- **Actor**: customer, support, admin
- **Checks**: reservation exists; account can create; complaint window open
- **Result**: complaint created; status `OPEN`; linked to reservation
- **Side effects**: support/admin notification sent

### Withdraw complaint
- **Actor**: customer, support, admin
- **Checks**: complaint exists; status allows withdrawal; account can withdraw
- **Result**: status `WITHDRAWN`
- **Side effects**: complaint-update notification sent

### Resolve complaint
- **Actor**: support, admin
- **Checks**: complaint exists; status `OPEN` or `IN_REVIEW`; account can resolve
- **Result**: status `RESOLVED`; resolution saved
- **Side effects**: customer notification sent; refund or reservation change may be triggered

### Reject complaint
- **Actor**: support, admin
- **Checks**: complaint exists; status `OPEN` or `IN_REVIEW`; account can reject
- **Result**: status `REJECTED`; rejection reason saved
- **Side effects**: customer notification sent

## Notification

### Send reservation notification
- **Actor**: system
- **Triggered by**: reservation created / confirmed / cancelled / changed / completed / marked no-show
- **Result**: notification created; sent; delivery status stored

### Send payment notification
- **Actor**: system
- **Triggered by**: payment requested / confirmed / failed / refunded
- **Result**: payment notification created; sent; delivery status stored

## Service (management)

### Manage offering
- **Actor**: staff, admin
- **Operations**: create / edit / disable offering; assign resources to offering; update offering pricing
- **Rules**: disabled offering cannot be booked; offering must have assigned resource to be bookable; pricing belongs to offering

### Manage resource
- **Actor**: staff, admin
- **Operations**: create / edit / disable resource; assign resource to offering; manage resource calendar
- **Rules**: disabled resource cannot be assigned to new reservation; resource must have calendar; calendar belongs to resource

### Manage calendar
- **Actor**: staff, support, admin
- **Operations**: add available slot; block slot; edit slot; remove slot
- **Rules**: calendar belongs to resource; availability reads calendar slots; confirmed reservation should not be invalidated without cancel/reschedule flow

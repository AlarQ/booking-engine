# RBAC — Permissions Matrix

> Source: Miro board "Booking service" — per-entity permission shapes.
> Roles: `customer`, `staff`, `support`, `admin`. `admin` = full access everywhere.

## Account
- role: `customer`, `staff`, `support`, `admin`

## Reservation
- **customer**: creates own, edits own, cancels own
- **staff**: views assigned, updates status
- **support**: creates, edits, cancels
- **admin**: full access

## Offering
- **customer**: views active offerings
- **staff**: views, creates, edits, disables offering and price
- **admin**: full access

## Resource
- **customer**: views active resources
- **staff**: views, creates, edits, disables resource and calendar
- **admin**: full access

## Payment
- **customer**: pays own reservation
- **support**: views payment status, refunds, manages payment issues
- **admin**: full access

## Calendar
- **customer**: views available slots
- **staff**: views own availability
- **support**: views/manages availability
- **admin**: full access

## Complaint
- **customer**: creates own, withdraws own
- **support**: reviews, resolves, rejects
- **admin**: full access

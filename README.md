# Nail Tech Helper

A full-stack appointment management platform for a nail technician business. It gives customers a public website to browse the technician's work and book appointments online, and gives the business owner an admin panel with full control over appointments, services, and clients.

## What it does

**For customers (public website)**
- Browse the technician's work and the list of offered services with prices
- Pick a service, see only genuinely available dates and times, and book instantly — no account required
- Book as a guest with full name and phone number (email optional)
- Add the booked appointment to a personal calendar (Apple / Google / Outlook) via an `.ics` file

**For the business owner (admin panel)**
- Manage appointments: create, edit, cancel, and reschedule
- Manage services as fully editable entities — name, price, and duration are controlled by the owner, not hard-coded
- Manage the customer base, including pre-registering existing clients
- Control availability: working hours, days off, and blocked time ranges

## Key design decisions

- **Instant booking.** Customers only ever see slots that are truly free (derived from existing appointments and the owner's availability), so bookings are confirmed immediately — no approval queue.
- **Price and service snapshots.** Each appointment stores the service name and price at booking time, so revenue history stays accurate even when services change later.
- **Guest booking keyed by phone.** Phone numbers are normalized and used to match bookings to existing customer records, avoiding duplicates between owner-registered and self-registered customers.
- **Honest appointment lifecycle.** Statuses: `SCHEDULED` → `COMPLETED` (automatic after the appointment ends), with `CANCELLED` and `NO_SHOW` handled explicitly so no-shows never inflate revenue metrics.
- **Safe concurrent booking.** Slot availability is enforced at the database level, so two customers racing for the same slot can never both succeed.

## Tech stack

- **Backend:** Node.js + TypeScript with NestJS (Fastify HTTP adapter) — structured, modular server framework with first-class dependency injection
- **Database:** PostgreSQL — relational integrity and the concurrency guarantees the booking flow depends on
- **ORM:** Prisma — type-safe database access and migrations
- **Frontend:** React — a public booking site and an admin panel sharing the same API

## Repository structure

```
apps/
  api/   # NestJS backend (in progress)
  web/   # React frontend (planned)
```

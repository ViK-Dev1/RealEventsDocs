<h1 align="center">RealEvents</h1>

<p align="center">
   High-Concurrency Event Booking Platform
</p>

<p align="center">
  🎟️ Real-Time &nbsp;|&nbsp; 🔒 No Double-Booking &nbsp;|&nbsp; 📈 Built to Scale
</p>

<p align="center">
  <img src="static-files/allBookingsImage-rounded.png" width="200" />
</p>

---

> [!NOTE]
> 🚧 **Work in progress** — RealEvents is still under active development.
> As soon as it is ready, a full and extensive documentation will be published in this repository.
> The source code lives in a private repository, available only on request.

---

**RealEvents** is an event booking platform built to handle flash-sale traffic: thousands of users hitting the same concert page at the same time, all competing for a limited number of seats — and **double-booking is never acceptable**.

Agencies publish concerts and manage their events and bookings, while users browse events, pick their seats on a live seat map and complete the purchase. Seats are claimed atomically through **Redis** distributed locks, while **PostgreSQL** remains the single source of truth for confirmed bookings.

---

### 🧩 What's inside

- **Microservices backend** — C# .NET and Python FastAPI services: API gateway, auth, users, agencies, booking, payments, notifications, email workers, analytics and real-time WebSocket updates
- **Booking engine** — per-seat locking, auto / manual / hybrid seat selection, idempotent requests and a full lock → payment → confirmation state machine
- **Payments** — pluggable provider: local stub or **Stripe** test mode, with results delivered via webhook
- **Async notifications** — Redis queues feeding a notification service and an email worker pool that sends responsive HTML confirmation and refund emails
- **Infrastructure** — Docker, PostgreSQL + PgBouncer, Redis, TimescaleDB, MinIO, n8n, Prometheus and Grafana
- **Frontend** — Next.js + TypeScript agency dashboard and user platform with a live seat map, styled with Tailwind CSS and enriched with UI libraries such as Radix UI, Lucide icons and Lenis smooth scrolling

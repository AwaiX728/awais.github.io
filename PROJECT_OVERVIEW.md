# Unlimit POS — Backend & Payments Architecture

Backend services behind a self-service **Android POS kiosk** (Zebra KC50 hardware, 1080×1920
portrait): customers browse the catalog, build a cart, and pay contactlessly via **Stripe /
Softpay Tap-to-Pay**, backed by an **offline-first order pipeline** so the customer never waits on
the network. I owned the backend architecture, payments integration and deployment for this
platform as Technical Team Lead.

---

## Table of Contents

- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Key Services](#key-services)
- [Payments — Webhook-Driven Confirmation](#payments--webhook-driven-confirmation)
- [Offline-First Order Sync](#offline-first-order-sync)
- [Deployment](#deployment)
- [Documentation](#documentation)

---

## Tech Stack

| Category | Technology | Purpose |
|---|---|---|
| Runtime | Node.js / NestJS | Primary API framework |
| Language | TypeScript | Type-safe services & DTOs |
| Database | MySQL | Order ledger, catalog, device & auth records |
| Realtime | Socket.IO | Catalog push, payment-confirmation events |
| Payments | Stripe, Softpay Tap-to-Pay | Contactless checkout, webhook reconciliation |
| Auth | JWT | Per-device kiosk authentication |
| Background jobs | Queue-based retry with backoff | Order upload reconciliation |
| Containerization | Docker & Docker Compose | Local & production parity |
| Hosting | AWS (EC2, Lightsail), Nginx | API hosting & reverse proxy |
| CI/CD | Git-based pipeline | Build, test, deploy on merge |

---

## Architecture

Three-layer backend, mirroring the kiosk's offline-first client design:

```
api/            NestJS controllers & DTOs — catalog, cart, checkout, payments, device auth
domain/         Order lifecycle state machine, payment reconciliation logic
data/           MySQL repositories (orders, catalog, devices), Redis-backed session/cache
realtime/       Socket.IO gateway — catalog push, payment.success / payment.failed events
```

Key patterns:

- **Order lifecycle decoupled from payment lifecycle** — an order persists as soon as it's
  uploaded; payment state (`PENDING_PAYMENT` → `PAID` / `PAYMENT_FAILED` / `PAYMENT_CANCELLED`)
  transitions independently once the payment provider confirms.
- **Backend as the source of truth for payment state** — the kiosk never trusts the on-device SDK
  result alone; the webhook from Stripe/Softpay is canonical.
- **Provider-agnostic payment interface** — Stripe and Softpay implementations sit behind a shared
  contract, so adding or swapping a payment provider doesn't touch checkout logic.

---

## Key Services

- **Catalog service** — realtime push of product/category updates to all connected kiosks over Socket.IO; no periodic polling.
- **Checkout service** — validates cart state, reserves stock, and issues a `merchantReference` before payment starts.
- **Payment reconciliation service** — the core of this project: listens for provider webhooks, matches them to the pending order, and resolves the payment race described below.
- **Device auth service** — provisions and rotates per-device JWTs so each kiosk authenticates independently.

---

## Payments — Webhook-Driven Confirmation

The payment flow is a three-phase handoff between kiosk, payment provider, and backend:

1. **Phase A** — the kiosk uploads the order; the backend assigns a `merchantReference` before payment starts.
2. **Phase B** — the kiosk hands off to the payment app (Softpay AppSwitch or Stripe) using that reference.
3. **Phase C** — the backend awaits *provider* confirmation: a race between a webhook event
   (`payment.success` / `payment.failed`) and a receipt-poll fallback, because the kiosk's own
   socket connection is unreliable while the payment app is foregrounded.

The backend's webhook handler is the canonical source of payment truth — never the on-device SDK
result. This kept the payment state machine correct even when the kiosk's local connectivity
dropped mid-transaction, which was the most common failure mode we saw in the field.

---

## Offline-First Order Sync

- Orders are accepted and persisted **before** any payment call — the customer's order is never
  lost to a network blip.
- A background retry queue with exponential backoff uploads orders opportunistically, so kiosks in
  low-connectivity environments still complete transactions correctly once connectivity returns.
- Payment confirmation tolerates the same connectivity gaps via the webhook/poll race above.

---

## Deployment

- Dockerized NestJS services behind Nginx, deployed to AWS (EC2/Lightsail).
- Environment-specific config for Stripe/Softpay credentials (sandbox vs. production) kept out of
  source control.
- CI pipeline runs lint, type-check and tests on every merge before deploy.

---

## Documentation

- [`README.md`](README.md) — full project index and other featured/side projects
- This document — backend architecture, payments design and deployment notes for Unlimit POS

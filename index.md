---
title: Muhammad Awais
layout: default
---

## Technical Team Lead · Full Stack Engineer (Node.js / NestJS / React / Laravel)

### Technical Team Lead with 6 years of full stack experience building and scaling production backend systems in Node.js, NestJS and TypeScript, backed by deep PHP/Laravel expertise. Currently leading a 4-engineer team at Software Alliance, owning backend architecture, database design and third-party integrations behind consumer apps serving 10,000+ active users at 99% uptime.

<a href="mailto:owaixchudhry@gmail.com"><img src="https://img.shields.io/badge/Email-Muhammad_Awais-38bdf8.svg?style=for-the-badge&logo=gmail&logoColor=white"></a>
&nbsp;&nbsp;&nbsp;<a href="https://www.linkedin.com/in/muhammad-awais-0892391b0" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-Muhammad_Awais-blue.svg?style=for-the-badge&logo=linkedin&logoColor=white"></a>
&nbsp;&nbsp;&nbsp;<a href="https://github.com/AwaiX728" target="_blank"><img src="https://img.shields.io/badge/GitHub-AwaiX728-181717.svg?style=for-the-badge&logo=github&logoColor=white"></a>

# Featured Projects

Each project below is a live production system. My role was leading the **backend** — the APIs,
real-time services, data models and third-party integrations that the web and mobile clients run on.

# Pisiffik – Retail Loyalty Backend at Scale

The backend behind Greenland's largest retail group's loyalty app (SPAR, Jysk, Ilva, Elgiganten and
more) — points, webshop, cart and digital receipts, serving 10,000+ active users at 99% uptime.

### My Contributions (Backend):

- Architected the points earning/redemption engine and webshop APIs consumed by the mobile app.
- Tuned MySQL schema, indexing and Redis caching to keep the catalog and points ledger responsive under load.
- Directed integration of push notifications and the digital receipts feature end-to-end.
- Owned production stability — triaged legacy bugs and hardened long-standing API weak points.

### Technologies: Node.js, NestJS, MySQL, Redis, REST APIs, Push Notifications

---

# Lemvigh Müller – Unmanned Smart Store Platform (Backend)

A fully autonomous, checkout-free shopping system for Denmark's largest technical wholesaler
(550,000+ products, 7.9B+ DKK annual turnover). Customers walk in, pick items off the shelf, and
walk out — camera detection and real-time backend sync handle the rest.

### My Contributions (Backend):

- Designed the WebSocket cart-sync service bridging camera-detection events to the customer's live cart.
- Integrated Criipto (Danish MitID) identity verification and OCR passport onboarding.
- Built the ICT door-access integration gating physical store entry.
- Owned the checkout/payment handoff to the web portal.

### Technologies: NestJS, WebSockets, Criipto/MitID, ICT Door Access, MySQL, REST APIs

---

# Unlimit Key & Smart Shop – Keyless Store Access (Backend)

Two production apps sharing one backend platform, letting users discover nearby shops and unlock
store doors digitally — no physical keys or cards. Actively used across Denmark.

### My Contributions (Backend):

- Built the KYC service integrating Criipto/MitID and CVR (Danish company registry) verification.
- Engineered the ICT door-opening integration and per-device authentication.
- Delivered the deep-link auth handoff (Chrome Custom Tabs / AppAuth) and phone/email verification services.
- Kept both apps on a single shared backend to cut integration overhead.

### Technologies: NestJS, Criipto/MitID, CVR Verification, ICT Door Access, JWT, REST APIs

---

# Unlimit POS – Self-Service Kiosk Payments Backend

Backend and payments architecture behind a self-service Android POS kiosk: customers browse the
catalog, build a cart, and pay contactlessly via Stripe/Softpay Tap-to-Pay, backed by an
offline-first order pipeline. See [`PROJECT_OVERVIEW.md`](PROJECT_OVERVIEW.md) for the full write-up.

### My Contributions (Backend):

- Designed the webhook-driven payment-confirmation service reconciling Stripe/Softpay against the order ledger.
- Built the offline-tolerant order-upload API consumed by the kiosk's background sync queue.
- Delivered realtime catalog push over Socket.IO and per-device JWT provisioning.
- Established the reusable payment-integration pattern later adopted across other projects.

### Technologies: NestJS, Stripe, Softpay Tap-to-Pay, Socket.IO, MySQL, Docker

---

# Uptivity Suite – Attendance Rota, Checkii & Pyrocell

A suite of multi-tenant SaaS products delivered at Redpyrex: **Attendance Rota** (HR attendance,
scheduling and hourly-pay calculation), **Checkii** (a dynamic form/workflow builder for project
tasks), and **Pyrocell** (a site-inspection app and backend for a client's fire-extinguisher
compliance checks).

### My Contributions:

- Built Attendance Rota's scheduling engine and hourly/overtime pay-calculation logic.
- Built Checkii's dynamic form/workflow engine for arbitrary task and project structures.
- Architected Pyrocell's inspection backend: site records, media uploads and compliance logs.
- Standardized a shared multi-tenant Laravel backend pattern reused across all three products.

### Technologies: PHP, Laravel, MySQL, REST APIs, Multi-Tenant SaaS

---

# TODO – Lightweight Project Delivery Tracker

A scaled-down Jira-style platform built at Redpyrex for tracking releases, tasks, media
attachments and activity logs across concurrent client projects.

### Technologies: Laravel, Vue.js, MySQL

---

# Grange eCommerce & Multi-Vendor Platforms

Bespoke multi-vendor e-commerce solutions built at Redpyrex, handling a high volume of transactions
and orders per month.

### My Contributions:

- Vendor onboarding and order/payment orchestration.
- Admin dashboards for multi-vendor catalog and order management.

### Technologies: PHP, Laravel, MySQL, REST APIs

---

# Members One – CRM + WooCommerce Subscription Module

A subscription module built at Pluginfy connecting a CRM (HubSpot) with WooCommerce for store,
product and order management.

### My Contributions:

- Built the CRM ↔ WooCommerce integration layer with two-way sync and retries.
- Implemented product, order and customer sync flows via the WooCommerce REST API.

### Technologies: PHP, HubSpot, WooCommerce API, MySQL

---

# Payrex – Shopify Payment Gateway Integration

Built the Payrex ↔ Shopify integration end-to-end — payment callbacks, webhooks and transaction
reconciliation across merchant stores — alongside delivery of Misterbrix client projects.

### Technologies: PHP, Shopify API, Webhooks

---

# Dotlogics & PeoplePantry (Topdot)

Full end-to-end delivery of a corporate website (Dotlogics) and an e-commerce platform
(PeoplePantry), from infrastructure setup through feature delivery and performance optimization.

### Technologies: Laravel, Livewire, Vue.js, MySQL

---

# Community & Management Apps – Beheard, Weallbeam, Justchill

Community platforms and management-system modules (accounting, exams, profile management) built at
Redpyrex, exposing REST APIs consumed by companion mobile apps.

### Technologies: Laravel, CodeIgniter, MySQL, REST APIs

---

## Technologies & Tools

- **Backend**: Node.js, NestJS, TypeScript, PHP, Laravel, CodeIgniter, Symfony, Yii2, REST APIs, Microservices
- **Frontend**: React, Next.js, Vue.js, Nuxt, Angular, Livewire, Alpine.js, Tailwind CSS, Bootstrap 5
- **Databases**: MySQL, PostgreSQL — schema design, query optimization, zero-downtime migrations
- **Cloud & DevOps**: AWS (EC2, S3, Lightsail), Docker, Docker Compose, Linux, Nginx, Apache, Git, CI/CD
- **Integrations**: Stripe, Criipto/MitID, CVR Verification, ICT Door Access, Softpay, Shopify, WooCommerce, HubSpot
- **Leadership & Process**: Team leadership, code review standards, technical architecture, delivery ownership, mentoring

---

## Currently Exploring

- Kubernetes
- Event-driven architecture (Kafka / RabbitMQ)
- GraphQL

---

## Thanks for visiting my profile!

Feel free to explore my projects or get in touch via email or LinkedIn. I'm always open to
discussing collaboration, code, or new opportunities.

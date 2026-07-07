# awais.github.io
awais.github.io

## Technical Team Lead · Full Stack Engineer (Node.js / NestJS / React / Laravel)

### Technical Team Lead with 6 years of full stack experience building and scaling production web applications with Node.js, NestJS, TypeScript and React/Next.js, backed by deep PHP/Laravel expertise. Currently leading a 4-engineer team delivering high-availability systems serving 10,000+ active users. Strong record in performance engineering, API architecture, and third-party integrations (payments, identity verification, access control).

<a href="mailto:owaixchudhry@gmail.com"><img src="https://img.shields.io/badge/Email-Muhammad_Awais-38bdf8.svg?style=for-the-badge&logo=gmail&logoColor=white"></a>
&nbsp;&nbsp;&nbsp;<a href="https://www.linkedin.com/in/muhammad-awais-0892391b0" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-Muhammad_Awais-blue.svg?style=for-the-badge&logo=linkedin&logoColor=white"></a>
&nbsp;&nbsp;&nbsp;<a href="https://github.com/AwaiX728" target="_blank"><img src="https://img.shields.io/badge/GitHub-AwaiX728-181717.svg?style=for-the-badge&logo=github&logoColor=white"></a>

# Featured Projects

Each project below reflects backend architecture, integration work and delivery I directly owned
or led as Technical Team Lead.

# Pisiffik – Retail Loyalty Backend at Scale

Backend platform behind Pisiffik's official mobile app, digitizing the loyalty program for
Greenland's largest retail group. The backend powers point earning/redemption, the webshop
catalog, cart, and digital receipts for **10,000+ active users** at **99% uptime**.

<a href='https://play.google.com/store/apps/details?id=com.sa.pisiffik&hl=en'><img alt='Get it on Google Play' src='https://play.google.com/intl/en_us/badges/images/generic/en_badge_web_generic.png' height='60px'/></a>

### My Contributions:

- Architected the points earning/redemption engine and webshop APIs consumed by the mobile app.
- Tuned MySQL schema, indexing and Redis caching to keep the catalog and points ledger responsive under load.
- Directed integration of push notifications and the digital receipts feature end-to-end.
- Owned production stability — triaged legacy bugs and hardened long-standing API weak points.

### Technologies: Node.js, NestJS, MySQL, Redis, REST APIs, Push Notifications

Pisiffik is Greenland's largest retail group, offering a wide range of products and services
through its various brands (SPAR, Jysk, Ilva, Elgiganten and more).

---

# Lemvigh Müller – Unmanned Smart Store Platform

Backend and integration architecture for a fully autonomous shopping experience — walk in, pick up
what you need, walk out, no lines, no checkout — for Denmark's largest technical wholesaler.

> **Lemvigh-Müller** is Denmark's largest wholesaler of steel and technical installations, with
> over 550,000 products and an annual turnover of 7.9+ billion DKK.

<a href="https://play.google.com/store/apps/details?id=com.lemvigh.muller&pcampaignid=web_share"><img alt="Get it on Google Play" src="https://play.google.com/intl/en_us/badges/images/generic/en_badge_web_generic.png" height="60px"/></a>

### Features:

- **Real-time cart sync** — items are added to the cart automatically as customers pick them off the shelf, driven by camera detection and a WebSocket gateway.
- **Identity verification** — Danish customers authenticate via **Criipto (MitID)**; others onboard via OCR passport scanning.
- **Secure entry** — an **ICT door-access** integration gates physical store entry.
- **Checkout via portal** — customers complete payment through a connected web portal after shopping.

### My Contributions:

- Designed the WebSocket cart-sync service bridging camera-detection events to the customer's live cart.
- Integrated Criipto (MitID) identity verification and OCR passport onboarding.
- Built the ICT door-access integration gating physical store entry.
- Owned the checkout/payment handoff to the web portal.

### Technologies: NestJS, WebSockets, Criipto/MitID, ICT Door Access, MySQL, REST APIs

---

# Unlimit Key & Smart Shop – Keyless Store Access

Two production apps sharing one backend platform, letting users discover nearby shops and unlock
store doors digitally — no physical keys or cards. Actively used across Denmark.

<a href="https://play.google.com/store/apps/details?id=com.unlimit.unlimit.key&hl=en"><img alt="Get it on Google Play" src="https://play.google.com/intl/en_us/badges/images/generic/en_badge_web_generic.png" height="60px"/></a>
&nbsp;&nbsp;<a href="https://play.google.com/store/apps/details?id=com.unlimit.near.key&hl=en"><img alt="Get it on Google Play" src="https://play.google.com/intl/en_us/badges/images/generic/en_badge_web_generic.png" height="60px"/></a>

### Features:

- **KYC** — Danish users verify via **Criipto/MitID** and **CVR** (Danish company registry) checks; others via OCR passport scanning.
- **Digital door access** — an ICT integration unlocks store doors without physical keys/cards.
- **Deep-linked auth** — Chrome Custom Tabs / AppAuth handoff between app and auth provider.
- **Multilingual, biometric login** support.

### My Contributions:

- Built the KYC service integrating Criipto/MitID and CVR verification.
- Engineered the ICT door-opening integration and per-device authentication.
- Delivered the deep-link auth handoff (Chrome Custom Tabs / AppAuth) and phone/email verification services.
- Kept both apps on a single shared backend to cut integration overhead.

### Technologies: NestJS, Criipto/MitID, CVR Verification, ICT Door Access, JWT, REST APIs

---

# Unlimit POS – Self-Service Kiosk Payments Backend

Backend and payments architecture behind a self-service Android POS kiosk (Zebra KC50 hardware):
customers browse the catalog, build a cart, and pay contactlessly via **Stripe/Softpay Tap-to-Pay**,
backed by an **offline-first order pipeline** so the customer never waits on the network.

### My Contributions:

- Designed the webhook-driven payment-confirmation service reconciling Stripe/Softpay against the order ledger.
- Built the offline-tolerant order-upload API consumed by the kiosk's background sync queue.
- Delivered realtime catalog push over Socket.IO and per-device JWT provisioning.
- Established the reusable payment-integration pattern later adopted across other projects.

See [`PROJECT_OVERVIEW.md`](PROJECT_OVERVIEW.md) for the full backend architecture write-up.

### Technologies: NestJS, Stripe, Softpay Tap-to-Pay, Socket.IO, MySQL, Docker

---

# Uptivity Suite – Attendance Rota, Checkii & Pyrocell

A suite of multi-tenant SaaS products delivered at Redpyrex under the Uptivity brand:

- **Attendance Rota** — HR attendance, scheduling and hourly-pay calculation.
- **Checkii** — a dynamic form and workflow builder for arbitrary project tasks.
- **Pyrocell** — a site-inspection app and backend built for a client's fire-extinguisher compliance checks.

### My Contributions:

- Built Attendance Rota's scheduling engine and hourly/overtime pay-calculation logic.
- Built Checkii's dynamic form/workflow engine for arbitrary task and project structures.
- Architected Pyrocell's inspection backend: site records, media uploads and compliance logs.
- Standardized a shared multi-tenant Laravel backend pattern reused across all three products.

### Technologies: PHP, Laravel, MySQL, REST APIs, Multi-Tenant SaaS

---

# TODO – Lightweight Project Delivery Tracker

A scaled-down Jira-style platform built at Redpyrex for tracking releases, tasks, media
attachments and activity logs across concurrent client projects — used internally to manage delivery.

### Features:

- Release and task boards with status workflows across multiple projects.
- Media attachment and activity-log timeline per task.
- Role-based access for engineers, leads and clients.

### Technologies: Laravel, Vue.js, MySQL

---

# More Projects

### Dotlogics — Corporate Website (Topdot)
Full end-to-end website build and hosting setup, from infrastructure through feature delivery.
**Technologies:** Laravel, Vue.js, MySQL

### PeoplePantry — E-commerce Platform (Topdot)
Production e-commerce solution built and maintained end-to-end, with caching and load-time optimization.
**Technologies:** Laravel, Livewire, MySQL

### Grange eCommerce & Multi-Vendor Platforms (Redpyrex)
Bespoke multi-vendor e-commerce solutions handling a high volume of transactions and orders per month.
**Technologies:** Laravel, MySQL, REST APIs

### Members One — CRM + WooCommerce Subscriptions (Pluginfy)
Subscription module connecting a CRM (HubSpot) to WooCommerce for store, product and order management.
**Technologies:** WooCommerce, HubSpot, PHP

### Payrex — Shopify Payment Gateway (Pluginfy)
Integrated the Payrex payment gateway into Shopify stores, alongside delivery of Misterbrix client projects.
**Technologies:** Shopify, PHP, Payment Gateways

### Community & Management Apps — Beheard, Weallbeam, Justchill (Redpyrex)
Community platforms and management-system modules (accounting, exams, profile management) exposing
REST APIs consumed by companion mobile apps.
**Technologies:** Laravel, CodeIgniter, MySQL, REST APIs

---

# Skills & Tools

- **Backend:** Node.js, NestJS, TypeScript, PHP (Laravel, CodeIgniter, Symfony, Yii2), REST APIs, Microservices
- **Frontend:** React, Next.js, Vue.js, Nuxt, Angular, Livewire, Alpine.js, Tailwind CSS, Bootstrap 5
- **Databases:** MySQL, PostgreSQL — schema design, query optimization, zero-downtime migrations
- **Cloud & DevOps:** AWS (EC2, S3, Lightsail), Docker & Docker Compose, Linux, Nginx, Apache, Git, CI/CD
- **Integrations:** Stripe, Criipto/MitID, CVR Verification, ICT Door Access, Softpay, Shopify, WooCommerce, HubSpot
- **Leadership & Process:** Team leadership, code review standards, technical architecture, delivery ownership, mentoring

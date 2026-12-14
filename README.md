<div align="center">

<img src="./assets/banner.svg" alt="Sopia Alfred — Senior Backend Engineer · Engineering Lead · Fintech & Distributed Systems" width="100%" />

### Senior Backend Engineer&nbsp; ·&nbsp; Engineering Lead&nbsp; ·&nbsp; Fintech &amp; Distributed Systems

</div>

I build and lead the backend systems behind banking, payments and compliance products — the kind that must stay correct when requests duplicate, time out, arrive at once or fail half-way. Over **8+ years** I've worked across core banking integrations, cross-border payments, KYC and identity, and high-throughput asynchronous processing, for organisations including **Woolworths Financial Services**, **Zepz (Sendwave / WorldRemit)**, **Safaricom** and **Equity Group**. I care about reliable contracts, recoverable systems, and evidence over assertion — and I enjoy taking a product from first architecture decision through to something real users depend on in production.

Based in Nairobi, Kenya. Working across **Go**, **Kotlin**, **Java / Spring**, **Python**, **PostgreSQL** and **Google Cloud / AWS**.

---

## Featured Work

### 🛡️ &nbsp;Wazi — Privacy-First Caller ID &amp; Phone Protection
*Founder &amp; sole engineer · live on Google Play · source private*

A caller-identification and phone-protection platform: it identifies unknown callers, screens and categorises SMS, filters spam and scam threats, and manages calls — working offline, on-device. I own it end to end, from the Android client through to the backend and cloud infrastructure.

**Stack** — Kotlin · Jetpack Compose · Go · PostgreSQL · Google Cloud (Cloud Run)
**Scope** — Android app, Go API, server-driven feature flags, release engineering, analytics and on-device testing
**In production** — real-time caller identification and SMS screening, working offline on-device, backed by a Go service on Google Cloud Run with server-driven feature flags and automated releases
➜ **[Get it on Google Play](https://play.google.com/store/apps/details?id=com.wazi.app)** &nbsp;·&nbsp; **[waziapp.co.ke](https://waziapp.co.ke)**

<p align="center">
  <img src="./assets/wazi/caller-id.png" alt="Wazi identifying a verified business caller" width="200" />
  &nbsp;
  <img src="./assets/wazi/spam-block.png" alt="Wazi blocking a spam / scam call" width="200" />
  &nbsp;
  <img src="./assets/wazi/active-call.png" alt="Wazi active-call screen" width="200" />
  &nbsp;
  <img src="./assets/wazi/focus-shield.png" alt="Wazi Focus Shield SMS rules" width="200" />
</p>
<p align="center"><sub>Verified business caller ID&nbsp; ·&nbsp; spam &amp; scam blocking&nbsp; ·&nbsp; call management&nbsp; ·&nbsp; Focus Shield SMS rules</sub></p>

> The app and website are public; the source is private. Happy to walk through the architecture on request.

### 🏦 &nbsp;Fineract ↔ ERP Integration Service
*Open source · Python &amp; Java*

A reliable integration between **Apache Fineract** (core banking) and an ERP's general ledger, built around the failure cases that actually break financial systems. A single integration service enforces **idempotency**, runs each operation through an explicit **state machine**, and adds **background recovery** and **reconciliation** so the books stay balanced even when requests are duplicated, time out, race each other, or fail mid-way. Includes a patch to Fineract giving GL accounts ERP-owned external ids (idempotent creates, `409` on genuine conflicts, correct under concurrency) and a full suite of fault-injection simulations as evidence.

**Stack** — Python / FastAPI · Java (Apache Fineract 1.15.0) · PostgreSQL · Docker Compose
**Demonstrates** — idempotency &amp; exactly-once effects · state-machine orchestration · reconciliation · recovery sweeps · concurrency correctness
➜ **[github.com/asopiah/fineract-erp-integration](https://github.com/asopiah/fineract-erp-integration)**

### 🌐 &nbsp;Full-Stack GraphQL Service &amp; Client
*Open source · Spring Boot 3 + Angular 16*

A full-stack application exposing a **GraphQL** API over Spring Boot 3 with an Angular 16 client, wired together and runnable end-to-end via Docker Compose. Tested with JUnit 5, Mockito and WireMock for isolated, repeatable service tests.

**Stack** — Java 17 · Spring Boot 3 · GraphQL · Angular 16 · Docker · JUnit 5 / Mockito / WireMock
➜ Backend **[starwars-graphql-service](https://github.com/asopiah/starwars-graphql-service)** &nbsp;·&nbsp; Orchestration **[sov-tech-assignment](https://github.com/asopiah/sov-tech-assignment)** &nbsp;·&nbsp; Client **[starwars-service-client](https://github.com/asopiah/starwars-service-client)**

### 💳 &nbsp;Equity Bank Eazzy API Integration
*Open source · PHP*

A clean reference integration against **Equity Bank's Eazzy API** — merchant-to-account transfers (Equity and other banks) and airtime purchase across mobile networks — showing OAuth token handling and the payment-call flow in plain PHP that's easy to port into any framework.

**Stack** — PHP · OAuth2 · Equity Eazzy API
➜ **[github.com/asopiah/Equity_Bank_Eazzy_API](https://github.com/asopiah/Equity_Bank_Eazzy_API)**

---

## Professional Experience

> **A note on what's linkable:** most systems I've contributed to are proprietary. Where I can, I link the **live product** I helped build — but I don't own or have access to its source code. The sections below describe my contributions as experience, not as public code.

### Woolworths Financial Services — via YoYo Group
**Backend engineering · financial services &amp; banking integrations**
- Built payment and banking integrations, including work on **Stitch Payment Service** (intended to replace PayU) and a **Secure &amp; Transact** banking service integrating the Woolworths application with **Absa's core banking platform**.
- Contributed to a **cloud-native loyalty platform** and to **AWS infrastructure and regional migration** work.
- Focused on **production reliability** — observability, logging, and troubleshooting live systems.

### Zepz — Sendwave / WorldRemit
**Backend engineering · cross-border payments &amp; compliance**
- Worked on **multi-tenant compliance platforms** and **KYC integrations** with providers such as **Trulioo** and **Onfido**.
- Built **payment processing and funding integrations**, and improvements to **recipient payments**.
- Contributed to **regulatory reporting** and cloud-based **microservices**.

### Safaricom
**Digital platforms · onboarding, identity &amp; asynchronous processing**
- Contributed to **electronic KYC (eKYC)** and identity-verification flows running in production — covering both customer KYC capture and dealer KYC onboarding.
- Worked on digital platforms covering **customer onboarding**, **identity verification** and **KYC**, with **Kafka-based asynchronous processing**.
- Improved **bulk subscriber registration processing** — approximately **30% better processing efficiency** and **~70% higher throughput**.

### Equity Group / Finserve Africa
**Digital banking &amp; financial services**
- Built backend services and integrations across **digital banking and financial-services** systems.

---

## Technical Expertise

| Area | Technologies |
| --- | --- |
| **Languages** | Kotlin · Java · Python · PHP · TypeScript · Dart · Shell · Go |
| **Backend &amp; APIs** | Spring Boot · Spring Cloud · FastAPI · GraphQL · REST · OAuth2 / JWT · Hibernate / JPA · Laravel · Angular |
| **Data &amp; Messaging** | PostgreSQL · MySQL · Redis · H2 · Apache Kafka |
| **Mobile** | Android · Jetpack Compose · Flutter |
| **Cloud &amp; Infra** | Google Cloud (Cloud Run) · AWS · Docker &amp; Compose · GitHub Actions / CI-CD |
| **Platforms &amp; Domains** | Apache Fineract (core banking) · Payments · KYC / eKYC &amp; identity · Compliance &amp; regulatory reporting · Caller ID / telephony |
| **Practices &amp; Testing** | Idempotency &amp; recovery · Reconciliation · Observability · Async / event-driven design · JUnit · Mockito · WireMock |

➜ For the full technology breakdown and detailed project history, see my **[résumé / CV](https://drive.google.com/file/d/1is7ryRFzdIIayyqj0sen5enj-5ovq7zU/view?usp=drive_link)**.

---

## Architecture &amp; Engineering Principles

A few things I hold to, and that the work above reflects:

- **Correctness under failure is the feature.** Duplicates, timeouts, races and half-completed work are the normal case in payments — so idempotency, explicit state and background recovery go in from the start, not after an incident.
- **Contracts are additive and evidenced.** Never repurpose a field; add one. Ship the backend first so clients tolerate what they don't yet understand. Record the contract change alongside the work.
- **Reconcile, don't assume.** Independent systems drift; a reconciliation pass that proves the books agree beats trusting that every call succeeded.
- **Evidence over assertion.** Claims are backed by inspected source, config, tests or captured runs — not by confidence.
- **Lead by lowering risk.** Good architecture decisions make the next change safer and the system easier to reason about for the whole team.

---

## Let's talk

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-asopiah-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/asopiah)
<!-- LinkedIn: add your profile URL here when ready, e.g.
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/YOUR-HANDLE)
-->

**Open to Engineering Lead &amp; senior backend roles.**

</div>

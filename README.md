<div align="center">

<img src="./assets/banner.svg" alt="Alfred Sopia — Senior Backend Engineer · Engineering Lead · Fintech & Distributed Systems" width="100%" />

</div>

```go
package main

// whoami — in the language I reach for most.
type Engineer struct {
	Name    string
	Role    string
	Based   string
	Years   int
	Domains []string
	Values  []string
}

func main() {
	me := Engineer{
		Name:    "Alfred Sopia",
		Role:    "Senior Backend Engineer · Engineering Lead",
		Based:   "Nairobi, Kenya",
		Years:   8,
		Domains: []string{"fintech", "payments", "banking", "compliance", "identity"},
		Values:  []string{"correct under failure", "additive contracts", "evidence over assertion"},
	}

	build(me) // from the first architecture decision through to production
}
```

I build and lead the backend systems behind banking, payments and compliance products — the kind that must stay correct when requests duplicate, time out, arrive at once or fail half-way. Over **8+ years** I've worked across core banking integrations, cross-border payments, KYC and identity, and high-throughput asynchronous processing, for organisations including **Woolworths Financial Services**, **Zepz (Sendwave / WorldRemit)**, **Safaricom** and **Equity Group** — and I ship my own product, **Wazi**, to real users on Google Play.

What I care about: reliable contracts, recoverable systems, and evidence over assertion — and taking a product from the first architecture decision all the way to something people depend on in production.

<div align="center">

**Go · Kotlin · Java / Spring · Python · PostgreSQL** &nbsp;·&nbsp; Nairobi, Kenya 🇰🇪

</div>

---

## 🚀 Featured Work

### 🛡️ &nbsp;Wazi — Privacy-First Caller ID &amp; Phone Protection
*Founder &amp; sole engineer · live on Google Play · source private*

Wazi tells you who's calling before you pick up, keeps spam and scam calls and texts out of your day, and turns a noisy SMS inbox into something readable — all working offline, on the phone itself. It identifies callers, **brands and categorises business SMS**, keeps an **identified call log**, filters spam and scams, and manages calls. I built and run the whole product end to end: the Android app, the Go backend, the release pipeline, and the analytics behind it.

<p align="center">
  <img src="./assets/wazi/caller-id.png" alt="Wazi identifying a verified business caller" width="155" />
  &nbsp;
  <img src="./assets/wazi/call-log.png" alt="Wazi identified call log with spam filtered" width="155" />
  &nbsp;
  <img src="./assets/wazi/sms.png" alt="Wazi categorised SMS inbox with identified business senders" width="155" />
  &nbsp;
  <img src="./assets/wazi/spam-block.png" alt="Wazi blocking a spam / scam call" width="155" />
  &nbsp;
  <img src="./assets/wazi/focus-shield.png" alt="Wazi Focus Shield SMS rules" width="155" />
</p>

<p align="center"><sub>Verified caller ID&nbsp;&nbsp;·&nbsp;&nbsp;identified call log&nbsp;&nbsp;·&nbsp;&nbsp;branded &amp; sorted business SMS&nbsp;&nbsp;·&nbsp;&nbsp;spam &amp; scam blocking&nbsp;&nbsp;·&nbsp;&nbsp;Focus Shield</sub></p>

**Built with** &nbsp;Kotlin · Jetpack Compose · Go · PostgreSQL

➜ &nbsp;**[Get it on Google Play](https://play.google.com/store/apps/details?id=com.wazi.app)** &nbsp;·&nbsp; **[waziapp.co.ke](https://waziapp.co.ke)**

> The app and website are public; the source is private — happy to walk through the architecture on request.

### 🏦 &nbsp;Fineract ↔ ERP Integration Service
*Open source · Python &amp; Java*

A reliable integration between **Apache Fineract** (core banking) and an ERP's general ledger, built around the failure cases that actually break financial systems. A single integration service enforces **idempotency**, runs each operation through an explicit **state machine**, and adds **background recovery** and **reconciliation** so the books stay balanced even when requests are duplicated, time out, race each other, or fail mid-way. It ships with a patch to Fineract giving GL accounts ERP-owned external ids (idempotent creates, `409` on genuine conflicts, correct under concurrency) and a full suite of fault-injection simulations as evidence.

**Built with** &nbsp;Python / FastAPI · Java (Apache Fineract 1.15.0) · PostgreSQL · Docker Compose

➜ &nbsp;**[github.com/asopiah/fineract-erp-integration](https://github.com/asopiah/fineract-erp-integration)**

### 🌐 &nbsp;Full-Stack GraphQL Service &amp; Client
*Open source · Spring Boot 3 + Angular 16*

A full-stack application exposing a **GraphQL** API over Spring Boot 3 with an Angular 16 client, wired together and runnable end-to-end via Docker Compose. Tested with JUnit 5, Mockito and WireMock for isolated, repeatable service tests.

**Built with** &nbsp;Java 17 · Spring Boot 3 · GraphQL · Angular 16 · Docker · JUnit 5 / Mockito / WireMock

➜ &nbsp;Backend **[starwars-graphql-service](https://github.com/asopiah/starwars-graphql-service)** &nbsp;·&nbsp; Orchestration **[sov-tech-assignment](https://github.com/asopiah/sov-tech-assignment)** &nbsp;·&nbsp; Client **[starwars-service-client](https://github.com/asopiah/starwars-service-client)**

### 💳 &nbsp;Equity Bank Eazzy API Integration
*Open source · PHP*

A clean reference integration against **Equity Bank's Eazzy API** — merchant-to-account transfers (Equity and other banks) and airtime purchase across mobile networks — showing OAuth token handling and the payment-call flow in plain PHP that's easy to port into any framework.

**Built with** &nbsp;PHP · OAuth2 · Equity Eazzy API

➜ &nbsp;**[github.com/asopiah/Equity_Bank_Eazzy_API](https://github.com/asopiah/Equity_Bank_Eazzy_API)**

---

## 💼 Professional Experience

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

## 🧰 Technical Expertise

| Area | Technologies |
| --- | --- |
| **Languages** | Kotlin · Java · Python · PHP · TypeScript · Dart · Shell · Go |
| **Backend &amp; APIs** | Spring Boot · Spring Cloud · FastAPI · GraphQL · REST · OAuth2 / JWT · Hibernate / JPA · Laravel · Angular |
| **Data &amp; Messaging** | PostgreSQL · MySQL · Redis · H2 · Apache Kafka |
| **Mobile** | Android · Jetpack Compose · Flutter |
| **Cloud &amp; Infra** | Google Cloud · AWS · Docker &amp; Compose · GitHub Actions / CI-CD |
| **Platforms &amp; Domains** | Apache Fineract (core banking) · Payments · KYC / eKYC &amp; identity · Compliance &amp; regulatory reporting · Caller ID / telephony |
| **Practices &amp; Testing** | Idempotency &amp; recovery · Reconciliation · Observability · Async / event-driven design · JUnit · Mockito · WireMock |

---

## 🧭 Architecture &amp; Engineering Principles

A few things I hold to, and that the work above reflects:

- **Correctness under failure is the feature.** Duplicates, timeouts, races and half-completed work are the normal case in payments — so idempotency, explicit state and background recovery go in from the start, not after an incident.
- **Contracts are additive and evidenced.** Never repurpose a field; add one. Ship the backend first so clients tolerate what they don't yet understand. Record the contract change alongside the work.
- **Reconcile, don't assume.** Independent systems drift; a reconciliation pass that proves the books agree beats trusting that every call succeeded.
- **Evidence over assertion.** Claims are backed by inspected source, config, tests or captured runs — not by confidence.
- **Lead by lowering risk.** Good architecture decisions make the next change safer and the system easier to reason about for the whole team.

---

<div align="center">

## 📬 Let's talk

I'm open to **Engineering Lead** &amp; **senior backend** roles.

[![GitHub](https://img.shields.io/badge/GitHub-asopiah-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/asopiah)
<!-- LinkedIn: drop your profile URL in when ready, e.g.
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/YOUR-HANDLE)
-->

<sub>Built with Go, Kotlin and a bias for systems that stay correct when things fail.</sub>

</div>

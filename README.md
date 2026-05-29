# Ki8.io

<div align="center">
# 🔐 Ki8.io — The Machine-Code Trust Layer
 
**Cryptographically-secured QR infrastructure for real-time asset tracking, anti-counterfeiting, and geo-location intelligence at industrial scale.**
 
[![Live Product](https://img.shields.io/badge/Live_Product-ki8.io-7c6cf5?style=for-the-badge&logo=vercel&logoColor=white)](https://web-one-kappa-82.vercel.app/)
[![Status](https://img.shields.io/badge/Status-MVP_Live-4af0c8?style=for-the-badge)](https://web-one-kappa-82.vercel.app/)
[![PRD Version](https://img.shields.io/badge/PRD-v1.0-f5a623?style=for-the-badge)](https://web-one-kappa-82.vercel.app/)
[![Type](https://img.shields.io/badge/Type-B2B_SaaS-ff6b6b?style=for-the-badge)](https://web-one-kappa-82.vercel.app/)
 
</div>
---
 
## 📋 Table of Contents
 
- [Problem Statement](#-problem-statement)
- [User Personas](#-user-personas)
- [Solution Overview](#-solution-overview)
- [Feature Requirements](#-feature-requirements)
- [System Architecture](#-system-architecture)
- [UI Screens](#-ui-screens)
- [Tech Stack](#-tech-stack)
- [Product Roadmap](#-product-roadmap)
- [Success Metrics](#-success-metrics)
---
 
## 🚨 Problem Statement
 
Standard QR codes and existing supply chain tools fail on three critical dimensions:
 
| Pain Point | Description |
|---|---|
| **No Cryptographic Trust** | Standard QR codes are trivially cloneable — any bad actor can photograph and replicate them with zero provenance. The market lacks a low-friction standard for verifiable physical identity. |
| **Supply Chain Blindness** | Teams operate blind after goods leave the factory floor. Scan events are siloed across carriers, warehouses, and retailers with no unified, real-time asset intelligence layer. |
| **Enterprise Lock-out** | Existing solutions (Digimarc, Systech) are prohibitively expensive for mid-market manufacturers, requiring months-long integrations and leaving a massive underserved segment. |
 
### Market Context
 
```
$4.5T   →  Global counterfeit goods market annually
 2.5B   →  QR code scans per day worldwide
  68%   →  Supply chain leaders who cite traceability as top priority
$0.03   →  Ki8.io target cost per verified scan event
```
 
---
 
## 👥 User Personas
 
### 🟣 Sarah Chen — Supply Chain Director, Pharma
> *"I manage 12 distribution nodes across 4 countries and need real-time compliance visibility."*
 
- **Pain:** No real-time scan visibility, manual compliance reporting, FDA track-and-trace pressure
- **Needs:** Live scan dashboard, automated audit logs, geo-intelligence per shipment
---
 
### 🩵 Marcus Reyes — CTO, Luxury Goods Brand
> *"Rampant grey-market fakes are eroding our brand equity. We need unforgeable product identity."*
 
- **Pain:** Rampant grey-market counterfeits, no tamper evidence on packaging
- **Needs:** Crypto-signed codes, consumer-facing authenticity verification flow
---
 
### 🟡 Anika Kumar — Ops Engineer, 3PL Logistics
> *"I integrate scanning hardware across 3 WMS systems. I need a reliable API that just works."*
 
- **Pain:** Complex API integrations, latency spikes disrupting warehouse pipelines
- **Needs:** Clean REST + webhook API, p95 latency SLA under 150ms, batch code issuance
---
 
## 💡 Solution Overview
 
Ki8.io is a **multi-tenant SaaS platform** that provides:
 
1. **Cryptographic QR Generation** — ECDSA P-256 signed codes that survive photocopy/clone attacks
2. **Real-Time Scan Ingestion** — Every scan captured with device, GPS, timestamp, and trust score
3. **Trust Intelligence Engine** — Anomaly detection for velocity attacks, geo-impossibility, and duplicates
4. **Partner API & Dashboard** — REST API + webhooks + analytics interface for B2B partners
5. **Consumer Verify Flow** — Lightweight mobile page showing provenance and authenticity on scan
---
 
## ⚙️ Feature Requirements
 
### P0 — Must Have (MVP)
 
| Feature | Description | Acceptance Criteria |
|---|---|---|
| **Cryptographic QR Generation** | ECDSA-signed codes with unique keypairs | Verifier confirms signature offline; codes survive screenshot/photocopy attacks |
| **Real-Time Geo Scan Events** | Capture device, GPS, timestamp per scan | p95 ingest latency < 200ms; WebSocket stream to dashboard |
| **Partner REST API** | Code generation, scan retrieval, asset CRUD | Batch up to 10K codes/request; HMAC-signed webhooks with retry logic |
 
### P1 — Should Have (Q2)
 
| Feature | Description | Acceptance Criteria |
|---|---|---|
| **Trust Score Engine** | Anomaly detection on scan patterns | Detect velocity attacks, geo-impossibility, duplicate codes; score 0–100 per asset |
| **Analytics Dashboard** | Charts, heatmaps, API metrics | Scan heatmap, time-series, trust distribution, CSV export; RBAC |
| **Consumer Verification Page** | Mobile-optimised authenticity page | No app install; provenance + scan history; loads < 800ms |
 
### P2 — Nice to Have (Q3+)
 
| Feature | Description |
|---|---|
| **Bulk Code Issuance** | CSV/ZIP export in PDF, PNG, SVG; DataMatrix + Code128 support |
| **Ops Command Centre** | Internal admin: partner onboarding, quota management, incident alerting |
 
---
 
## 🏗️ System Architecture
 
```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENTS                                  │
│  [Partner API]   [Web Dashboard]   [Consumer QR]   [Scanner HW] │
└──────────────────────────┬──────────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────────┐
│                      API GATEWAY                                 │
│         Auth · Rate Limiting · Routing · TLS Termination        │
└──────┬──────────────────┬───────────────────┬───────────────────┘
       │                  │                   │
┌──────▼──────┐  ┌────────▼────────┐  ┌───────▼───────┐   ┌──────────────────┐
│ QR Generator│  │ Scan Ingestion  │  │ Trust Engine  │   │  SIGNING SERVICE │
│             │  │                 │  │               │◄──│  (ECDSA / HSM)   │
│ Code issue  │  │ Event capture   │  │ Anomaly detect│   │  Air-gapped keys │
│ batch proc. │  │ geo enrichment  │  │ Score compute │   └──────────────────┘
└──────┬──────┘  └────────┬────────┘  └───────┬───────┘
       │                  │                   │
┌──────▼──────┐  ┌────────▼────────┐  ┌───────▼───────┐  ┌──────────────┐
│ PostgreSQL  │  │   ClickHouse    │  │     Redis     │  │  AWS S3/CDN  │
│Assets·Codes │  │  Scan Events   │  │ Cache·Rate lmt│  │ QR file store│
└─────────────┘  └─────────────────┘  └───────────────┘  └──────────────┘
```
 
**Key Design Decisions:**
- Signing Service is isolated — ECDSA keypairs managed separately, optionally HSM-backed
- ClickHouse for scan event OLAP — handles billions of events with sub-second query performance
- Redis for rate limiting at API Gateway — prevents abuse without hitting primary DB
---
 
## 🖥️ UI Screens
 
### Screen 1 — Landing Page
 
```
┌─────────────────────────────────────────────────────────┐
│  K ki8.io    Partner  Ops  Support        [Log in] [→]  │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  The Machine-Code                                       │
│  Trust Layer                                            │
│                                                         │
│  Cryptographically secure QR codes with                 │
│  real-time geo-tracking & anti-counterfeiting.          │
│                                                         │
│  [Access Dashboard]  [Learn More]                       │
│                                                         │
│  ┌───────────────┐ ┌───────────────┐ ┌───────────────┐ │
│  │ Asset Tracking│ │Anti-Counterfeit│ │Geo Intelligence│ │
│  │ Real-time     │ │ECDSA-signed   │ │Location+device│ │
│  │ supply chain  │ │codes that     │ │trust scores   │ │
│  │ visibility    │ │can't be cloned│ │per scan event │ │
│  └───────────────┘ └───────────────┘ └───────────────┘ │
└─────────────────────────────────────────────────────────┘
```
 
---
 
### Screen 2 — Partner Dashboard
 
```
┌─────────────────────────────────────────────────────────┐
│  Partner Dashboard                         [+ Generate] │
├──────────────┬──────────────────────────────────────────┤
│ 📊 Overview  │  2,400     18.3K      97.2      3        │
│ 🔳 QR Codes  │  Total     Scans      Trust     Alerts   │
│ 📡 Scan Evts │  Codes     Today      Score              │
│ 🛡 Trust     │                                          │
│ ⚙ API Keys  │  [Scan Volume Chart ████████████░░░░░]    │
│ 📦 Assets    │                                          │
│              │  Asset ID      Scans   Trust   Status    │
│              │  #K8-00412     1,204   98.1    ● Active  │
│              │  #K8-00387       887   74.3    ● Review  │
│              │  #K8-00291     2,019   41.0    ● Alert   │
└──────────────┴──────────────────────────────────────────┘
```
 
---
 
### Screen 3 — Consumer Scan Verification
 
```
┌─────────────────────────────┐
│   ✓  VERIFIED AUTHENTIC     │
│   Cryptographic signature   │
│   valid                     │
│                             │
│   ┌─────────────────────┐   │
│   │  ██ ░ ██  QR CODE   │   │
│   │  ██ ██ ░  PREVIEW   │   │
│   │  ░ ██ ██            │   │
│   └─────────────────────┘   │
│   Code ID: K8-00412-XMVP    │
│                             │
│  Product Provenance         │
│  Origin: Frankfurt, DE      │
│  Issued: 2026-01-15         │
│  Manufacturer: Verified ✓   │
│                             │
│  Scan Journey               │
│  DE → UK  ████████████ Jan18│
│  UK → IN  ████████░░░░ Feb03│
│  IN (Now) ████░░░░░░░░ Now  │
└─────────────────────────────┘
```
 
---
 
### Screen 4 — Ops Command Centre
 
```
┌─────────────────────────────────────────────────────────┐
│  Operations                [⚠ 2 Incidents] [+ Partner] │
├─────────────────────────┬───────────────────────────────┤
│  API Uptime             │  Partners                     │
│  99.94%                 │  48 active                    │
│  p50:  42ms  ██░░░░░░   │  12 onboarded this month     │
│  p95: 180ms  ████████░  │  3 pending review             │
├─────────────────────────┴───────────────────────────────┤
│  Trust Alerts                                           │
│  ⛔ Velocity anomaly — #K8-00291            2 min ago   │
│  ⚠️  Geo impossibility — #K8-00105          18 min ago  │
│  ✅ Resolved — #K8-00399                    2 hrs ago   │
└─────────────────────────────────────────────────────────┘
```
 
---
 
## 🛠️ Tech Stack
 
| Layer | Technology | Purpose |
|---|---|---|
| **Frontend** | Next.js 14 (App Router) | Web dashboard + consumer verify page |
| **Language** | TypeScript | Full-stack type safety |
| **Primary DB** | PostgreSQL + Prisma | Assets, codes, partner data |
| **Analytics DB** | ClickHouse | Scan event OLAP — billions of rows |
| **Cache** | Redis / Upstash | Rate limiting, session cache |
| **Cryptography** | Web Crypto API (ECDSA P-256) | Code signing + verification |
| **Deployment** | Vercel | Edge network, serverless functions |
| **File Storage** | AWS S3 + CloudFront | QR image assets + CDN delivery |
 
---
 
## 🗓️ Product Roadmap
 
### ✅ Phase 1 — Q1 2026 · Shipped
 
- [x] Cryptographic QR generation (ECDSA P-256)
- [x] REST API with API key authentication
- [x] Real-time scan event capture + geo-enrichment
- [x] Partner dashboard (overview + scan table)
- [x] Consumer verification landing page
### 🔄 Phase 2 — Q2 2026 · In Progress
 
- [ ] Trust score engine with anomaly detection
- [ ] Webhook delivery with HMAC verification + retry logic
- [ ] Bulk code issuance (batch 10K+ codes / request)
- [ ] Analytics dashboard — charts, heatmaps, CSV export
- [ ] Ops command centre + internal tooling
### 📋 Phase 3 — Q3 2026 · Planned
 
- [ ] DataMatrix + Code128 symbology support
- [ ] SSO / SAML for enterprise partners
- [ ] Multi-region event ingestion (EU, APAC, US)
- [ ] SDK libraries — Python, Node.js, Java
- [ ] SLA-backed paid plans + metered billing
---
 
## 📊 Success Metrics
 
### Adoption
| Metric | Target |
|---|---|
| Active partners (6 months) | ≥ 25 |
| Codes generated per month | ≥ 100,000 |
| Partner retention rate | ≥ 85% |
 
### Performance
| Metric | Target |
|---|---|
| API uptime SLA | 99.9% |
| Scan ingest latency (p95) | < 200ms |
| Consumer verify page load | < 800ms |
 
### Trust Quality
| Metric | Target |
|---|---|
| False positive rate | < 0.5% |
| Anomaly detection recall | ≥ 92% |
| Clone attack prevention | 100% |
 
### Business
| Metric | Target |
|---|---|
| MRR (6-month target) | $15,000 |
| Cost per scan event | < $0.03 |
| Partner NPS | ≥ 45 |
 
---
 
## 🔗 Links
 
| | |
|---|---|
| **Live Product** | [web-one-kappa-82.vercel.app](https://web-one-kappa-82.vercel.app/) |
| **Partner Portal** | [/partner](https://web-one-kappa-82.vercel.app/partner) |
| **Ops Centre** | [/ops](https://web-one-kappa-82.vercel.app/ops) |
| **API Docs** | [/api](https://web-one-kappa-82.vercel.app/api) |
 
---
 
<div align="center">
**Ki8.io** · PRD v1.0 · May 2026
 
*Built to give physical goods a verifiable, cryptographic identity layer.*
 
</div>

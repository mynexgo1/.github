<div align="center">

<img src="assets/linkedin-banner.jpg" alt="NEXGO - Logistics that move you forward" width="100%">

<br/>

# Ship smarter. Deliver faster. Grow bigger.

**One console to compare couriers, book shipments and settle COD, built for Indian e-commerce sellers.**

<a href="https://mynexgo.in"><img src="https://img.shields.io/badge/Website-mynexgo.in-3877fc?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"></a>
<a href="https://www.linkedin.com/company/mynexgo/"><img src="https://img.shields.io/badge/LinkedIn-NEXGO-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<img src="https://img.shields.io/badge/Made%20in-India-FF9933?style=for-the-badge" alt="Made in India">

<img src="https://img.shields.io/badge/Next.js-16-000?style=flat-square&logo=nextdotjs" alt="Next.js">
<img src="https://img.shields.io/badge/React-19-20232a?style=flat-square&logo=react" alt="React">
<img src="https://img.shields.io/badge/Fastify-API-000?style=flat-square&logo=fastify" alt="Fastify">
<img src="https://img.shields.io/badge/TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
<img src="https://img.shields.io/badge/Docker-2496ed?style=flat-square&logo=docker&logoColor=white" alt="Docker">

[Platform](#-the-platform) · [How it works](#-how-a-shipment-flows) · [Architecture](#-architecture) · [Repositories](#-repositories) · [Contribute](#-contributing) · [Contact](#-connect-with-us)

</div>

---

## 📦 The platform

<div align="center">
  <img src="assets/opengraph-image.png" alt="NEXGO platform overview" width="85%">
</div>

<br/>

| | Capability | What you get |
|---|---|---|
| 🚚 | **Multi-courier rate shopping** | Compare live rates across couriers and book the best fit in one click |
| 🧾 | **Orders and shipments** | Single and bulk order import, labels, manifests and tracking |
| 🔁 | **NDR and RTO management** | Act on failed deliveries and returns before they cost you |
| 💰 | **COD remittance** | Track cash-on-delivery collections through to payout |
| 👛 | **Wallet and invoices** | Prepaid wallet, clear billing and downloadable invoices |
| 🛡️ | **Admin console** | Seller onboarding and KYC, courier and rate-card control, audit trail |
| 🛍️ | **Shopify app** | Pull store orders straight into NEXGO |

<div align="center">
  <img src="assets/login-port.jpg" alt="Seller workspace" width="48%">
  <img src="assets/admin-login-hub.png" alt="Admin console" width="48%">
  <br/><sub>Seller workspace (left) and platform admin console (right)</sub>
</div>

## 🧭 How a shipment flows

```mermaid
flowchart LR
    A[🛍️ Order<br/>Shopify / bulk / manual] --> B[⚖️ Compare<br/>live courier rates]
    B --> C[📦 Book<br/>label and pickup]
    C --> D[📍 Track<br/>real-time status]
    D --> E{Delivered?}
    E -- Yes --> F[💵 COD remittance]
    E -- No --> G[🔁 NDR / RTO workflow]
    G --> D
```

## 🏗️ Architecture

```mermaid
flowchart TB
    subgraph Client
      S[Seller workspace]
      AD[Admin workspace]
    end
    subgraph Platform
      W[Next.js web app]
      API[Fastify API]
      JOB[Job worker]
    end
    DB[(PostgreSQL)]
    subgraph Couriers
      AG[Courier aggregators<br/>Shiprocket · Lorrigo]
    end
    S --> W
    AD --> W
    W --> API
    API --> DB
    JOB --> DB
    API --> AG
    JOB --> AG
```

Courier aggregators are pluggable adapters, so adding a new carrier does not touch core booking logic.

## 🗂️ Repositories

| Repository | Description | Stack |
|---|---|---|
| **[nexgo](https://github.com/mynexgo1/Nexgo-main)** | Core platform: seller and admin workspaces, API, worker, Shopify app | Next.js · Fastify · PostgreSQL |

## 🤝 Contributing

1. Fork the repo and create a branch from `main`
2. Run `npm run lint` and `cd backend && npm run check` before pushing
3. Open a pull request with a clear description. Every change to `main` needs one review.

Found a bug or have an idea? [Open an issue](https://github.com/mynexgo1/Nexgo-main/issues).

## 🔗 Connect with us

<div align="center">

[**mynexgo.in**](https://mynexgo.in) · [**LinkedIn**](https://www.linkedin.com/company/mynexgo/)

<sub>NEXGO Logistics Technologies Pvt. Ltd.</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b2a6f,100:3877fc&height=100&section=footer" width="100%" alt="">

</div>

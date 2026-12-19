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

[Platform](#-the-platform) · [How it works](#-how-a-shipment-flows) · [Repositories](#-repositories) · [Contact](#-connect-with-us)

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
  <img src="assets/seller-login.png" alt="NEXGO seller sign in" width="48%">
  <img src="assets/admin-login.png" alt="NEXGO admin sign in" width="48%">
  <br/><sub>Seller workspace sign in (left) and platform admin sign in (right)</sub>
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

## 🗂️ Repositories

| Repository | Description | Stack |
|---|---|---|
| **[Nexgo-main](https://github.com/mynexgo1/Nexgo-main)** | Core platform: seller and admin workspaces, API, worker, Shopify app | Next.js · Fastify · PostgreSQL |
| **[Nexgo-docs](https://github.com/mynexgo1/Nexgo-docs)** | Architecture, code and API documentation (private) | Markdown |

## 🔗 Connect with us

<div align="center">

[**mynexgo.in**](https://mynexgo.in) · [**LinkedIn**](https://www.linkedin.com/company/mynexgo/)

<sub>NEXGO Logistics Technologies Pvt. Ltd.</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b2a6f,100:3877fc&height=100&section=footer" width="100%" alt="">

</div>

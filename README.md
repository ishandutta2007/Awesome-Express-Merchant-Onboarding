![Awesome Express Merchant Onboarding Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <img src="https://img.shields.io/badge/Updated-December%202026-blue.svg?style=flat-square" alt="Last Updated" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Express Merchant Onboarding

> **Curated List of SaaS/Commercial PayFac Platforms & Open-Source GitHub Projects for Express Merchant Onboarding, Automated KYB/KYC, Payment Orchestration, Split Settlements & Double-Entry Financial Ledgers.**

This repository tracks notable **SaaS/commercial embedded payment platforms** and **open-source projects** for **Express Merchant Onboarding**. These PayFac-as-a-Service (PFaaS) platforms, Know Your Business (KYB) / Know Your Customer (KYC) verification engines, payment switches, and double-entry ledgers enable SaaS platforms, B2B marketplaces, and Payment Facilitators (PayFacs) to onboard sub-merchants in minutes—automating business entity verification, OFAC/sanctions screening, bank account routing, split-payment settlement, and regulatory tax reporting (1099-K).

**Key Categories Covered:**
- 💳 **PayFac-as-a-Service & Sub-Merchant Onboarding:** Stripe Connect Express, PayPal Commerce Platform, Square, Adyen for Platforms, Stax Connect, Payrix, Finix, Mangopay, Tilled, Rainforest.
- 🛠️ **Open-Source Payment Switches, KYB/AML & Ledgers:** n8n, Hyperswitch, Directus, Medusa, Temporal, TigerBeetle, Formbricks, Kill Bill, Formance Ledger, OpenSanctions, Moov ACH, Moov Watchman.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [🏢 SaaS / Hosted Platforms](#-saas--hosted-platforms)
- [💻 Open-Source GitHub Projects](#-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

- **Market Size:** The global Payment Facilitation (PayFac) market processes an estimated **$5.62 trillion** in Gross Payment Volume (GPV) in 2026 (up from $4.76 trillion in 2025), while the **embedded payments software revenue** market is valued at **$28.0 billion to $30.4 billion** globally in 2026.
- **Market Structure:** The sector is **moderately concentrated at the infrastructure layer**—dominated by horizontal giants like Stripe, PayPal, Block (Square), and Adyen—while **fragmented across vertical SaaS niches**, where specialized PayFac-as-a-Service (PFaaS) providers (Finix, Rainforest, Tilled, Payrix, Stax, Mangopay) compete on instant KYB underwriting, revenue-share economics, and white-label developer experience.

---

## 🏢 SaaS / Hosted Platforms

*Sorted descending by company size (valuation / revenue).*

| Platform | Company Size (Valuation / Revenue) | Description | Pricing (Starting Tier) | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Stripe Connect Express](https://stripe.com)** | **~$159B–$200B** valuation ($1.9T TPV) | Industry-benchmark embedded payments and express onboarding suite handling hosted KYB/KYC verification, bank account linking, global split payouts, chargeback liability, and 1099 tax forms. | $2.00/monthly active account + 0.25% + $0.25 per payout (when platform sets pricing; $0 platform fee if Stripe handles pricing) + standard processing (2.9% + $0.30). | Free forever in Test Mode (unlimited test accounts, simulated charges, and payouts); live fees apply only on real transactions/payouts. |
| **[PayPal Commerce Platform (Multiparty / Braintree)](https://paypal.com)** | **~$45B–$49B** market cap (~$33.2B revenue) | Global marketplace and platform payments suite supporting co-branded partner onboarding, seller vetting, multi-party split payments, and global buyer wallet acceptance. | $0/month + 2.99% + $0.49/tx (cards) or 3.49% + $0.49/tx (PayPal/Venmo); Braintree starts at 2.89% + $0.29/tx. | Free forever Sandbox (`sandbox.paypal.com` & Braintree Sandbox with unlimited API, webhook, and test wallet/card simulations; $0 monthly fee). |
| **[Square Onboarding (Square Connect / Web Payments)](https://squareup.com)** | **~$44B** market cap (Block, Inc.; ~$25.6B TTM rev) | Omnichannel commerce and embedded onboarding API allowing partner platforms to board sellers rapidly for in-person POS and online card/wallet acceptance with instant payout access. | $0/month (Square Free plan) + 2.6% + $0.15 (in-person), 2.9% + $0.30 (Web Payments SDK/API), or 3.3% + $0.30 (Square-hosted online). | Free forever Square Free plan ($0/mo subscription, unlimited sellers/items, basic POS & invoicing); pay only per-transaction processing fees. |
| **[Adyen for Platforms (Express Hosted Onboarding)](https://adyen.com)** | **~€2.6B** net revenue (>€800B H1 TPV) | Global single-platform payment and embedded financial suite delivering localized KYC/KYB onboarding flows, multi-currency sub-merchant split settlements, and unified risk management. | Interchange++ + Adyen markup (typically starting around 0.60% + $0.13 USD / €0.11 EUR fixed fee per tx; subject to minimum monthly invoice). | Free Test Account / Sandbox (Customer Area dashboard, simulated onboarding, and split-payment testing) granted after sales/partnerships vetting. |
| **[Stax Connect](https://staxpayments.com)** | **$1B** valuation ($100M–$500M est. revenue) | All-in-one embedded payments and PayFac enablement platform offering white-label merchant enrollment, automated underwriting workflows, and unified payment facilitation APIs. | $99/month (up to $150k/yr volume) + 0% markup on Interchange + $0.08/tx (card-present) or $0.15/tx (card-not-present). | No permanent free tier or standard public free trial (month-to-month contracts; occasional promotional first-month offers via direct sales). |
| **[Payrix (by FIS / Worldpay)](https://payrix.com)** | **$800M** acquisition by FIS (~$15M–$20M rev at acq.) | Full-service PayFac-as-a-Service platform enabling vertical SaaS companies to embed white-label merchant boarding, automated underwriting, split-funding, and merchant lifecycle management. | Wholesale interchange-plus buy-rates + custom platform markup (varies by volume/risk; no public flat rate card). | Free Sandbox environment (Payrix Pro portal & APIs with test cards/mock fees) provisioned after initial partner intake; no self-serve production free tier. |
| **[Finix](https://finix.com)** | **$300M** valuation ($75M Series C) | Payments infrastructure and PayFac platform providing hosted and API-driven merchant onboarding, real-time underwriting, omnichannel card/ACH processing, and granular fee-split waterfalls. | Card cost + 0.30% + $0.15/tx (platform markup) or direct IC+ / 0.00% + $0.15; ACH 1.00% (capped at $10) + $0.25. | Free forever Developer Sandbox (self-serve signup for API testing, simulated onboarding, webhooks, and custom fee profiles; no live money movement). |
| **[Mangopay](https://mangopay.com)** | **€75M** growth equity (~€30M+ net revenue) | Modular e-wallet, escrow, and marketplace payment infrastructure specialized in European/global seller onboarding, automated KYB/UBO verification, and multi-currency split settlements. | Tiered/volume-based starting around 1.4%–1.8% + €0.18–€0.25/tx for European cards (modular fees for e-wallets, payouts, FX, and KYC). | Free Developer Sandbox (full API, e-wallet split, test cards, and SCA bypass simulations); no permanent free tier for live production. |
| **[Tilled](https://tilled.com)** | **$63M+** total funding (Series B) | Turnkey PayFac-as-a-Service platform offering drop-in merchant onboarding components, automated underwriting, omnichannel payment acceptance, and revenue-sharing payouts. | ~$500/month platform fee + 70%–75% revenue share on processing margins (for platforms under $5M/mo) + IC+ card processing. | Free Sandbox environment (self-serve API access, white-label onboarding, and card-present/online test flows without upfront charges). |
| **[Rainforest](https://rainforestpay.com)** | **Series B** (10x+ YoY ARR growth) | Embedded payment processing platform engineered specifically for vertical SaaS featuring white-label 3-minute merchant onboarding, instant approvals, and zero processor lock-in. | Interchange + 0.30% + $0.30/tx (for $0–$5M/mo volume); ACH/payouts ~$0.20/item; $0 PCI/ACH volume fee. | Free Sandbox environment (self-serve signup for API, low-code UI, and onboarding PoC testing); no time-limited production free trial. |
| **[secuveri](https://secuveri.com/)** | **Early stage** (Swiss GmbH, founded 2026) | Swiss identity verification API that plugs into merchant onboarding flows for KYC and KYB checks: ID documents with NFC chip reading, selfie liveness and face match, sanctions/PEP screening, proof of address and beneficial owner declarations, with EU hosting (Vienna). | **CHF 0.89/verification** (ID check; KYC + AML CHF 1.19) | **Free tier:** 50 verifications free every month, free sandbox, CHF 50 live credit on approval. |

---

## 💻 Open-Source GitHub Projects

*Sorted descending by GitHub Stars_Count. Click any Stars_Badge to view stargazers.*

- **[n8n (`n8n-io/n8n`)](https://github.com/n8n-io/n8n)** [![GitHub_Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Fair-code workflow automation platform used by PayFac and fintech operations teams to orchestrate KYB/KYC webhook pipelines, Slack underwriting alerts, and CRM merchant syncs.

- **[Hyperswitch (`juspay/hyperswitch`)](https://github.com/juspay/hyperswitch)** [![GitHub_Stars](https://img.shields.io/github/stars/juspay/hyperswitch?style=social&color=white)](https://github.com/juspay/hyperswitch/stargazers)  
  Flagship open-source payment orchestration switch written in Rust providing unified multi-processor checkout APIs, smart routing, automatic retries, PCI-compliant card vaulting, and merchant payment configurations.

- **[Directus (`directus/directus`)](https://github.com/directus/directus)** [![GitHub_Stars](https://img.shields.io/github/stars/directus/directus?style=social&color=white)](https://github.com/directus/directus/stargazers)  
  Open-source composable data platform and back-office studio widely used by PayFac Risk & Underwriting teams to build manual KYB review queues and merchant lifecycle dashboards.

- **[Medusa (`medusajs/medusa`)](https://github.com/medusajs/medusa)** [![GitHub_Stars](https://img.shields.io/github/stars/medusajs/medusa?style=social&color=white)](https://github.com/medusajs/medusa/stargazers)  
  Modular open-source commerce engine with multi-vendor marketplace plugins, automated sub-merchant onboarding, and split-payment checkout workflows.

- **[Temporal (`temporalio/temporal`)](https://github.com/temporalio/temporal)** [![GitHub_Stars](https://img.shields.io/github/stars/temporalio/temporal?style=social&color=white)](https://github.com/temporalio/temporal/stargazers)  
  Durable execution platform ideal for long-running, fault-tolerant merchant onboarding sagas, asynchronous KYB document checks, and payout settlement retries.

- **[TigerBeetle (`tigerbeetle/tigerbeetle`)](https://github.com/tigerbeetle/tigerbeetle)** [![GitHub_Stars](https://img.shields.io/github/stars/tigerbeetle/tigerbeetle?style=social&color=white)](https://github.com/tigerbeetle/tigerbeetle/stargazers)  
  Mission-critical, strictly serializable open-source distributed financial accounting database written in Zig—engineered to track sub-merchant balances, split-payment waterfalls, reserves, and payouts at extreme throughput.

- **[Formbricks (`formbricks/formbricks`)](https://github.com/formbricks/formbricks)** [![GitHub_Stars](https://img.shields.io/github/stars/formbricks/formbricks?style=social&color=white)](https://github.com/formbricks/formbricks/stargazers)  
  Modern open-source conditional form and questionnaire engine ideal for building dynamic, multi-step Express Merchant Onboarding intake wizards with progressive disclosure.

- **[Kill Bill (`killbill/killbill`)](https://github.com/killbill/killbill)** [![GitHub_Stars](https://img.shields.io/github/stars/killbill/killbill?style=social&color=white)](https://github.com/killbill/killbill/stargazers)  
  Battle-tested open-source subscription billing and payments platform supporting multi-tenant merchant accounts, usage-based SaaS fee billing, invoicing, and 40+ payment gateway plugins.

- **[Formance Ledger (`formancehq/ledger`)](https://github.com/formancehq/ledger)** [![GitHub_Stars](https://img.shields.io/github/stars/formancehq/ledger?style=social&color=white)](https://github.com/formancehq/ledger/stargazers)  
  Programmable, double-entry open-source financial ledger written in Go featuring the Numscript DSL to express complex marketplace fee splits, escrow holds, rolling reserves, and merchant payouts cleanly.

- **[OpenSanctions (`opensanctions/opensanctions`)](https://github.com/opensanctions/opensanctions)** [![GitHub_Stars](https://img.shields.io/github/stars/opensanctions/opensanctions?style=social&color=white)](https://github.com/opensanctions/opensanctions/stargazers)  
  Comprehensive open-source entity-matching and sanctions/PEP intelligence database aggregating global watchlists, corporate registries, and Politically Exposed Persons for automated merchant vetting.

- **[Moov ACH (`moov-io/ach`)](https://github.com/moov-io/ach)** [![GitHub_Stars](https://img.shields.io/github/stars/moov-io/ach?style=social&color=white)](https://github.com/moov-io/ach/stargazers)  
  Open-source Go library and HTTP service for reading, writing, and validating NACHA ACH files for automated sub-merchant bank payouts and micro-deposit verification.

- **[Moov Watchman (`moov-io/watchman`)](https://github.com/moov-io/watchman)** [![GitHub_Stars](https://img.shields.io/github/stars/moov-io/watchman?style=social&color=white)](https://github.com/moov-io/watchman/stargazers)  
  High-speed open-source HTTP service and Go library for real-time OFAC sanctions list screening, entity fuzzy matching, and AML/KYB compliance checks during merchant onboarding.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Express-Merchant-Onboarding&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Express-Merchant-Onboarding&type=date&legend=top-left)

---

## 🤝 How to Contribute

1. Fork this repository.
2. Add or update a SaaS platform or open-source project in [README.md](README.md).
3. Ensure pricing, company size, or GitHub Stars_Badges are accurate and properly formatted.
4. Open a Pull Request with a clear summary of your changes.

---

## ⚖️ Disclaimer

This list is for informational and architectural reference purposes only. Pricing, valuations, and capabilities change frequently—always verify directly with the respective vendor or project documentation before making production or compliance decisions.

---

## ☕ Support

Thank you for exploring **Awesome Express Merchant Onboarding**! 🙏

If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository to help others discover it
- 🍴 **Forking** and contributing new PayFac platforms or open-source tools
- 📢 **Sharing** it with your fintech, payments, and engineering network

If you'd like to support ongoing maintenance and curation, you can also buy me a coffee via **[GitHub Sponsors](https://github.com/sponsors/ishandutta2007)**! ☕

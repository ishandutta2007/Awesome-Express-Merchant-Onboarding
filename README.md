# Awesome-Express-Merchant-Onboarding

# Top Express Merchant Onboarding Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on PayFac-as-a-Service & Sub-Merchant Onboarding, Automated KYB/KYC & Sanctions Screening, Multi-Processor Payment Orchestration, Marketplace Split Payments & Double-Entry Financial Ledgers*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Express Merchant Onboarding**. These embedded payments platforms, Know Your Business (KYB) / Know Your Customer (KYC) verification engines, payment switches, and double-entry ledgers enable SaaS platforms, B2B marketplaces, and Payment Facilitators (PayFacs) to onboard sub-merchants in minutes—automating business entity verification, OFAC/sanctions screening, bank account routing, split-payment settlement, and regulatory tax reporting.

**Examples** include Stripe Connect Express, Payrix (FIS), Finix, Rainforest, Tilled, Adyen for Platforms (Express Hosted Onboarding), Square Onboarding, PayPal Commerce Platform (Multiparty), Mangopay, and Stax Connect (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, multi-processor payment switches & sub-merchant split routers (Hyperswitch, Kill Bill, Medusa), KYB/KYC sanctions screening & entity verification engines (OpenSanctions, Moov Watchman, OpenKYC, OCRmyPDF/Docling), programmable double-entry financial ledgers & ACH/banking rails (TigerBeetle, Formance Ledger, Blnk, Moov Fed/ACH), and merchant onboarding workflow/portal builders (Formbricks, n8n, Temporal, Directus) — ideal for PayFac architects, embedded-fintech engineers, marketplace founders, and payments compliance leads.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Stripe Connect Express](https://stripe.com)**  
  Industry-benchmark embedded payments and express onboarding suite handling hosted KYB/KYC verification, bank account linking, global split payouts, chargeback liability, and 1099 tax forms.

- **[Payrix (by FIS / Worldpay)](https://payrix.com)**  
  Full-service PayFac-as-a-Service platform enabling vertical SaaS companies to embed white-label merchant boarding, automated underwriting, split-funding, and merchant lifecycle management.

- **[Finix](https://finix.com)**  
  Payments infrastructure and PayFac platform providing hosted and API-driven merchant onboarding, real-time underwriting, omnichannel card/ACH processing, and granular fee-split waterfalls.

- **[Rainforest](https://rainforestpay.com)**  
  Embedded payment processing platform engineered specifically for vertical SaaS featuring white-label 3-minute merchant onboarding, instant approvals, and zero processor lock-in.

- **[Tilled](https://tilled.com)**  
  Turnkey PayFac-as-a-Service platform offering drop-in merchant onboarding components, automated underwriting, omnichannel payment acceptance, and revenue-sharing payouts.

- **[Adyen for Platforms (Express Hosted Onboarding)](https://adyen.com)**  
  Global single-platform payment and embedded financial suite delivering localized KYC/KYB onboarding flows, multi-currency sub-merchant split settlements, and unified risk management.

- **[Square Onboarding (Square Connect / Web Payments)](https://squareup.com)**  
  Omnichannel commerce and embedded onboarding API allowing partner platforms to board sellers rapidly for in-person POS and online card/wallet acceptance with instant payout access.

- **[PayPal Commerce Platform (Multiparty / Braintree)](https://paypal.com)**  
  Global marketplace and platform payments suite supporting co-branded partner onboarding, seller vetting, multi-party split payments, and global buyer wallet acceptance.

- **[Mangopay](https://mangopay.com)**  
  Modular e-wallet, escrow, and marketplace payment infrastructure specialized in European/global seller onboarding, automated KYB/UBO verification, and multi-currency split settlements.

- **[Stax Connect](https://staxpayments.com)**  
  All-in-one embedded payments and PayFac enablement platform offering white-label merchant enrollment, automated underwriting workflows, and unified payment facilitation APIs.

## Open-Source GitHub Projects

- **[Hyperswitch (`juspay/hyperswitch`)](https://github.com)**  
  Flagship open-source payment orchestration switch written in Rust providing unified multi-processor checkout APIs, smart routing, automatic retries, PCI-compliant card vaulting, and merchant payment configurations.

- **[Moov Watchman (`moov-io/watchman`)](https://github.com)**  
  High-speed open-source HTTP service and Go library for real-time OFAC sanctions list screening, entity fuzzy matching, and AML/KYB compliance checks during merchant onboarding.

- **[OpenSanctions (`opensanctions/opensanctions`)](https://github.com)**  
  Comprehensive open-source entity-matching and sanctions/PEP intelligence database aggregating global watchlists, corporate registries, and Politically Exposed Persons for automated merchant vetting.

- **[TigerBeetle (`tigerbeetle/tigerbeetle`)](https://github.com)**  
  Mission-critical, strictly serializable open-source distributed financial accounting database written in Zig—engineered to track sub-merchant balances, split-payment waterfalls, reserves, and payouts at extreme throughput.

- **[Formance Ledger (`formancehq/ledger`)](https://github.com)**  
  Programmable, double-entry open-source financial ledger written in Go featuring the Numscript DSL to express complex marketplace fee splits, escrow holds, rolling reserves, and merchant payouts cleanly.

- **[Blnk (`jerry-enebeli/blnk`)](https://github.com)**  
  Developer-first open-source financial ledger backend written in Go providing double-entry accounting, multi-currency sub-merchant wallets, overdraft rules, and automated reconciliation.

- **[Kill Bill (`killbill/killbill`)](https://github.com)**  
  Battle-tested open-source subscription billing and payments platform supporting multi-tenant merchant accounts, usage-based SaaS fee billing, invoicing, and 40+ payment gateway plugins.

- **[Moov ACH (`moov-io/ach`) & Moov ISO 20022 (`moov-io/iso20022`)](https://github.com)**  
  Industry-standard open-source Go libraries and microservices for generating, parsing, and validating NACHA ACH and ISO 20022 bank files to automate sub-merchant settlement payouts.

- **[Medusa (`medusajs/medusa`)](https://github.com)**  
  Modular, composable open-source commerce and marketplace engine built with TypeScript enabling platforms to build custom multi-vendor onboarding portals, seller dashboards, and split-order workflows.

- **[OpenKYC (`openkyc/openkyc`) & Regula / OpenCV Document Verification Pipelines](https://github.com)**  
  Open-source identity verification and MRZ/ID-document OCR libraries enabling automated extraction and validation of beneficial owner (UBO) government IDs and passports.

- **[Docling (IBM Research `docling-project/docling`) & OCRmyPDF (`ocrmypdf/OCRmyPDF`)](https://github.com)**  
  State-of-the-art open-source document parsing and OCR engines extracting corporate registration details, tax IDs (EIN/GSTIN/VAT), and bank statements from uploaded KYB PDFs.

- **[GoRules ZEN Engine (`gorules/zen`)](https://github.com)**  
  Ultra-fast open-source business rules engine written in Rust empowering risk and underwriting teams to author and execute merchant risk-tiering, MCC restriction, and instant-approval decision tables.

- **[Temporal (`temporalio/temporal`)](https://github.com)**  
  Mission-critical open-source durable execution engine orchestrating multi-step KYB underwriting pipelines, third-party registry lookups, manual review escalations, and gateway provisioning.

- **[Formbricks (`formbricks/formbricks`) & SurveyJS (`surveyjs/survey-library`)](https://github.com)**  
  Modern open-source conditional form and questionnaire engines ideal for building dynamic, multi-step Express Merchant Onboarding intake wizards with progressive disclosure.

- **[Directus (`directus/directus`) & NocoDB (`nocodb/nocodb`)](https://github.com)**  
  Open-source composable database and back-office studio platforms widely used by PayFac Risk & Underwriting teams to build manual KYB review queues and merchant lifecycle dashboards.

- **[Paperless-ngx (`paperless-ngx/paperless-ngx`)](https://github.com)**  
  Self-hosted open-source document management system with Tesseract OCR and tagging for securely archiving merchant articles of incorporation, tax certificates, and bank verification letters.

- **[Documenso (`documenso/documenso`) & DocuSeal (`docusealco/docuseal`)](https://github.com)**  
  Self-hostable open-source electronic signature platforms automating legally binding Merchant Processing Agreements, personal guarantees, and sub-merchant terms of service.

- **[OpenBao (`openbao/openbao`) & Infisical (`Infisical/infisical`)](https://github.com)**  
  Open-source secrets management and encryption-as-a-service platforms safeguarding merchant PII, tax IDs, bank routing numbers, and downstream processor API credentials.

- **[Keycloak (`keycloak/keycloak`) & Authentik (`goauthentik/authentik`)](https://github.com)**

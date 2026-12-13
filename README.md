# Awesome Recurring Billing & Invoicing 🎯

![Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Recurring-Billing-Invoicing?style=flat-square&color=brightgreen" alt="Last Commit"/>
  <img src="https://img.shields.io/github/repo-size/ishandutta2007/Awesome-Recurring-Billing-Invoicing?style=flat-square&color=orange" alt="Repo Size"/>
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square&logo=github" alt="PRs Welcome"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>
</p>

---

## 📊 Sector Overview & Market Dynamics

The **global subscription & recurring billing market** is estimated at **$15–20B ARR (2024)**, growing at ~18% CAGR driven by SaaS proliferation, usage-based pricing adoption, and the shift from perpetual licenses to subscriptions. The sector is **moderately concentrated** at the enterprise tier (Zuora, Chargebee, Stripe Billing dominate >60% of enterprise deal flow) but **highly fragmented** in the SMB/mid-market where 50+ viable vendors compete. Open-source adoption is accelerating as companies seek data sovereignty, cost control, and composable billing stacks—though no OSS project yet matches the scenario breadth of commercial leaders.

---

## 🏢 SaaS/Hosted Platforms

| Platform | Starting Price (USD/mo) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) | Description |
|----------|------------------------|--------------------------|-----------------------------------|-------------|
| **Stripe Billing** 🥇 | $0 + 0.7% per transaction (pay-as-you-go) | **Free forever**: No monthly fee; pay only on successful charges. No transaction volume cap. | **~$14B revenue / $65B valuation** (Stripe, 2024) | Developer-first billing engine with subscriptions, tiered/usage-based pricing, trials, proration, dunning automation. You remain merchant of record; tax compliance is your responsibility. Strong for engineering-led teams wanting API control. |
| **Xero Recurring Invoices** 🥈 | $15/mo (Early plan) + payroll add-ons | **30-day free trial**: Full feature access. No forever-free invoicing plan. | **~$1.5B revenue / ~$15B market cap** (Xero, public ASX:XRO) | Accounting platform with repeating invoice templates (weekly/monthly/annual). Auto-generates & emails invoices. Limitations: attachments don't copy, inventory price changes don't flow through, delivery addresses manual per invoice. |
| **Chargebee** 🥉 | $249/mo (Launch plan, up to $100k MRR) | **Free forever**: Up to $100k cumulative revenue, then 0.75% overage. Or **30-day trial** on paid plans. | **~$150M ARR / ~$3.5B valuation** (2024) | 480+ billing scenarios, multi-decimal pricing (20 decimals), native tax (EU-VAT, FatturaPA), revenue recognition (IFRS-15/GAAP/ASC-606). 30+ payment gateways, QuickBooks sync. Pricing scales with revenue. |
| **Zoho Subscriptions (Zoho Billing)** | $39/mo (Basic, up to 500 customers) | **Free forever**: Up to 20 customers, 1 user, basic reports. **14-day trial** on paid plans. | **Part of Zoho (~$1B+ revenue, private)** | Automated invoicing, proration, dunning, multi-currency, PCI-hosted checkout. Regional editions (US, UK, CA, AU, IN, UAE, SA) for tax compliance. 40+ reports (MRR, churn, ARPU). |
| **Recurly** | Custom (typically $500+/mo) | **No forever-free plan**. **30-day free trial** with sandbox access. | **~$100M revenue / ~$2B valuation** (private, 2024) | Focus on involuntary churn reduction via ML-driven dunning & retry optimization. Strong for B2C/consumer subscriptions with high card failure rates. |
| **Maxio** (fka Chargify + SaaSOptics) | Custom (typically $1,000+/mo) | **No forever-free plan**. **30-day trial** available. | **~$50M revenue / Private equity backed** (2024) | Billing + financial ops platform combining subscription management with SaaS metrics & revenue recognition. Positioned for B2B SaaS scaling beyond basic Stripe Billing. |
| **Zuora** | Custom (typically $5,000+/mo, 6-figure annual) | **No forever-free plan**. **Proof-of-concept pilot** only (paid). | **~$400M revenue / ~$2B market cap** (public NYSE:ZUO) | Enterprise subscription billing for complex hybrid/consumption models. Deep ERP integration, revenue recognition. 6–12 month implementations. |
| **QuickBooks Online** | $17.50/mo (Essentials) | **30-day free trial**: Full access. No forever-free invoicing plan. | **Part of Intuit (~$14B revenue / ~$180B market cap)** | Accounting platform with recurring invoice templates & auto payment reminders. Suited for small businesses already using QuickBooks for bookkeeping. |
| **FreshBooks** | $17/mo (Lite, up to 5 billable clients) | **30-day free trial**: Full features. No forever-free plan. | **~$100M revenue / ~$1B+ valuation** (private) | Small business accounting with recurring invoicing (auto-create, collect, remind). Simpler than Chargebee/Stripe—suited for service businesses with straightforward repeat billing. |
| **Wave** | **Free** (core accounting) | **Free forever**: Unlimited invoicing, recurring invoices, no client limits. Payment processing: 2.9% + $0.30. | **Acquired by H&R Block (private)** | Free accounting software with recurring invoice capabilities for freelancers/very small businesses. Limited vs dedicated billing platforms. |

> **Sorting**: Table sorted by **Company Size (Revenue/Valuation) descending** — largest entities first.

---

## 🔓 Open-Source GitHub Projects

| Project | ⭐ GitHub_Stars | License | Description |
|---------|---------|---------|-------------|
| **[Lago](https://github.com/getlago/lago)** | [![GitHub Repo stars](https://img.shields.io/github/stars/getlago/lago?style=social&color=white)](https://github.com/getlago/lago/stargazers) | AGPL-3.0 | Open Source Metering & Usage-Based Billing API. Consumption tracking, subscription management, pricing iterations, payment orchestration & revenue analytics. 10k+ stars, production-ready. |
| **[OpenMeter](https://github.com/openmeterio/openmeter)** | [![GitHub Repo stars](https://img.shields.io/github/stars/openmeterio/openmeter?style=social&color=white)](https://github.com/openmeterio/openmeter/stargazers) | Apache-2.0 | Real-time metering & billing engine for AI, agentic & DevTool monetization. CloudEvents ingestion, flexible aggregations (SUM/COUNT/AVG), tiered/flat pricing, usage limits, prepaid credits, customer portal, LLM cost tracking. PostgreSQL + ClickHouse + Kafka. |
| **[Flexprice](https://github.com/flexprice/flexprice)** | [![GitHub Repo stars](https://img.shields.io/github/stars/flexprice/flexprice?style=social&color=white)](https://github.com/flexprice/flexprice/stargazers) | AGPL-3.0 | Commercial open-source metering & billing for developers. Usage-based, credit-based, hybrid pricing. Ingest events via SDKs, define meters, generate invoices with proration/overages/credits. Composable with Stripe/Chargebee. Credit grants, per-customer overrides, real-time dashboards. |
| **[Kill Bill](https://github.com/killbill/killbill)** | [![GitHub Repo stars](https://img.shields.io/github/stars/killbill/killbill?style=social&color=white)](https://github.com/killbill/killbill/stargazers) | Apache-2.0 | Mature open-source subscription billing & payments platform. Plugin architecture for payments, catalog, invoicing, dunning. Used by enterprises since 2010. Java-based, extensive plugin ecosystem. |
| **[Member-console](https://git.coopcloud.tech/wiki-cafe/member-console)** | [![GitHub Repo stars](https://img.shields.io/github/stars/wiki-cafe/member-console?style=social&color=white)](https://git.coopcloud.tech/wiki-cafe/member-console/stargazers) | AGPL-3.0 | Self-hosted membership & billing console mirroring Stripe (products, prices, customers, subscriptions via webhooks). Adds OIDC identity, entitlement resolution, plan ladders, Discourse/FedWiki integrations. **Pre-production**. |
| **[GetPaid](https://github.com/getpaidhqco/getpaidhq)** | [![GitHub Repo stars](https://img.shields.io/github/stars/getpaidhqco/getpaidhq?style=social&color=white)](https://github.com/getpaidhqco/getpaidhq/stargazers) | MIT | Go-based billing & subscription management with dunning, metering, payments, PostgreSQL, React dashboard. Early stage. |

> **Sorting**: Table sorted by **GitHub_Stars (descending)** — most popular first.  
> **Badge style**: `style=social` + `color=white` — badges link directly to each repo's stargazers page.

### Additional Strong Open-Source Options 💡

- **myEasyCompta (WordPress plugin)** — GPLv2+ invoicing, accounting & quote plugin for WordPress with a **Recurring Invoices addon** (paid) that generates invoices at configurable intervals and emails clients. Core plugin free/self-hosted; recurring requires commercial addon. WordPress-bound, not a standalone billing engine.
- **GitHub topic: `recurring-billing`** — Community projects including usage-based billing engines and Laravel billing packages; quality and maturity vary widely. Evaluate before production use.

### Frameworks for Building Custom Systems 🛠️

| Use Case | Recommended OSS Project |
|----------|------------------------|
| **Usage-based / hybrid billing** (developer-first, composable) | **[Flexprice](https://github.com/flexprice/flexprice)** |
| **Real-time metering at scale** (ClickHouse/Kafka backend, AI token tracking) | **[OpenMeter](https://github.com/openmeterio/openmeter)** |
| **Full billing stack with plugin ecosystem** (mature, Java) | **[Kill Bill](https://github.com/killbill/killbill)** |
| **Stripe-based membership platform** (webhook mirroring, entitlements) | **[Member-console](https://git.coopcloud.tech/wiki-cafe/member-console)** — *pre-production* |
| **WordPress small-business invoicing** | **myEasyCompta** (with paid recurring addon) |

> ⚠️ **None of these replace Chargebee's tax compliance, revenue recognition, or 480+ billing scenarios.** Most OSS billing tools assume you already have a payment processor and tax solution.

---

## 🤝 How to Contribute

1. **Fork** the repo.
2. Add/edit entries in `README.md` (follow existing table format).
3. Include: **Name**, **Link**, **Starting Price**, **Free Tier/Trial Limits**, **Company Size**, **1–2 sentence description**, **SaaS or Open-Source**.
4. Submit **PR** with a short explanation.

⭐ **Star the repo if you find it useful!**

---

## ⚖️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Recurring invoicing vs. subscription billing engines**: Xero and FreshBooks generate scheduled invoices from templates—useful for service retainers, but not designed for usage metering, complex proration, or subscription lifecycle automation. Stripe Billing, Chargebee, and Zuora are billing engines with deeper subscription logic. Flexprice and OpenMeter add usage-based metering on top.
- **Open-source billing assumes you have payments and tax handled**: Flexprice and OpenMeter generate invoices but do not process payments or calculate VAT/sales tax—you integrate a payment processor and tax service separately. Chargebee and Zoho offer native tax handling; Stripe Billing leaves tax compliance to you.
- **Maturity varies**: Member-console is explicitly pre-production. myEasyCompta's recurring functionality requires a paid addon. Flexprice is open-core (AGPLv3 with enterprise edition). OpenMeter is Apache-2.0. Kill Bill is mature but Java-based. Evaluate licensing and maintenance status before committing.
- **Xero recurring invoice limitations are documented**: Attachments don't copy to generated invoices, inventory price changes don't flow through, and delivery addresses require manual entry per invoice.

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Recurring-Billing-Invoicing&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Recurring-Billing-Invoicing&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Recurring-Billing-Invoicing&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Recurring-Billing-Invoicing&type=date&legend=top-left)

---

## 💖 Support

Thank you for checking out **Awesome Recurring Billing & Invoicing**! 🙏

If this list helped you evaluate billing infrastructure, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** to build your own curated list
- 📢 **Sharing** with your team or network
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) — every contribution keeps this list updated and growing!

---

**Made for SaaS founders, finance teams, and developers evaluating recurring billing and invoicing infrastructure.** 🚀  
Let's be honest about where open-source billing covers the workflow—and where it doesn't.

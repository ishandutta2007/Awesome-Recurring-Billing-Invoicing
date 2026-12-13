# Awesome-Recurring-Billing-Invoicing

# Top Recurring Billing & Invoicing Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Subscription Invoicing, Usage Metering & Self-Hosted Billing Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Recurring Billing & Invoicing**. These tools automate the invoice lifecycle—generating recurring invoices, applying proration and credits, charging saved payment methods, and reconciling revenue—so subscription and usage-based businesses can bill accurately without manual spreadsheet work.

**Examples** include Xero Recurring Invoices, Stripe Billing, Chargebee, Recurly, Zuora, Maxio, FreshBooks, QuickBooks Online, Wave, Zoho Subscriptions (Zoho Billing), and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **narrow but real open-source presence**, concentrated in usage-based and developer-first billing. **Flexprice** and **OpenMeter** are the most substantial projects, both offering self-hosted metering, pricing, and invoicing for usage-based or hybrid models . **Member-console** demonstrates a Stripe-mirroring membership console with entitlements, but is pre-production . The gap versus SaaS is breadth: no open-source project matches Chargebee's 480+ billing scenarios, native tax compliance, or revenue recognition depth . Most open-source billing tools assume you already have a payment processor and tax solution.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Xero Recurring Invoices](https://central.xero.com/s/article/Add-or-edit-a-repeating-invoice-template)**  
  Accounting platform with repeating invoice templates that auto-generate and email invoices on a schedule (weekly, monthly, annually). Supports draft or auto-approve status, future-dated start for automatic sending, and end-date cutoffs. **Limitations**: Attachments aren't copied to each generated invoice, inventory price changes don't flow through, and delivery addresses must be added per invoice . Repeating invoices can be created from scratch or from an existing invoice .

- **[Stripe Billing](https://stripe.com/billing)**  
  Developer-first billing engine with subscriptions, tiered and usage-based pricing, trials, proration, and dunning automation. Handles invoice generation, payment retries, and customer communications via the Automations tab. You remain merchant of record and own tax compliance. Strong for engineering-led teams that want API control .

- **[Chargebee](https://www.chargebee.com/recurring-billing/)**  
  Subscription management platform with **480+ billing scenarios**, multi-decimal pricing (up to 20 decimal places), native tax handling (EU-VAT, Italy's FatturaPA), and revenue recognition configurable for IFRS-15, GAAP, or ASC-606. Integrates with 30+ payment gateways and syncs to QuickBooks. More out-of-the-box billing logic than Stripe; pricing scales with revenue .

- **[Zoho Subscriptions (Zoho Billing)](https://www.zoho.com/subscriptions/)**  
  Recurring billing platform with automated invoicing, proration, dunning management, multi-currency support, and PCI-compliant hosted checkout pages. Offers regional editions for US, UK, Canada, Australia, India, UAE, and Saudi Arabia for tax compliance. Includes 40+ reports covering MRR, churn, and ARPU .

- **[FreshBooks](https://www.freshbooks.com/invoice)**  
  Small business accounting with recurring invoicing that automates invoice creation, payment collection, and late-payment reminders on a set schedule. Simpler than Chargebee or Stripe Billing—suited for service businesses with straightforward repeat billing rather than complex usage models .

- **[Recurly](https://recurly.com/)**  
  Subscription billing focused on involuntary churn reduction through ML-driven dunning and retry optimization. Strong for B2C and consumer subscriptions with high card failure rates.

- **[Zuora](https://www.zuora.com/)**  
  Enterprise subscription billing for complex hybrid and consumption models, with deep ERP integration and revenue recognition. Typically six-figure annual contracts with multi-month implementations.

- **[Maxio](https://www.maxio.com/)**  
  Billing and financial operations platform combining subscription management with SaaS metrics and revenue recognition; positioned for B2B SaaS scaling beyond basic Stripe Billing.

- **[QuickBooks Online](https://quickbooks.intuit.com/)**  
  Accounting platform with recurring invoice templates and automatic payment reminders; suited for small businesses already using QuickBooks for bookkeeping.

- **[Wave](https://www.waveapps.com/)**  
  Free accounting software with recurring invoice capabilities for freelancers and very small businesses; limited compared to dedicated billing platforms.

## Open-Source GitHub Projects

- **[Flexprice](https://pkg.go.dev/github.com/flexprice/flexprice)**  
  Commercial open-source (AGPLv3 core, enterprise edition for remaining features) metering and billing platform for developers. Handles **usage-based, credit-based, and hybrid pricing**—ingest usage events via SDKs, define meters, and generate invoices with proration, overages, and credit application. Composable with existing payment processors (Stripe, Chargebee) rather than replacing them. Includes credit grants, per-customer plan overrides, and real-time usage dashboards. Self-hostable with no vendor lock-in .

- **[OpenMeter](https://pkg.go.dev/github.com/openmeterio/openmeter)**  
  Apache-2.0 open-source **real-time metering and billing engine** for AI, agentic, and DevTool monetization. Ingests events in CloudEvents format, defines meters with flexible aggregations (SUM, COUNT, AVG), and generates invoices from metered usage with tiered or flat-fee pricing. Includes usage limits/entitlements, prepaid credits, customer portal, and **LLM cost tracking** for AI token usage. Architecture uses PostgreSQL for billing data, ClickHouse for usage aggregation, and Kafka for event ingestion. Docker Compose quickstart available .

- **[Member-console](https://pkg.go.dev/git.coopcloud.tech/wiki-cafe/member-console)**  
  AGPL-3.0 self-hosted membership and billing console for organizations offering paid hosted services. **Stripe is the billing execution engine**—the console mirrors products, prices, customers, and subscriptions via webhooks and never holds card data. Adds OIDC identity, entitlement resolution to numeric limits, plan ladders for upgrades/downgrades, and integrations for Discourse and FedWiki. **Status**: Pre-production—"feature-complete for first service tiers, but not yet a hardened, turnkey deployment" .

### Additional Strong Open-Source Options

- **myEasyCompta (WordPress plugin)** — GPLv2+ invoicing, accounting, and quote plugin for WordPress with a **Recurring Invoices addon** (paid) that generates invoices at configurable intervals and emails them to clients. The core plugin is free and self-hosted; recurring functionality requires the commercial addon . Not a standalone billing engine—WordPress-bound.
- **GitHub topic: recurring-billing** — Community projects including usage-based billing engines and Laravel billing packages; quality and maturity vary widely. Evaluate before relying on any for production.

**Frameworks for building custom systems**: For **usage-based or hybrid billing**, **Flexprice** (developer-first, composable with existing processors) or **OpenMeter** (real-time metering with ClickHouse/Kafka backend) are the primary open-source choices . For a **Stripe-based membership platform**, **member-console** demonstrates the webhook-mirroring pattern with entitlements, but requires production hardening . For **WordPress-based small business invoicing**, **myEasyCompta** with the recurring addon covers basic repeat billing . None of these replace Chargebee's tax compliance, revenue recognition, or 480+ billing scenarios .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Recurring invoicing vs. subscription billing engines**: Xero and FreshBooks generate scheduled invoices from templates—useful for service retainers, but not designed for usage metering, complex proration, or subscription lifecycle automation . Stripe Billing, Chargebee, and Zuora are billing engines with deeper subscription logic. Flexprice and OpenMeter add usage-based metering on top .
- **Open-source billing assumes you have payments and tax handled**: Flexprice and OpenMeter generate invoices but do not process payments or calculate VAT/sales tax—you integrate a payment processor and tax service separately . Chargebee and Zoho offer native tax handling; Stripe Billing leaves tax compliance to you .
- **Maturity varies**: Member-console is explicitly pre-production . myEasyCompta's recurring functionality requires a paid addon . Flexprice is open-core (AGPLv3 with enterprise edition) . OpenMeter is Apache-2.0 . Evaluate licensing and maintenance status before committing.
- **Xero recurring invoice limitations are documented**: Attachments don't copy to generated invoices, inventory price changes don't flow through, and delivery addresses require manual entry per invoice .

---

**Made for SaaS founders, finance teams, and developers evaluating recurring billing and invoicing infrastructure.**  
Let's be honest about where open-source billing covers the workflow—and where it doesn't.

# 07 — Technical / Operational Assessment

- **Idea ID:** IDEA-20260708-GREEKO
- **Version:** v1 · **Last Updated:** 2026-07-08 · **Stage:** 5

> For a physical-goods reseller, "technical" = **operations, logistics, compliance, and commerce stack** — not software engineering. The good news: this is **low technical risk**. The bad news: low technical risk means **no technical moat** — anyone can replicate the stack in a weekend. [FACT]

## Commerce stack (off-the-shelf)
- **Storefront:** Shopify (fastest) or WooCommerce. LT + EN, EUR, local payment (bank links, cards, Apple/Google Pay). [EST]
- **Marketplaces:** Pigu.lt listing/integration for reach. [EST]
- **Payments:** Stripe / local PSP (Paysera, Montonio) for LT bank redirects. [EST]
- **Analytics/marketing:** GA4, Meta/TikTok pixels, Klaviyo/email. [EST]
- **Build effort:** days–weeks; **~€0 dev moat.** [EST]

## Supply chain & logistics
- **Sourcing:** direct from Greek brands/wholesalers; negotiate MOQs, wholesale price, and — critically — **exclusivity terms**. [EST]
- **Import:** intra-EU, **no customs/duties**; standard freight/courier from Greece. [FACT]
- **Fulfilment:** start self-fulfil from home/small unit; move to a LT **3PL** as volume grows. [EST]
- **Warehousing:** small; but cosmetics need **temperature/shelf-life control** and stock rotation (FEFO). [EST]
- **Returns/reverse logistics:** EU consumer distance-selling rules require easy returns — a cost centre. [FACT]

## Regulatory / compliance (the real "technical" work)
- **EU Cosmetics Regulation (EC) 1223/2009:** every product needs an EU **Responsible Person**, **CPNP notification**, a **Product Information File**, a safety assessment, and compliant labeling. [FACT]
- **Key question:** for resold brands, the **manufacturer's RP/CPNP usually already covers** intra-EU sale — confirm per SKU. For a **private label**, *you* become the Responsible Person and inherit the full compliance/testing burden and cost. [FACT]
- **Labeling:** ingredient/INCI, warnings, and often **national-language** consumer info for LT. [EST]
- **Other:** GDPR for customer data, e-commerce/consumer-rights law, cosmetics claims rules (no unsubstantiated "medical" claims). [FACT]

## Security / trust
- Standard PCI-compliant payments (handled by PSP), GDPR data handling, and **anti-counterfeit provenance** (buyers worry about fakes on marketplaces — a genuine trust asset if you can prove authorised sourcing). [EST]

## Scalability (operational)
- **Poor.** Growth is **inventory- and cash-bound and geographic**: more revenue needs more stock, more SKUs, more markets (each with its own language/tax/logistics). No software-style zero-marginal-cost scaling. [FACT]

## Estimates
| Dimension | Estimate | Tag |
|---|---|---|
| Build time (store live) | 2–6 weeks | [EST] |
| Technical risk | **Low** | [EST] |
| Operational complexity | **Medium** (inventory, 3PL, compliance, returns) | [EST] |
| Infra/tooling cost | ~€50–300/mo (Shopify + apps + email) | [EST] |
| "AI cost" | ~€0 — negligible AI role | [FACT] |
| Compliance cost (resale) | Low–med (verify RP/CPNP) | [EST] |
| Compliance cost (private label) | **High** (RP, testing, PIF per SKU) | [EST] |

## Findings · Risks · Opportunities · Recommendations
- **Findings:** trivially buildable, hence no technical differentiation; the real operational work is **compliance + logistics + working-capital discipline**. [FACT]
- **Risks:** expiry/shelf-life write-offs; returns cost; per-SKU compliance gaps. [EST]
- **Opportunities:** authenticity/provenance as a trust feature; 3PL to stay asset-light. [EST]
- **Recommendations:** verify RP/CPNP coverage before buying any stock; stay self-fulfil until repeat-rate proven. [EST]

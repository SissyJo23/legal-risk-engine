# Envictica Enterprise Commercial Licensing & Pricing Schedule (`COMMERCIAL_MODEL.md`)

**Document Control:** `ENV-COM-2026-V1`  
**Classification:** Enterprise Commercial Specification & Acquisition Diligence  
**Authority:** Envictica Fiduciary Engineering & Commercial Advisory Committee  
**Target Systems:** `circuit-breaker`, `legal-risk-engine`, `api.envictica.com`  

---

## 1. Commercial Philosophy & Value Architecture

Envictica decouples generative legal AI workflows from enterprise liability. In enterprise legal-tech and corporate governance, software pricing is fundamentally linked to **risk elimination**, **statutory compliance**, and **operational velocity**.

Traditional seat-based SaaS models fail in autonomous and agentic AI environments because compute, review volume, and token velocity are decoupled from human headcount. Envictica employs a **Dual-Plane Commercial Architecture**:

```
┌────────────────────────────────────────────────────────────────────────┐
│                   Dual-Plane Value & Distribution Engine               │
├────────────────────────────────────┬───────────────────────────────────┤
│    Air-Gapped Developer Wedge      │  Enterprise Control & Policy Plane│
│        (@envictica/runtime)        │       (Circuit Breaker Engine)    │
│                                    │                                   │
│  - Open-core frictionless adoption │  - Cryptographic policy gating    │
│  - Zero API key dependencies       │  - Tamper-evident audit ledgers   │
│  - Bottom-up developer ubiquity    │  - Institutional SLA & compliance │
└────────────────────────────────────┴───────────────────────────────────┘
```

---

## 2. Licensing Tiers & Rate Schedule

| Tier | Deployment Model | Target Audience | Base Fee | Usage & Overage Rates | Service Level (SLA) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Developer Wedge** *(Community / Open-Core)* | Self-Hosted / Local Appliance | Individual developers, OSS contributors, prototype builders | **$0 / Free** | Unlimited local AST evaluations; zero cloud egress | Community / GitHub Issues |
| **Professional Fiduciary** | Cloud Managed (`api.envictica.com`) | Boutique law firms, boutique legal-tech startups, IP teams | **$750 / mo** | Includes 100,000 evaluated clauses/mo; **$0.0025** per additional clause | 99.9% Availability (Business Hours Support) |
| **Enterprise Policy Engine** | Hybrid / Dedicated VPC Enclave | AmLaw 200 firms, global corporate counsel, financial institutions | **$2,500 / mo** *(Annual Commitment)* | Includes 500,000 evaluated clauses/mo; **$0.0018** per additional clause | 99.95% Availability (<15m Critical Incident SLA) |
| **Sovereign Air-Gap Appliance** | Dedicated On-Premises / Air-Gapped Cloud | Defense contractors, sovereign entities, regulated tier-1 banks | **Custom Enterprise Contract** *($65k–$250k/yr)* | Custom capacity blocks, dedicated cryptographic HSM notarization | 99.99% Availability (24/7 Dedicated Support & Named TAM) |

---

## 3. Metering Metrics & Value Units

Envictica’s usage billing is measured strictly via non-invasive, cryptographically verified execution vectors:

1. **Clause Interception & Evaluation Vector (CIEV):**
   * A single CIEV represents one complete policy evaluation pass through the deterministic AST syntax checker and rule engine.
   * Standard batch contracts (averaging 35–120 clauses) consume between 35 and 120 CIEVs per ingest.
2. **Cryptographic Audit Notarization Record (CANR):**
   * Every fail-closed interception or certified pass generates an ECDSA P-256 cryptographically signed receipt chained into the tamper-evident PostgreSQL/Neon audit ledger.
   * Included at zero marginal cost in all paid tiers.
3. **Zero-PII Assurance:**
   * Metering telemetries transmit only the rule evaluation hash (`SHA-256`), execution latency (`ms`), and evaluation decision (`PASS` / `INTERCEPT`). No contract text or client data is ever ingested into billing meters.

---

## 4. Enterprise Feature Entitlement Matrix

| Capability | Developer Wedge | Professional | Enterprise Policy Engine | Sovereign Air-Gap |
| :--- | :---: | :---: | :---: | :---: |
| **Deterministic AST Policy Parsing** | ✅ | ✅ | ✅ | ✅ |
| **Fail-Closed Execution Gate** | ✅ | ✅ | ✅ | ✅ |
| **Local Regex & Zod Schema Guard** | ✅ | ✅ | ✅ | ✅ |
| **Neon / PostgreSQL Audit Ledger** | ❌ | Shared Cluster | Dedicated Schema | Air-Gapped / BYODB |
| **Cryptographic Notarization (ECDSA-P256)**| ❌ | ✅ | ✅ | ✅ (HSM / KMS) |
| **Multi-Tenant SSO & RBAC (SAML/Okta)** | ❌ | ❌ | ✅ | ✅ |
| **SOC 2 Type II & ISO 27001 Package** | ❌ | Standard Attestation | Complete Vendor Package | Custom Audit Access |
| **Custom Policy Rule Builder** | ❌ | Up to 10 Custom Rules | Unlimited Custom Rules | Unlimited / Air-Gapped |
| **Dedicated Technical Account Manager** | ❌ | ❌ | ✅ | Dedicated Fiduciary Eng |

---

## 5. Enterprise Service Level Agreement (SLA) & Remedies

For **Enterprise** and **Sovereign** customers, Envictica provides contractually guaranteed operational performance:

### 5.1 Latency Overhead Guarantee
* **Core Runtime Guarantee:** The local execution wedge (`@envictica/runtime`) guarantees an evaluation latency of **`< 3.2ms`** per clause at p95.
* **Control Plane API Latency:** For managed API invocations (`api.envictica.com`), p99 round-trip gateway latency is guaranteed **`< 45ms`**.

### 5.2 Uptime Availability & Service Credits
Monthly Uptime Percentage is calculated across calendar billing cycles:

$$\text{Uptime Percentage} = \frac{\text{Total Minutes in Month} - \text{Downtime Minutes}}{\text{Total Minutes in Month}} \times 100$$

* **99.95% – 100%:** Standard operating performance (0% Credit).
* **99.00% – 99.94%:** 10% Service Credit applied to next monthly invoice.
* **95.00% – 98.99%:** 25% Service Credit applied to next monthly invoice.
* **< 95.00%:** 50% Service Credit applied to next monthly invoice.

---

## 6. Corporate & Acquisition Value Drivers

For technical acquirers, venture partners, and strategic corporate acquirers, Envictica’s commercial structure is optimized for institutional due diligence:

* **High Net Revenue Retention (NRR):** Because usage scales organically with enterprise AI adoption ($0.0018/clause audited), revenue expands automatically as autonomous agent workloads multiply across the enterprise.
* **Near-Zero Marginal Infrastructure Cost:** The local evaluation wedge runs on the customer's hardware; Envictica's central infrastructure stores only cryptographically compressed metadata and verification digests, preserving gross margins above **88%**.
* **High Defensibility & Sticky Invariant Rules:** Once Envictica’s deterministic policy constraints are embedded into corporate governance workflows, switching costs are substantial due to audit compliance and statutory governance history.

---

## 7. Commercial Contact & Licensing Desk

To execute master service agreements, schedule technical architecture reviews, or request enterprise trial licenses:

* **Enterprise Licensing Desk:** [licensing@envictica.com](mailto:licensing@envictica.com)
* **General Enterprise Inquiries:** [enterprise@envictica.com](mailto:enterprise@envictica.com)
* **Security & Diligence Data Room:** Available upon bilateral NDA execution.

---

*© 2026 Envictica Fiduciary Systems. All rights reserved. Registered Enterprise Commercial Specification.*

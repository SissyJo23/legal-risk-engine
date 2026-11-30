# Envictica Legal Risk Engine: Air-Gapped Developer Wedge & Legal AI Runtime

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Runtime: Node.js](https://img.shields.io/badge/Runtime-Node.js%2018%2B-green.svg)](https://nodejs.org/)
[![Docker Ready](https://img.shields.io/badge/Deployment-Docker%20Air--Gapped-blue.svg)](Dockerfile)
[![Policy Firewall](https://img.shields.io/badge/Fiduciary%20Gate-Circuit%20Breaker-crimson.svg)](https://github.com/sissyjo23/Circuit_Breaker)
[![Documentation](https://img.shields.io/badge/Docs-api.envictica.com-00f5d4.svg)](https://api.envictica.com/)

> **A zero-dependency, air-gapped developer runtime for assessing legal AI risk, verifying citations, and calculating statutory exposure.**  
> Native policy orchestration and sub-3.2ms fail-closed protection are powered by the [`Circuit_Breaker`](https://github.com/sissyjo23/Circuit_Breaker) enterprise policy gate.

---

## 🏛️ The Envictica Ecosystem Architecture

Envictica decouples runtime risk evaluation from enterprise policy enforcement via a dual-plane architecture:

```
                  [ Legal LLM / Agent Output ]
                               │
                               ▼
        ┌──────────────────────────────────────────────┐
        │   legal-risk-engine (Open-Core Developer Wedge)│
        │   ────────────────────────────────────────── │
        │   • Local Citation Extraction & Verification │
        │   • Statutory Deadline & Risk Scoring Matrix │
        │   • Air-Gapped Zero-Dependency Parser        │
        └──────────────────────┬───────────────────────┘
                               │
                               ▼
        ┌──────────────────────────────────────────────┐
        │   Circuit_Breaker (Enterprise Policy Gate)   │
        │   ────────────────────────────────────────── │
        │   • < 3.2ms Deterministic Execution Firewall │
        │   • Zero-Knowledge PII Boundary Protection   │
        │   • Cryptographic Proof & Malpractice Ledger │
        └──────────────────────┬───────────────────────┘
                               │
                   ┌───────────┴───────────┐
                   │                       │
           [Policy Passed]         [Violation Tripped]
                   │                       │
                   ▼                       ▼
           ✅ Verified Output      🚨 CIRCUIT TRIPPED
           (Client DMS / PMS)      • Execution Halted
                                   • SHA-256 Audit Trail
                                   • Human Counsel Quarantine
```

### Component Roles & Repository Mapping

| Component | Repository | Role | Access Model |
| :--- | :--- | :--- | :--- |
| **Legal Risk Engine** | [`legal-risk-engine`](https://github.com/sissyjo23/legal-risk-engine) | **Open-Core Runtime Wedge:** Standalone local risk assessment, citation scoring, and deadline verification. | Open Source (Apache 2.0) |
| **Circuit Breaker** | [`Circuit_Breaker`](https://github.com/sissyjo23/Circuit_Breaker) | **Enterprise Policy Firewall:** Microsecond (<3.2ms) fail-closed execution halt, hash-chained audit ledger, and PII egress boundary. | Enterprise Monorepo |
| **Control Plane** | [`sissyjo23.github.io`](https://sissyjo23.github.io) | **Enterprise Admin Console:** Real-time firm telemetry, audit log verification, and policy administration. | SaaS / On-Prem |

---

## ⚡ Core Capabilities

- **Air-Gapped & Zero Dependencies:** Operates inside firm VPCs or air-gapped container networks without sending prompt telemetry to third-party endpoints.
- **Sub-Millisecond Heuristic Evaluation:** Extracts legal citations, checks statutory jurisdictional rules, and evaluates risk before model output reaches downstream systems.
- **Turnkey Policy Escalation:** Seamlessly pipes evaluation payloads into `@envictica/circuit-breaker` for enterprise-grade execution containment.
- **Dockerized Deployment:** Pre-configured Docker container ready for Kubernetes clusters or edge inference nodes.

---

## 🚀 Quick Start

### 1. Installation

```bash
git clone https://github.com/sissyjo23/legal-risk-engine.git
cd legal-risk-engine
npm install
```

### 2. Standalone Execution

```bash
# Start the local assessment server
npm start
```

### 3. Integrated Enterprise Pipeline with Circuit Breaker

Pair `legal-risk-engine` with [`Circuit_Breaker`](https://github.com/sissyjo23/Circuit_Breaker) to enforce hard enterprise stop thresholds:

```typescript
import { evaluateLegalRisk } from './src/engine';
import { CircuitBreaker, FiduciaryPolicy } from '@envictica/circuit-breaker';

// Initialize the L4 Circuit Breaker policy gate
const breaker = new CircuitBreaker({
  policy: FiduciaryPolicy.STRICT_COMPLIANCE,
  maxLatencyMs: 3.2,
  zeroPIIEgress: true,
  onTrip: (violation) => {
    console.error(`🚨 Execution halted by Circuit Breaker: ${violation.reason}`);
  }
});

// Step 1: Run risk engine evaluation
const riskAssessment = await evaluateLegalRisk({
  text: llmResponseText,
  jurisdiction: 'US-FED'
});

// Step 2: Pass through Circuit Breaker firewall
const gateDecision = await breaker.evaluate({
  inputContext: promptContext,
  generatedOutput: riskAssessment.sanitizedOutput,
  riskScore: riskAssessment.score
});

if (gateDecision.passed) {
  // Safe to dispatch to firm Document Management System (DMS)
  await dispatchToDMS(gateDecision.verifiedPayload);
} else {
  // Quarantined with cryptographic audit receipt
  await quarantineForReview(gateDecision.auditReceipt);
}
```

---

## 📦 Repository Structure

```
legal-risk-engine/
├── src/
│   ├── engine.js           # Core evaluation & scoring logic
│   ├── parsers/            # Citation & statutory deadline parsers
│   └── server.js           # Local HTTP microservice endpoints
├── Dockerfile              # Production air-gapped container specification
├── docker-compose.yml      # Local orchestration with mock inference agent
└── package.json            # Node runtime manifest
```

---

## 🔗 Related Resources

- **Enterprise Policy Gate:** [Envictica Circuit_Breaker](https://github.com/sissyjo23/Circuit_Breaker)
- **Live Platform & Console:** [https://api.envictica.com/](https://api.envictica.com/)
- **Documentation & Benchmarks:** [Envictica Docs Portal](https://sissyjo23.github.io)

---

## 📄 License & Commercial Inquiries

Licensed under the [Apache License, Version 2.0](LICENSE).  
For enterprise pilot licensing, on-premises air-gapped deployments, and SLA support, contact [enterprise@envictica.com](mailto:enterprise@envictica.com).

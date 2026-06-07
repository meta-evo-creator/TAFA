# TAFA: Tripartite Authority-Function Architecture

**AI Governance Agent for Public Hospitals**

---

## Overview

TAFA (Tripartite Authority-Function Architecture) is a governance architecture for AI agents operating within public hospitals and similar institutional settings. It draws on the **Functional Separation of Powers** theory (Chen Guoquan, Zhejiang University) — a Chinese political science framework recognized as a landmark concept of 2024 — and maps it onto AI system architecture.

Core insight: **The same institutional logic that governs human organizations (separation of decision-making, execution, and oversight) can and should govern AI behavior.**

---
## The Three Layers

| Layer | Chinese Equivalent | Principle | Core Mechanism |
|-------|-------------------|-----------|----------------|
| **Rule Layer** ⚖️ | 权层 | Rule-makers do not execute | Policy-as-Code, centralized governance control plane |
| **Execution Layer** ⚙️ | 能层 | Executors do not make rules | Constrained Agent execution, Separation of Intelligence from Authority |
| **Audit Layer** 🔍 | 审层 | Auditors do not participate in execution | Audit-as-Code, heterogeneous model cross-verification |

### Rule Layer (权层)
Converts regulations, industry standards, and institutional policies into runtime-executable policy rules. A centralized governance control plane replaces hard-coded guardrails in individual agents.

- Policy-as-Code
- Risk-level-adaptive strategy configuration
- Centralized governance control plane (Gartner: centralized control planes replace hard-coding as key to Agent project success)

### Execution Layer (能层)
AI agents operate within policy boundaries defined by the Rule Layer. The Separation of Intelligence from Authority principle — LLMs propose actions, deterministic gate controls authorize them — prevents agency drift.

- MCP/A2A protocol for tool invocation
- Least-privilege skill loading
- Human-in-the-Loop approval gates

### Audit Layer (审层)
Continuous real-time auditing replaces periodic compliance checks. Heterogeneous model cross-verification ensures audit independence — if the primary model and audit model produce conflicting results, an alert is triggered.

- Audit-as-Code
- Risk-tiered verification (100% for high-risk clinical decisions, sampling for low-risk tasks)
- Closed-loop feedback to Rule Layer

---
## Institutional Alignment

The public hospital governance structure under China's **Party Committee-led Hospital Director Responsibility System** (2018) exhibits deep institutional isomorphism with TAFA:

- **Party Committee** (triple-major decisions) → **Rule Layer**
- **Hospital Director** (administration & execution) → **Execution Layer**
- **Discipline Inspection Commission** (oversight) → **Audit Layer**

TAFA digitizes the governance logic already embedded in public hospital institutions — it does not impose an external framework.

---
## Policy Foundation

Three policy pillars form the regulatory basis for TAFA deployment (2025-2026):

1. **NHCC 24-Article Guidelines** (Nov 2025) — tiered management, penetrating supervision, 2027→2030 roadmap
2. **CAC's First AI Agent Regulation** (May 2026) — three-level decision authority system, highest risk level for healthcare
3. **40+ Institution Expert Consensus on AI Governance** (2026) — tiered management, graded access, kill-switch mechanisms, responsibility allocation

---
## Relation to Prior Work

TAFA is not the first to apply separation-of-powers thinking to AI agents:

- **AgentCity** (arXiv 2604.07007, Ruan & Zhang, Apr 2026) — blockchain-based separation of powers for open Agent economies. Addresses cross-organizational Agent coordination.
- **PEA Model** (arXiv 2604.23646, Xiang, Apr 2026) — Policy-Execution-Authorization with cryptographic capability tokens for goal integrity. Addresses AI safety alignment.

TAFA's distinct focus: **Intra-organizational AI governance** — a lightweight, blockchain-free architecture for single-system deployment.

---
## Comparative Advantage

| Framework | Strength | Gap |
|-----------|----------|-----|
| **EU AI Act** | Comprehensive compliance system | Product-market-entry logic cannot govern dynamic Agent behavior |
| **NIST AI RMF** | Flexible process methodology | 84% hospitals have AI committees, only 12% implement formal frameworks |
| **TAFA** | Institutional alignment + architecture-embedded governance | Theory only — not yet validated in clinical deployment |

---
## Status

**✅ Core concept architecture — defined**
**⏳ Clinical deployment validation — next phase**
**⏳ Cross-cultural transferability — to be studied**

The core governance mechanism has completed a 6-month trial in a discipline inspection AI assistance system (compliance rate: 68.3% → 97.4%). The full three-layer architecture has not yet been deployed in clinical diagnostic scenarios.

---
## How to Cite

**Chinese:**
石冰. 基于权能三分架构（TAFA）的公立医院AI治理智能体研究[J/OL]. 2026.

**English (arXiv pending):**
Shi B. TAFA: Tripartite Authority-Function Architecture for AI Governance Agents in Public Hospitals[J/OL]. arXiv, 2026. (arXiv ID pending)

**Contact:** shibing@mail.sysu.edu.cn

---
## License

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

This work is licensed under a [Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png

---
## Repository Structure

```
TAFA/
├── README.md           # This file
├── paper_en.md         # Full paper (English)
├── paper_zh.md         # Full paper (Chinese)
└── LICENSE             # CC BY-NC 4.0
```

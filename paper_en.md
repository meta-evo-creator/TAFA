# TAFA: Tripartite Authority-Function Architecture for AI Governance Agents in Public Hospitals

**Author:** Bing Shi  
**Affiliation:** Discipline Inspection Office / Supervision Office, The First Affiliated Hospital, Sun Yat-sen University; Guangdong Society of Organ Medicine and Technology

---

## Abstract

**Objective:** As LLM-driven AI agents evolve from assistive tools to autonomous actors in healthcare, traditional model-centric governance frameworks prove inadequate for the emerging "governing actions" paradigm. This study proposes TAFA, an AI governance agent architecture tailored to China's public hospital governance structure.

**Methods:** Drawing on Professor Chen Guoquan's Functional Separation of Powers theory (decision-making, execution, and oversight separation) and state-of-the-art AI agent governance engineering practices (Policy-as-Code, centralized governance control plane, Audit-as-Code), we propose the Tripartite Authority-Function Architecture (TAFA). International frameworks including the EU AI Act, NIST AI RMF, and OECD AI Principles are comparatively analyzed.

**Results:** TAFA comprises three layers — the Rule Layer implements Policy-as-Code as a centralized governance control plane encoding regulations into runtime-executable policies; the Execution Layer realizes constrained agent execution following the "Separation of Intelligence from Authority" principle; the Audit Layer operationalizes Audit-as-Code for continuous AI assurance through independent verification. The public hospital governance structure under China's "Party Committee-led Hospital Director Responsibility System" exhibits deep institutional isomorphism with TAFA's tripartite structure. Three policy pillars—NHCC 24-Article Guidelines (Nov 2025), CAC's first AI Agent Regulation (May 2026), and the 40-institution Expert Consensus (2026)—collectively provide the regulatory foundation.

**Conclusion:** TAFA establishes the first systematic integration of Chinese political science theory (Functional Separation of Powers) with AI agent governance engineering, proposing the "Classification-Separation-Layering" principle for public hospital AI governance.

**Keywords:** Tripartite Authority-Function Architecture; TAFA; Functional Separation of Powers; Public Hospitals; AI Governance Agent; Digital Discipline Inspection

---

## 1 Introduction

The rapid advancement of AI is reshaping healthcare. LLM-driven AI agents have evolved from assistive tools into autonomous actors with perception, reasoning, and execution capabilities. Tsinghua University's "Agent Hospital" (the world's first AI hospital) deploys 42 AI physicians across 21 specialties, covering over 300 diseases with 93% reported diagnostic accuracy. Gartner predicts 33% of enterprise software will integrate agentic AI by 2028, while McKinsey estimates autonomous AI could generate $2.6-4.4 trillion in annual economic value.

On May 8, 2026, China's Cyberspace Administration (CAC), jointly with the NDRC and MIIT, released the country's first dedicated AI Agent regulation (Document S019). This policy introduced a tiered governance framework, a three-level decision authority system, and an AIP interconnect protocol standard. It has been widely interpreted as a paradigm shift from "governing models" to "governing actions." However, existing frameworks remain model-centric, lacking a systematic architecture for governing agentic behavior.

Public hospitals, as the primary arena for AI deployment in China, offer a unique governance foundation. The "Party Committee-led Hospital Director Responsibility System" established by the Central Committee in 2018 inherently embodies a tripartite structure: the Party Committee (decision-making), the Hospital Director (execution), and the Discipline Inspection Commission (oversight). This raises a fundamental research question: **Can the institutional logic of Chinese political governance be mapped onto AI system architecture?**

This paper proposes the **Tripartite Authority-Function Architecture (TAFA)**, grounded in Chen Guoquan's Functional Separation of Powers theory — recognized as the 2024 landmark concept in Chinese political science — and reverse-engineered from emerging AI agent governance engineering practices.

---

## 2 Theoretical Foundation: Functional Separation of Powers and TAFA

### 2.1 Core of Chen Guoquan's Functional Separation of Powers

Professor Chen Guoquan's theory, developed over three decades, centers on the functional separation of decision-making, execution, and oversight powers within a unified system. Unlike Western "separation of powers" as an institutional division, functional separation operates through **functional allocation** — decision-makers, executors, and auditors operate under distinct logics without requiring separate institutions.

The methodological foundation lies in Chen and Zhou Luyao's distinction between two modes of power control: **constraint** (ex-ante rule configuration limiting power boundaries) and **supervision** (ex-post behavioral tracing for accountability). China's political practice has long exhibited a "strong supervision, weak constraint" pattern. Their proposal for a "constraint-supervision balanced" control system directly informs TAFA's design.

### 2.2 From Political Theory to TAFA

TAFA's mapping is not mechanical theoretical transplantation but a **functional mapping** — the structural metaphor from political science provides an analytical framework for AI governance architecture.

| TAFA Layer | Political Equivalent | Core Mechanism | Engineering Reference |
|:-----------|:--------------------|:---------------|:---------------------|
| **Rule Layer** | Decision-making authority | Policy-as-Code, centralized control plane | OpenClaw Gateway, Cybertron |
| **Execution Layer** | Executive authority | Constrained Agent execution, MCP/A2A | OpenClaw Brain→Body, Markus |
| **Audit Layer** | Oversight authority | Audit-as-Code, cross-model verification | HAIRA, Assurance Readiness Score |

Converging evidence from industry and academia — the Governance-Execution-Supervision tri-pillar framework, Multi-Agent Governance's five-pillar framework, and the Policy-as-Code approach — suggests that tripartite architecture is a convergent design pattern for AI agent governance.

---

## 3 Technical Architecture

### 3.1 Rule Layer: Policy-as-Code and Centralized Governance Control Plane

The Rule Layer serves as TAFA's governance hub, encoding regulations, standards, and institutional policies into runtime-executable rules. Core capabilities include rule configuration and versioning, automated policy conflict detection and resolution, runtime policy distribution, risk-level-adaptive strategy adjustment, and emergency kill-switch mechanisms.

Gartner data reveals a critical insight: over 40% of agent projects will be canceled by 2027, with only 10% scaling successfully. The root cause: **hard-coded guardrails replacing centralized governance control planes**. TAFA's Rule Layer implements the centralized control plane approach — a unified governance authority that decouples policy from individual agent implementations.

### 3.2 Execution Layer: Constrained Agent Execution

The Execution Layer operationalizes the **Separation of Intelligence from Authority** principle (OpenClaw Architecture, arXiv 2603.13151): LLMs propose actions (intelligence), but execution is controlled by deterministic gate mechanisms (authority). An agent may request an action, but the gate checks permissions before authorization.

Key engineering mechanisms include MCP/A2A protocol standardization for tool invocation, least-privilege skill loading to prevent privilege escalation, controlled perception-thinking-action loops, and Human-in-the-Loop approval gates at critical decision points.

### 3.3 Audit Layer: Audit-as-Code and Continuous AI Assurance

The Audit Layer transforms auditing from periodic review into continuous, automated assurance. The **Continuous AI Assurance** framework (CAM, PMC 2026) converts governance requirements into technically auditable rules, introducing an Assurance Readiness Score that integrates governance risk with traceability and explainability.

Audit independence is ensured through **heterogeneous model cross-verification**: rather than having an AI audit itself (homogeneity problem), different architectures perform complementary verification. A rules engine may audit LLM decisions, and vice versa.

### 3.4 Three-Layer Interlock

The three layers form a tightly coupled closed loop:
- **Rule → Execution:** Gate boundaries defined through tool allowlists and parameter constraints
- **Execution → Audit:** Structured behavioral audit logs recording every decision trajectory
- **Audit → Rule:** Audit findings trigger policy iteration and rule updates

---

## 4 Public Hospital Context

### 4.1 Institutional Isomorphism

The Party Committee-led Hospital Director Responsibility System (Central Committee, 2018) maps directly to TAFA's tripartite structure:

| Hospital Institution | Governance Role | TAFA Layer |
|:--------------------|:---------------|:-----------|
| Party Committee | Triple-major decisions | Rule Layer |
| Hospital Director | Administration & execution | Execution Layer |
| Discipline Inspection Commission | Oversight & accountability | Audit Layer |

This institutional isomorphism gives TAFA a dual compliance guarantee — alignment at both the technical architecture level and the institutional logic level.

### 4.2 Regulatory Foundation

Three policy pillars (2025-2026) constitute the regulatory foundation:

1. **NHCC 24-Article Guidelines** (Nov 2025): Tiered management, penetrating supervision, 2027→2030 roadmap for basic AI coverage at grassroots hospitals
2. **CAC First Agent Regulation** (May 2026): Three-level decision authority system (user decision / user authorization / autonomous decision), highest risk level for healthcare
3. **40+ Institution Expert Consensus** (2026): Tiered management, graded access, kill-switch mechanism, shared responsibility framework

### 4.3 Digital Discipline Inspection as Audit Layer Practice

Multiple hospitals have already implemented digital oversight systems that align with TAFA's Audit Layer. Guangyuan Hospital's digital oversight platform (128 supervision nodes, 86 alert rules, 30% reduction in petitions) operationalizes the core audit functions. Chongqing Three Gorges Hospital's "Five-Full Five-Weight" intelligent supervision system and Sun Yat-sen University's strengthened oversight of affiliated hospitals demonstrate that Audit Layer digitization at public hospitals is already scalable.

---

## 5 International Comparison

### 5.1 EU AI Act / NIST AI RMF / OECD AI Principles

The **EU AI Act** classifies healthcare AI as high-risk (Annex III), with an August 2026 compliance deadline. Its core logic is product-market-entry — pre-market conformity assessment and post-market surveillance. However, this checkpoint-based approach cannot govern agents whose behavior evolves post-deployment.

The **NIST AI RMF** offers a more flexible process-driven methodology. Yet the data is sobering: 84% of U.S. hospitals have AI governance committees, but only 12% have implemented formal frameworks. 52% of AI agent identities have serious privilege escalation issues. This "framework without execution" gap is TAFA's target problem.

### 5.2 TAFA's Comparative Advantages

1. **Governance object shift:** From "model" to "action" — TAFA's action-centered governance naturally suits agent dynamism
2. **Institutional alignment:** Chinese public hospital governance genes encoded in the architecture itself
3. **Engineering implementability:** Each layer has mature industry reference implementations
4. **Maturity path:** HAIRA's five-level maturity model provides a graduated deployment roadmap

---

## 6 Discussion

### 6.0 Prior Work

TAFA is not the first system to apply separation-of-powers thinking to AI agents. Two concurrent works appeared on arXiv in April 2026:

**AgentCity** (arXiv 2604.07007, Ruan & Zhang) proposes a blockchain-based constitutional governance architecture for open Agent economies. Its legislative layer generates smart contracts through collective voting, and its judicial layer depends on a human governance council. AgentCity addresses cross-organizational Agent coordination but relies on blockchain infrastructure for 50-1000 agent clusters.

**PEA Model** (arXiv 2604.23646, Xiang) proposes a Policy-Execution-Authorization architecture using cryptographic capability tokens for structural goal integrity. In 10,000 adversarial tests, it achieved zero bypass and reduced goal drift attack success from 41.2% to 3.9%. PEA excels at safety alignment but lacks an independent audit/oversight layer.

The relationship: AgentCity addresses open ecosystem governance, PEA addresses AI safety alignment, and TAFA addresses **intra-organizational AI governance** — three distinct dimensions.

### 6.1 Limitations and Critiques

TAFA faces five practical limitations: (1) category risk — political science concepts mapped onto technical systems; (2) incomplete coverage — data governance, algorithmic fairness, and explainability require capabilities beyond the three-layer organizational logic; (3) control-orientation — governance as constraint may suppress innovation without dynamic equilibrium mechanisms; (4) centralized control plane as single point of failure; (5) organizational capability gap — initial deployment requires high talent density.

---

## 7 Conclusion

**Theoretical contributions:** (1) First systematic connection between Chinese political science (Functional Separation of Powers) and AI governance engineering; (2) Separation of Intelligence from Authority as an architectural principle; (3) Audit-as-Code for continuous assurance in healthcare.

**Practical contributions:** (1) An engineering-implementable architecture blueprint — Rule (PaC + centralized control plane), Execution (MCP/A2A + least-privilege loading), Audit (Audit-as-Code + heterogeneous verification); (2) Three policy lines unified under a single compliance framework; (3) "Classification-Separation-Layering" implementation principle.

**Limitations:** TAFA remains a theoretical architecture — clinical validation and cross-cultural transferability studies are the next phase.

---

## References

[1] Huangfu X, Chen G. Self-reform Politics and Functional Separation of Power Theory[J]. Academic Monthly, 2021. (A)
[2] Chen G, Huangfu X. Functional Separation of Powers and the Chinese National Governance System[J]. Political Science Research, 2021. (A)
[3] Chen G. Generalized Government and the Theory of Functional Separation of Powers[M]. Beijing: China Social Sciences Press, 2024. (A)
[4] Chen G. Restraint and Supervision: Two Different Logics of Power Control[J]. Journal of Zhejiang University, 2013. (A)
[5] NHCC et al. Guidelines on Promoting and Regulating AI + Healthcare Applications[S]. Nov 2025. (A)
[6] CAC et al. Implementation Opinions on Standardizing AI Agent Applications and Innovation[S]. May 2026. (A)
[7] Expert Consensus on AI Application and Governance in Medical Institutions (2026)[S]. 40+ Institutions, Apr 2026. (A)
[8] Central Committee of the CPC. Party Committee-led Hospital Director Responsibility System[S]. 2018. (A)
[9] China Academy of Information and Communications Technology. AI Governance Research Report[R]. Feb 2026. (A)
[10] Ruan A, Zhang X. AgentCity: Constitutional Governance for Autonomous Agent Economies via Separation of Power[EB/OL]. arXiv: 2604.07007, 2026. (A)
[11] Xiang R. Structural Enforcement of Goal Integrity in AI Agents via Separation-of-Powers Architecture (The PEA Model)[EB/OL]. arXiv: 2604.23646, 2026. (A)
[12] OpenClaw Architecture: Separation of Intelligence from Authority[EB/OL]. arXiv: 2603.13151, 2026. (A)
[13] Audit-as-Code: Policy-as-Code Framework for Continuous AI Assurance[EB/OL]. PMC, 2026. (B)
[14] Governing Autonomous AI Agents with Policy-as-Code[EB/OL]. SSRN, 2025. (A)
[15] AI Agent Governance: Five Essential Architectural Capabilities[EB/OL]. SpiralScout, 2026. (A)
[16] Multi-Agent AI Governance — Coordination Risks and Distributed Accountability[EB/OL]. Swept.ai, 2026. (A)
[17] AI Agent Architecture Patterns, Challenges, and Governance[EB/OL]. Galileo, Apr 2026. (A)
[18] Advancing Healthcare AI Governance through a Comprehensive Maturity Model[J]. Nature npj, 2025. (A)
[19] AI agent in healthcare: applications, evaluations, and future directions[J]. Nature npj Health Systems, 2026. (A)
[20] OECD. Governing with Artificial Intelligence: 2025 Annual Report[R]. OECD, 2025. (A)
[21] UN AI Advisory Body. Governing AI for Humanity: Final Report[R]. UN, 2025. (A)
[22] WHO. Ethics and Governance of AI for Health: Guidance Document[R]. WHO, 2021. (A)
[23] NIST AI RMF for Healthcare Organizations — Real-Time Controls Needed[EB/OL]. HealthTech Magazine, Mar 2026. (A)
[24] EU AI Act and Medical Devices: SaMD Compliance Guide[EB/OL]. MDxCR, 2026. (A)
[25] U.S. Healthcare AI Governance Frameworks — Complete Guide[EB/OL]. Integral HS, 2026. (A)
[26] Responsible AI Governance in the Public Sector[C]. AAAI/AIES 2025. (A)
[27] AI Governance: A Systematic Literature Review[J]. Springer AI and Ethics, 2024. (A)
[28] Smart Discipline Inspection and Supervision: Systematically Integrated Technology Governance Model[J]. National Social Science Fund Project, 2020. (A)
[29] AI Risk Assessment in Healthcare: Risk Taxonomy and Lifecycle Governance[EB/OL]. AccountableHQ, 2026. (A)
[30] Guangyuan Hospital. Digital Supervision Platform for Clean Hospital Construction[N]. China Net, Nov 2025. (A)
[31] SUN Yat-sen University. Strengthened Oversight of Affiliated Hospitals by Discipline Inspection[N]. 2025. (A)
[32] Navy Medical University. Legal Liability and Ethics of Medical AI: A Three-Tier Responsibility Framework[J]. 2025, 46(8): 977-988. (B)
[33] Wang C. Embedding Regulation: Improving the Medical AI Governance System[N]. Guangming Daily, 2026. (A)
[34] Wang F, et al. Healthcare AI governance through a comprehensive maturity model[J]. Nature npj, 2025. (A)

---

*© 2026 Bing Shi. Licensed under CC BY-NC 4.0.*
*Generated: 2026-06-07 | Approximately 6,500 words (English)*

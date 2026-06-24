# Autonomous Network Levels (ANL) — Telco Context

## 1. What is ANL?

[Autonomous Network Levels (ANL) is a maturity framework defined by TM Forum to measure how autonomous a telecom network's operations are.](https://www.tmforum.org/learn/education/autonomous-network-levels-anl-model/) [It ranges from Level 0 (fully manual) to Level 5 (fully autonomous), analogous to self-driving car autonomy levels.](https://inform.tmforum.org/research-and-analysis/reports/autonomous-networks-exploring-the-evolution-from-level-0-to-level-5) [The standard is grounded in IG1252 (general methodology) and IG1392 (assessment & certification whitepaper).](https://www.tmforum.org/resources/introductory-guide/ig1392-autonomous-networks-levels-assessment-and-certification-whitepaper-v2-0-0/)

---

## 2. ANL Level Definitions

| Level | Name | Description |
|-------|------|-------------|
| **L0** | [Manual](https://www.ciena.com/insights/what-is/What-Is-an-Autonomous-Network.html) | All operations are manual. Monitoring is assisted but decisions and actions are human-driven. |
| **L1** | [Assisted](https://www.innovile.com/resources/insights/what-is-an-autonomous-network-in-telecom/) | System can issue alerts and suggestions, but humans still make decisions and take actions. |
| **L2** | [Partial Autonomy](https://www.bain.com/insights/is-your-telco-winning-the-race-to-autonomous-networks/) | Automated execution under specific, predefined conditions. Human oversight remains required. |
| **L3** | [Conditional Autonomy](https://www.capgemini.com/solutions/autonomous-networks/) | System acts autonomously in defined scenarios. Humans handle exceptions and edge cases. |
| **L4** | [High Autonomy](https://www.fierce-network.com/cloud/telcos-hit-level-4-autonomous-network-milestone-says-tm-forum) | System independently makes decisions and takes actions in most scenarios. Human input only for exceptional cases. |
| **L5** | [Full Autonomy](https://www.tmforum.org/missions/autonomous-networks) | Fully autonomous across all scenarios and conditions. No human supervision required. |

---

## 3. Why ANL Matters for Telco Transformation

- [ANL provides a common language for benchmarking network automation maturity across operators and vendors.](https://www.tmforum.org/learn/education/autonomous-network-levels-anl-model/)
- [It helps telcos prioritize AI/ML investment in operations, including AIOps and closed-loop automation.](https://developer.nvidia.com/blog/how-telcos-build-autonomous-networks-with-agentic-ai/)
- [Higher autonomy levels directly reduce OpEx — China Mobile saved over 3,200 person-years of manual labour at L4.](https://www.telecoms.com/partner-content/china-mobile-accelerates-toward-ai-powered-l4-autonomous-network)
- [ANL underpins 5G and beyond network management strategies for self-organizing and self-optimizing networks.](https://www.rcrwireless.com/20260519/carriers/road-to-level-4-point-solutions-wall-to-wall-autonomy-tm-forum)
- [It is increasingly linked to GenAI and agentic AI use cases in network operations.](https://developer.nvidia.com/blog/how-telcos-build-autonomous-networks-with-agentic-ai/)

---

## 4. Use Cases by ANL Level

### L0 — Manual

[All actions are human-initiated with no automation in place.](https://www.ciena.com/insights/what-is/What-Is-an-Autonomous-Network.html)

| Domain | Use Case Example |
|--------|-----------------|
| Fault Management | [Engineers manually detect alarms via NMS dashboards and dispatch field teams](https://www.capgemini.com/solutions/autonomous-networks/) |
| Performance | [Manual collection of KPIs from network elements via CLI/scripts](https://www.ciena.com/insights/what-is/What-Is-an-Autonomous-Network.html) |
| Configuration | [Manual provisioning of network devices using CLI or vendor GUI](https://www.innovile.com/resources/insights/what-is-an-autonomous-network-in-telecom/) |
| Service | [Manual order fulfillment and activation of SIM/broadband services](https://www.incognito.com/blog/autonomous-service-operations) |

> [79% of telcos (Accenture, 2025) still operate at L0/L1 due to aging BSS/OSS platforms and technical debt.](https://www.fierce-network.com/broadband/accenture-79-telcos-still-level-01-autonomous-networks-maturity)

---

### L1 — Assisted

[System assists humans with alerts, reports, and suggested actions — but humans decide and execute.](https://www.innovile.com/resources/insights/what-is-an-autonomous-network-in-telecom/)

| Domain | Use Case Example |
|--------|-----------------|
| Fault Management | [Automated alarm correlation and root cause suggestions surfaced to NOC engineers](https://www.capgemini.com/solutions/autonomous-networks/) |
| Performance | [Real-time threshold alerts and auto-generated performance reports](https://tupl.com/future-trends-in-intelligent-telco-network-automation/) |
| Configuration | [Template-based configuration wizards with human approval](https://www.innovile.com/resources/insights/what-is-an-autonomous-network-in-telecom/) |
| Service | [Chatbot-assisted customer troubleshooting (tier-1 support)](https://www.incognito.com/blog/autonomous-service-operations) |
| Change Management | [Automated pre-checks before maintenance windows](https://www.bain.com/insights/is-your-telco-winning-the-race-to-autonomous-networks/) |

> [Network change management remains the hardest domain — mean autonomy level of just 1.9 across the industry.](https://www.fierce-network.com/broadband/accenture-79-telcos-still-level-01-autonomous-networks-maturity)

---

### L2 — Partial Autonomy

[System executes predefined tasks automatically; humans monitor and retain control.](https://www.bain.com/insights/is-your-telco-winning-the-race-to-autonomous-networks/)

| Domain | Use Case Example |
|--------|-----------------|
| Fault Management | [Auto-restart of failed network functions (e.g., VNF restart on crash)](https://tupl.com/future-trends-in-intelligent-telco-network-automation/) |
| Performance | [Automated load balancing across cells/links based on thresholds](https://tupl.com/future-trends-in-intelligent-telco-network-automation/) |
| RAN | [Automated antenna parameter adjustment — T-Mobile made 30,000 antenna tweaks during Winter Storm Fern](https://www.fierce-network.com/cloud/telcos-hit-level-4-autonomous-network-milestone-says-tm-forum) |
| Configuration | [Zero-touch provisioning (ZTP) for new network elements](https://redhat.com/en/resources/intelligent-framework-for-networks-overview) |
| Energy | [Scheduled cell sleep/wake cycles during low-traffic hours](https://developer.nvidia.com/blog/how-telcos-build-autonomous-networks-with-agentic-ai/) |

> [84% of operators are currently in L1–L2 and most automation sits in the L2–L3 band.](https://www.bain.com/insights/is-your-telco-winning-the-race-to-autonomous-networks/)

---

### L3 — Conditional Autonomy

[System autonomously monitors, analyzes, and acts within defined domains; humans handle edge cases and approve cross-domain actions.](https://www.capgemini.com/solutions/autonomous-networks/)

| Domain | Use Case Example |
|--------|-----------------|
| Fault Management | [Closed-loop fault detection → diagnosis → auto-remediation within a single domain (core or RAN)](https://www.capgemini.com/solutions/autonomous-networks/) |
| Core Network | [Automated scaling and self-healing of core network functions (e.g., UPF, SMF)](https://tupl.com/future-trends-in-intelligent-telco-network-automation/) |
| RAN | [Coverage and capacity optimization with dynamic parameter tuning](https://developer.nvidia.com/blog/how-telcos-build-autonomous-networks-with-agentic-ai/) |
| Performance | [Predictive maintenance triggering automated config changes before degradation](https://tupl.com/future-trends-in-intelligent-telco-network-automation/) |
| Service Assurance | [Automated SLA monitoring with self-correction for private line services](https://inform.tmforum.org/features-and-opinion/new-tm-forum-project-to-demo-high-value-use-cases-for-level-4-autonomous-networks) |

---

### L4 — High Autonomy

[System handles nearly all scenarios autonomously across multiple domains; humans are only involved in truly exceptional cases.](https://www.tmforum.org/learn/education/autonomous-network-levels-anl-model/)

| Domain | Use Case Example |
|--------|-----------------|
| Cross-domain Fault Management | [Automated fault detection and recovery spanning RAN + core + IP simultaneously](https://inform.tmforum.org/features-and-opinion/new-tm-forum-project-to-demo-high-value-use-cases-for-level-4-autonomous-networks) |
| Private Line Quality Assurance | [End-to-end service quality monitoring and closed-loop correction without human input](https://inform.tmforum.org/features-and-opinion/new-tm-forum-project-to-demo-high-value-use-cases-for-level-4-autonomous-networks) |
| RAN Energy Optimization | [AI-driven predictive cell energy management — Ericsson's certified solution on TDC NET in Denmark](https://www.ericsson.com/en/news/2025/6/tdc-net-and-ericsson-achieves-industry-first-certification-from-tm-forum-of-level-4-autonomy) |
| Network Provisioning | [Intelligent optimal path computation and dynamic resource allocation for new services](https://www.tmforum.org/catalysts/projects/C24.5.756/innovation-pioneer-project-highvalue-scenarios-for-autonomous-networks-level-4) |
| Traffic Optimization | [Real-time predictive traffic rerouting across multiple network domains](https://developer.nvidia.com/blog/how-telcos-build-autonomous-networks-with-agentic-ai/) |
| Self-healing | [Precise root cause analysis triggering automatic service protection and closed-loop recovery](https://inform.tmforum.org/features-and-opinion/new-tm-forum-project-to-demo-high-value-use-cases-for-level-4-autonomous-networks) |

**Real-world operator examples:**
- [**China Mobile** achieved ANL4 in 8 core use cases, delivering 80% reduction in major faults and saving 3,200 person-years of labour and 4 billion kWh of electricity.](https://www.telecoms.com/partner-content/china-mobile-accelerates-toward-ai-powered-l4-autonomous-network)
- [**TDC NET + Ericsson** achieved the first industry-certified Level 4 validation for RAN Energy Efficiency Optimization, in production since May 2024.](https://www.ericsson.com/en/news/2025/6/tdc-net-and-ericsson-achieves-industry-first-certification-from-tm-forum-of-level-4-autonomy)
- [**Telefónica Vivo** reached Level 4 in Network Creation and Planning with 90% efficiency gain in route convergence and 60% reduction in budget approval time.](https://www.tmforum.org/news-insight/newsroom/tm-forum-accelerates-industry-momentum-toward-autonomous-networks)
- [20% of operators have reached L4 in select domains; 35% expect to do so within two years.](https://www.bain.com/insights/accelerating-autonomous-networks-a-reality-check-for-telcos/)

---

### L5 — Full Autonomy

[Level 5 is a fully self-managing network with no human intervention required in any scenario — theoretical and aspirational for most operators.](https://inform.tmforum.org/research-and-analysis/reports/autonomous-networks-exploring-the-evolution-from-level-0-to-level-5)

| Domain | Use Case Example |
|--------|-----------------|
| End-to-end Operations | [Network self-configures, self-heals, self-optimizes across all domains without any human trigger](https://inform.tmforum.org/research-and-analysis/reports/autonomous-networks-exploring-the-evolution-from-level-0-to-level-5) |
| Intent-based Networking | [Operator sets business intent; network autonomously translates and executes at all layers](https://www.tmforum.org/missions/autonomous-networks) |
| Security | [Autonomous threat detection, containment, and recovery with zero human input](https://developer.nvidia.com/blog/how-telcos-build-autonomous-networks-with-agentic-ai/) |
| Service Lifecycle | [Autonomous service design, launch, scaling, and retirement based on demand signals](https://tupl.com/future-trends-in-intelligent-telco-network-automation/) |

> [Google Fiber reportedly targeted L5 for its backbone network by end of 2025, but L5 remains largely aspirational across the industry.](https://www.fierce-network.com/cloud/telcos-hit-level-4-autonomous-network-milestone-says-tm-forum)

---

## 5. Architecture by ANL Level

[The TM Forum Autonomous Networks Technical Architecture (IG1230) defines how each ANL level maps to a distinct stack of capabilities spanning the network layer, OSS/BSS, AI engine, and intent management plane.](https://www.tmforum.org/resources/introductory-guide/ig1230-autonomous-networks-technical-architecture-v1-1-1/) [Each level progressively shifts operational responsibility across five functions — Execution, Awareness, Analysis, Decision, and Intent — from Personnel (P) to System (S).](https://mapyourtech.com/the-six-levels-of-autonomous-networks-l0-to-l5/)

### Capability Responsibility Matrix

[The table below shows how each operational function shifts from human (P) to system (S) as autonomy increases.](https://mapyourtech.com/the-six-levels-of-autonomous-networks-l0-to-l5/)

| Function | L0 | L1 | L2 | L3 | L4 | L5 |
|----------|----|----|----|----|----|----|
| [Execution](https://mapyourtech.com/the-six-levels-of-autonomous-networks-l0-to-l5/) | P | S | S | S | S | S |
| [Awareness](https://mapyourtech.com/the-six-levels-of-autonomous-networks-l0-to-l5/) | P | P | P/S | P/S | S | S |
| [Analysis](https://mapyourtech.com/the-six-levels-of-autonomous-networks-l0-to-l5/) | P | P | P | P/S | S | S |
| [Decision](https://mapyourtech.com/the-six-levels-of-autonomous-networks-l0-to-l5/) | P | P | P | P/S | S | S |
| [Intent/Experience](https://mapyourtech.com/the-six-levels-of-autonomous-networks-l0-to-l5/) | P | P | P | P | P/S | S |

> P = Personnel (human) &nbsp;|&nbsp; S = System (automated) &nbsp;|&nbsp; P/S = Shared

---

### L0 Architecture — Manual Stack

[At L0, the architecture is a traditional NMS/OSS stack with no automation layer — all intelligence sits with human operators.](https://www.ciena.com/insights/what-is/What-Is-an-Autonomous-Network.html)

```
┌─────────────────────────────────┐
│         Human Operator          │  ← All decisions here
├─────────────────────────────────┤
│     NMS / Element Manager       │  ← Dashboard & CLI access
├─────────────────────────────────┤
│       Network Elements          │  ← RAN, Core, IP, Transport
└─────────────────────────────────┘
```

[Key tools: Network Management System (NMS), Element Management System (EMS), CLI, vendor GUIs.](https://www.nokia.com/bell-labs/bell-labs-consulting/articles/autonomous-networks-what-is-the-current-state-and-how-to-move-forward/) [No feedback loop — faults are detected reactively after impact occurs.](https://www.capgemini.com/solutions/autonomous-networks/)

---

### L1 Architecture — Assisted Stack

[At L1, a basic analytics and alerting layer is added above the NMS to surface recommendations to human operators.](https://www.innovile.com/resources/insights/what-is-an-autonomous-network-in-telecom/)

```
┌─────────────────────────────────┐
│         Human Operator          │  ← Decides & acts
├─────────────────────────────────┤
│   Analytics & Alerting Layer    │  ← Threshold alerts, reports, suggestions
├─────────────────────────────────┤
│     NMS / OSS / BSS             │  ← Data aggregation
├─────────────────────────────────┤
│       Network Elements          │
└─────────────────────────────────┘
```

[Key additions: rule-based alarm correlation engine, KPI dashboards, auto-generated reports, and basic recommendation systems.](https://www.capgemini.com/solutions/autonomous-networks/) [The human operator remains the sole decision-maker and executor.](https://www.innovile.com/resources/insights/what-is-an-autonomous-network-in-telecom/)

---

### L2 Architecture — Partial Automation Stack

[At L2, a policy engine and workflow automation layer enables the system to execute predefined tasks without human triggers.](https://redhat.com/en/resources/intelligent-framework-for-networks-overview)

```
┌─────────────────────────────────┐
│         Human Operator          │  ← Monitors, approves exceptions
├─────────────────────────────────┤
│   Policy Engine / Workflow      │  ← Rule-based auto-execution
│   Automation (e.g. ZTP, ITSM)  │
├─────────────────────────────────┤
│   Analytics & Alerting Layer    │
├─────────────────────────────────┤
│     NMS / OSS / BSS             │
├─────────────────────────────────┤
│       Network Elements          │
└─────────────────────────────────┘
```

[Key additions: Zero-Touch Provisioning (ZTP), runbook automation, ITSM integration, and basic closed-loop execution within a single domain.](https://redhat.com/en/resources/intelligent-framework-for-networks-overview) [Feedback loops are rule-based — if X then Y — with no predictive or learning capability.](https://www.nokia.com/bell-labs/bell-labs-consulting/articles/autonomous-networks-what-is-the-current-state-and-how-to-move-forward/)

---

### L3 Architecture — Conditional Autonomy Stack

[At L3, an AI/ML engine is introduced to enable context-aware, predictive analysis and autonomous action within a defined domain.](https://developer.nvidia.com/blog/how-telcos-build-autonomous-networks-with-agentic-ai/)

```
┌─────────────────────────────────┐
│         Human Operator          │  ← Handles edge cases, cross-domain approvals
├─────────────────────────────────┤
│       AI / ML Engine            │  ← Predictive analytics, root cause analysis
│   (Domain-scoped closed loop)   │  ← MAPE-K: Monitor→Analyze→Plan→Execute
├─────────────────────────────────┤
│   Policy Engine / Workflow      │
├─────────────────────────────────┤
│   NMS / OSS / BSS               │
├─────────────────────────────────┤
│       Network Elements          │
└─────────────────────────────────┘
```

[Key additions: ML-based anomaly detection, predictive maintenance, domain-scoped closed-loop control using the MAPE-K model (Monitor, Analyze, Plan, Execute, Knowledge).](https://inform.tmforum.org/research-and-analysis/proofs-of-concept/full-network-autonomy-through-intent-management-enhanced-observability-knowledge-graphs-and-aiops-driven-closed-loops) [The closed loop operates within a single domain — cross-domain actions still require human approval.](https://www.capgemini.com/solutions/autonomous-networks/)

---

### L4 Architecture — High Autonomy Stack

[At L4, a cross-domain orchestration layer, digital twin, and intent management plane are added to enable system-wide autonomous decision-making.](https://www.tmforum.org/resources/introductory-guide/ig1230-autonomous-networks-technical-architecture-v1-1-1/)

```
┌─────────────────────────────────────────┐
│         Human Operator                  │  ← Intent setting, exceptional cases only
├─────────────────────────────────────────┤
│       Intent Management Plane           │  ← Translates business intent to network actions
├─────────────────────────────────────────┤
│   Cross-Domain AI Orchestrator          │  ← Multi-domain closed-loop, agentic AI
│   + Knowledge Graph + Digital Twin      │  ← Network state simulation & prediction
├─────────────────────────────────────────┤
│   Domain AI Engines (RAN / Core / IP)   │  ← Per-domain MAPE-K closed loops
├─────────────────────────────────────────┤
│   NMS / OSS / BSS (API-first)           │
├─────────────────────────────────────────┤
│       Network Elements                  │
└─────────────────────────────────────────┘
```

[Key additions: intent management APIs (TM Forum TMF921), cross-domain AI orchestrator, knowledge graph for network topology reasoning, and a digital twin for safe autonomous decision simulation before execution.](https://inform.tmforum.org/research-and-analysis/proofs-of-concept/full-network-autonomy-through-intent-management-enhanced-observability-knowledge-graphs-and-aiops-driven-closed-loops) [The digital twin acts as a sandbox — the system tests proposed changes in simulation before applying them to the live network.](https://www.ericsson.com/en/blog/2026/4/network-digital-twin-safe-autonomy) [Agentic AI models coordinate across RAN, core, and IP domains simultaneously to resolve faults and optimize performance.](https://developer.nvidia.com/blog/how-telcos-build-autonomous-networks-with-agentic-ai/)

---

### L5 Architecture — Full Autonomy Stack

[At L5, the intent management plane absorbs all human operational roles — the operator interacts only at the business outcome level.](https://www.tmforum.org/missions/autonomous-networks)

```
┌─────────────────────────────────────────┐
│         Business Outcome Layer          │  ← Operator sets goals, not configs
├─────────────────────────────────────────┤
│       Cognitive Intent Engine           │  ← Self-learns, self-updates intent models
├─────────────────────────────────────────┤
│   Fully Autonomous AI Orchestrator      │  ← All domains, all scenarios, no human trigger
│   + Self-evolving Knowledge Graph       │
│   + Predictive Digital Twin             │
├─────────────────────────────────────────┤
│   Self-managing Network Elements        │  ← Zero-touch at hardware/software layer
└─────────────────────────────────────────┘
```

[Key additions: cognitive intent engine that self-learns and evolves without human reprogramming, a self-updating knowledge graph reflecting real-time network state, and fully autonomous closed loops across all domains and all failure scenarios.](https://inform.tmforum.org/features-and-opinion/introducing-tm-forums-autonomous-network-mission-the-roadmap-to-true-autonomy-in-telecom) [L5 requires the network to handle scenarios it has never encountered before — a level of generalization not yet achieved in production.](https://www.fierce-network.com/cloud/telcos-hit-level-4-autonomous-network-milestone-says-tm-forum)

---

### Architecture Component Summary

[The following components progressively appear as ANL level increases, forming the complete autonomous network stack.](https://www.tmforum.org/resources/introductory-guide/ig1230-autonomous-networks-technical-architecture-v1-1-1/)

| Component | L0 | L1 | L2 | L3 | L4 | L5 |
|-----------|----|----|----|----|----|----|
| [NMS / EMS](https://www.nokia.com/bell-labs/bell-labs-consulting/articles/autonomous-networks-what-is-the-current-state-and-how-to-move-forward/) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [Analytics & Alerting](https://www.capgemini.com/solutions/autonomous-networks/) | — | ✓ | ✓ | ✓ | ✓ | ✓ |
| [Policy / Workflow Automation (ZTP, ITSM)](https://redhat.com/en/resources/intelligent-framework-for-networks-overview) | — | — | ✓ | ✓ | ✓ | ✓ |
| [Domain AI / ML Engine (MAPE-K)](https://inform.tmforum.org/research-and-analysis/proofs-of-concept/full-network-autonomy-through-intent-management-enhanced-observability-knowledge-graphs-and-aiops-driven-closed-loops) | — | — | — | ✓ | ✓ | ✓ |
| [Cross-Domain AI Orchestrator](https://developer.nvidia.com/blog/how-telcos-build-autonomous-networks-with-agentic-ai/) | — | — | — | — | ✓ | ✓ |
| [Knowledge Graph](https://inform.tmforum.org/research-and-analysis/proofs-of-concept/full-network-autonomy-through-intent-management-enhanced-observability-knowledge-graphs-and-aiops-driven-closed-loops) | — | — | — | — | ✓ | ✓ |
| [Digital Twin](https://www.ericsson.com/en/blog/2026/4/network-digital-twin-safe-autonomy) | — | — | — | — | ✓ | ✓ |
| [Intent Management Plane](https://www.tmforum.org/learn/topics/intent-based-automation/) | — | — | — | — | ✓ | ✓ |
| [Cognitive / Self-learning Engine](https://inform.tmforum.org/features-and-opinion/introducing-tm-forums-autonomous-network-mission-the-roadmap-to-true-autonomy-in-telecom) | — | — | — | — | — | ✓ |

---

## 6. Industry Status (as of 2026)

- [TM Forum reports a "significant change" milestone — more operators are validating Level 4 attainment in specific network domains.](https://www.fierce-network.com/cloud/telcos-hit-level-4-autonomous-network-milestone-says-tm-forum)
- [Asian telcos, especially China Mobile, are recognized leaders in autonomous network adoption.](https://www.telecoms.com/partner-content/china-mobile-accelerates-toward-ai-powered-l4-autonomous-network)
- [T-Mobile is advancing toward intent-based networking, framing the network as "a giant agentic AI platform."](https://www.fierce-network.com/cloud/telcos-hit-level-4-autonomous-network-milestone-says-tm-forum)
- [An Accenture study found 79% of telcos are still at L0/L1, with only 22% expecting to reach L4.](https://www.fierce-network.com/broadband/accenture-79-telcos-still-level-01-autonomous-networks-maturity)
- [TM Forum awarded 35 new ANLAV certificates to 21 operators at Innovate Asia 2025, totalling 48 certificates since the programme launched.](https://www.tmforum.org/news-insight/newsroom/tm-forum-accelerates-industry-momentum-toward-autonomous-networks)
- [The ANLET evaluation tool is being enhanced to reduce subjectivity in ANL assessments.](https://www.tmforum.org/learn/education/autonomous-network-levels-evaluation-tool-anlet/)

---

## 7. ANL Assessment & Gap Analysis

### Why Assess?

[ANL gap analysis is the first step for any CSP to systematically plan and prioritize autonomous network implementation.](https://www.tmforum.org/learn/education/autonomous-network-levels-anl-evaluation-methodology/) [TM Forum's ANLET translates the ANL framework into a practical self-assessment tool that telcos can use to evaluate progress, identify capability gaps, and prioritize investments.](https://www.tmforum.org/learn/education/autonomous-network-levels-evaluation-tool-anlet/) [Since ANLET launched in 2024, 45 telcos worldwide have used it, and average maturity levels rose by 1.1 points to 3.7 between 2024 and 2025.](https://inform.tmforum.org/features-and-opinion/telco-industry-further-standardizes-autonomous-network-assessment)

---

### Assessment Approach: 3-Step Process

[The standard approach follows three sequential steps — assess current state, identify gaps, then build a prioritized roadmap.](https://www.bain.com/insights/accelerating-autonomous-networks-a-reality-check-for-telcos/)

```
Step 1: Current State          Step 2: Gap Analysis          Step 3: Roadmap
─────────────────────          ────────────────────          ──────────────
Score each domain              Compare current vs            Prioritize gaps by
across 5 dimensions            target ANL level              business impact &
using ANLET criteria           Identify blockers             feasibility
                               & root causes                 Define initiatives
```

---

### Step 1 — Current State Scoring

[ANLET uses scenario-based questionnaires to assess autonomy maturity across key network domains and operational dimensions.](https://www.tmforum.org/resources/guidebook/gb1059-autonomous-network-level-evaluation-tool-anlet-v1-10/) [Each domain is scored independently — a telco may be at L3 in energy optimization but L1 in change management.](https://www.bain.com/insights/is-your-telco-winning-the-race-to-autonomous-networks/)

**Assessment Dimensions (per domain):**

| Dimension | What is Assessed |
|-----------|-----------------|
| [Fault Management](https://www.capgemini.com/solutions/autonomous-networks/) | Detection speed, diagnosis accuracy, auto-remediation capability, closed-loop recovery |
| [Performance Management](https://tupl.com/future-trends-in-intelligent-telco-network-automation/) | KPI collection, threshold automation, predictive optimization, self-tuning |
| [Configuration Management](https://redhat.com/en/resources/intelligent-framework-for-networks-overview) | Provisioning automation, ZTP maturity, change management, rollback capability |
| [Security Management](https://developer.nvidia.com/blog/how-telcos-build-autonomous-networks-with-agentic-ai/) | Threat detection, automated response, containment speed, autonomous recovery |
| [Service Lifecycle](https://www.incognito.com/blog/autonomous-service-operations) | Order automation, SLA assurance, proactive service management, self-healing |

**Network Domains to Assess:**

| Domain | Typical Current ANL | Industry Leader ANL |
|--------|-------------------|-------------------|
| [RAN](https://www.fierce-network.com/cloud/telcos-hit-level-4-autonomous-network-milestone-says-tm-forum) | L2–L3 | L4 (China Mobile, Ericsson/TDC) |
| [Core Network](https://www.capgemini.com/solutions/autonomous-networks/) | L2–L3 | L4 (China Mobile) |
| [IP / Transport](https://www.bain.com/insights/is-your-telco-winning-the-race-to-autonomous-networks/) | L1–L2 | L3–L4 |
| [OSS / BSS](https://www.infosys.com/iki/perspectives/road-level4-autonomous-networks.html) | L1–L2 | L2–L3 |
| [Energy](https://www.ericsson.com/en/news/2025/6/tdc-net-and-ericsson-achieves-industry-first-certification-from-tm-forum-of-level-4-autonomy) | L2–L3 | L4 (Ericsson/TDC NET) |
| [Change Management](https://www.fierce-network.com/broadband/accenture-79-telcos-still-level-01-autonomous-networks-maturity) | L1 | L2 (industry mean: 1.9) |

---

### Step 2 — Gap Analysis Heatmap

[A domain-by-dimension heatmap is the most effective way to visualize where gaps are largest and where quick wins exist.](https://www.bain.com/insights/is-your-telco-winning-the-race-to-autonomous-networks/)

**Template — Score current ANL (0–5) per cell:**

| Domain | Fault Mgmt | Perf Mgmt | Config Mgmt | Security | Service Lifecycle | **Avg** |
|--------|-----------|----------|------------|----------|------------------|---------|
| RAN | `_` | `_` | `_` | `_` | `_` | `_` |
| Core | `_` | `_` | `_` | `_` | `_` | `_` |
| IP/Transport | `_` | `_` | `_` | `_` | `_` | `_` |
| OSS/BSS | `_` | `_` | `_` | `_` | `_` | `_` |
| Energy | `_` | `_` | `_` | `_` | `_` | `_` |
| Change Mgmt | `_` | `_` | `_` | `_` | `_` | `_` |
| **Avg** | `_` | `_` | `_` | `_` | `_` | `_` |

**Scoring key:**

| Score | Meaning |
|-------|---------|
| [0](https://www.ciena.com/insights/what-is/What-Is-an-Autonomous-Network.html) | Fully manual — no tooling or automation exists |
| [1](https://www.innovile.com/resources/insights/what-is-an-autonomous-network-in-telecom/) | Assisted — alerts and reports exist, humans act |
| [2](https://www.bain.com/insights/is-your-telco-winning-the-race-to-autonomous-networks/) | Partial — predefined automation executes, humans monitor |
| [3](https://www.capgemini.com/solutions/autonomous-networks/) | Conditional — domain-scoped closed loops with AI/ML |
| [4](https://www.fierce-network.com/cloud/telcos-hit-level-4-autonomous-network-milestone-says-tm-forum) | High — cross-domain autonomy, humans only for exceptions |
| [5](https://www.tmforum.org/missions/autonomous-networks) | Full — no human involvement in any scenario |

---

### Step 3 — Gap Prioritization

[Not all gaps are equal — prioritize by the combination of business impact and implementation feasibility.](https://www.bain.com/insights/accelerating-autonomous-networks-a-reality-check-for-telcos/) [Telcos with mature energy efficiency and service assurance automation should use those as anchors to expand into adjacent domains.](https://inform.tmforum.org/features-and-opinion/telco-industry-further-standardizes-autonomous-network-assessment)

**Prioritization Matrix:**

```
         HIGH IMPACT
              │
  Quick Wins  │  Strategic Bets
  ────────────┼────────────────
  Fill Later  │  Long Game
              │
         LOW IMPACT
    LOW ──────────────── HIGH
       IMPLEMENTATION
          EFFORT
```

**Common gap root causes to investigate:**

| Root Cause | Frequency | Source |
|-----------|-----------|--------|
| [Aging BSS/OSS platforms & technical debt](https://www.fierce-network.com/broadband/accenture-79-telcos-still-level-01-autonomous-networks-maturity) | 47% of telcos | Accenture |
| [Limited AI/automation engineering talent](https://www.fierce-network.com/broadband/accenture-79-telcos-still-level-01-autonomous-networks-maturity) | 49% of telcos | Accenture |
| [Siloed domain tools with no cross-domain APIs](https://www.infosys.com/iki/perspectives/road-level4-autonomous-networks.html) | Common at L2→L3 transition | Infosys |
| [Lack of closed-loop feedback architecture](https://inform.tmforum.org/research-and-analysis/proofs-of-concept/full-network-autonomy-through-intent-management-enhanced-observability-knowledge-graphs-and-aiops-driven-closed-loops) | Common at L3→L4 transition | TM Forum |
| [No digital twin or knowledge graph](https://www.ericsson.com/en/blog/2026/4/network-digital-twin-safe-autonomy) | Blocks L4 attainment | Ericsson |
| [Intent management APIs not implemented](https://www.tmforum.org/learn/topics/intent-based-automation/) | Blocks L4→L5 path | TM Forum |

---

### Roadmap Template

[A credible ANL roadmap should sequence initiatives from quick automation wins toward structural architectural changes.](https://www.bain.com/insights/accelerating-autonomous-networks-a-reality-check-for-telcos/)

```
Phase 1 (0–12 months)     Phase 2 (12–24 months)    Phase 3 (24–36 months)
─────────────────────     ──────────────────────     ──────────────────────
Baseline ANLET scores     Deploy domain AI/ML        Cross-domain orchestrator
Fix data/API gaps         Close-loop per domain      Digital twin integration
ZTP & runbook automation  Expand to 3+ domains       Intent management APIs
Establish KPIs & KEIs     ANLET re-assessment        Target L4 certification
```

[TM Forum recommends using Key Effectiveness Indicators (KEIs) — such as automation rate, fault resolution time, provisioning speed, and energy savings — to measure progress between assessments.](https://www.tmforum.org/oda/solutions/anl-solution-packs)

---

## 8. Level Transition Criteria

[Moving between ANL levels is not automatic — each transition requires specific technical, data, and organizational gates to be met.](https://www.infosys.com/iki/perspectives/road-level4-autonomous-networks.html) [The L3→L4 transition is considered the most consequential shift in the entire taxonomy, moving from human-approved automation to system-owned decision-making.](https://mapyourtech.com/the-six-levels-of-autonomous-networks-l0-to-l5/)

| Transition | What Must Be True | Key Gate |
|-----------|-------------------|----------|
| [L0 → L1](https://www.innovile.com/resources/insights/what-is-an-autonomous-network-in-telecom/) | NMS/OSS in place, telemetry data collected, basic alerting configured | Data visibility exists |
| [L1 → L2](https://redhat.com/en/resources/intelligent-framework-for-networks-overview) | Rule-based automation deployed, ZTP operational, runbooks codified, human approval workflows defined | Automation executes reliably |
| [L2 → L3](https://mapyourtech.com/the-six-levels-of-autonomous-networks-l0-to-l5/) | ML models trained on quality telemetry, domain-scoped closed loop validated, MAPE-K loop operational, organizational trust in AI recommendations built | System owns awareness & analysis within a domain |
| [L3 → L4](https://mycom.com/blog/the-role-of-assurance-and-ai-in-building-level-4-autonomous-networks/) | Cross-domain APIs integrated, digital twin deployed, knowledge graph operational, intent management APIs implemented, AI decisions validated across multiple domains | System owns decision across domains without human approval |
| [L4 → L5](https://www.tmforum.org/missions/autonomous-networks) | Cognitive engine self-learns without reprogramming, all edge cases handled autonomously, business outcome layer fully abstracts network operations | No human involvement in any operational scenario |

**Critical gates for the hardest transition (L3 → L4):**

- [**Data foundation** — real-time, cross-domain telemetry with no blind spots across RAN, core, and IP](https://www.infosys.com/iki/perspectives/road-level4-autonomous-networks.html)
- [**AI trust** — explainable AI decisions that operators and regulators can audit and trust without human approval gates](https://mycom.com/blog/the-role-of-assurance-and-ai-in-building-level-4-autonomous-networks/)
- [**Digital twin** — network simulation environment validated to accurately predict the impact of autonomous actions before execution](https://www.ericsson.com/en/blog/2026/4/network-digital-twin-safe-autonomy)
- [**Cross-domain APIs** — standardized interfaces (TM Forum Open APIs) enabling AI orchestrators to act across domain boundaries](https://www.tmforum.org/learn/topics/intent-based-automation/)
- [**Operating model** — NOC roles redefined from operators to intent setters and exception handlers](https://www.bain.com/insights/accelerating-autonomous-networks-a-reality-check-for-telcos/)

---

## 9. Key Enablers

[Autonomous networks are built on four foundational pillars: agentic closed-loop automation, intent-driven interoperability, intelligent data management, and open platforms and APIs.](https://www.infovista.com/learning-center/agentic-ai-in-telecom)

### Cloud-Native Infrastructure

[By adopting open, cloud-native architectures, operators enable scalable AI-driven automation, improve network resilience, and accelerate the rollout of new services.](https://www.ericsson.com/en/ai/autonomous-networks) [Cloud-native, software-defined infrastructure allows AI agents to scale dynamically, operate across distributed domains, and access real-time data streams.](https://www.redhat.com/en/resources/intelligent-framework-for-networks-overview) [Containerized microservices and real-time data pipelines allow systems to detect and respond to network events dynamically.](https://www.redhat.com/en/blog/4-ai-use-cases-telco-red-hats-autonomous-intelligent-network-solutions)

### Open APIs

[Open, API-based architectures enable seamless integration between AI agents and existing OSS, BSS, NMS, and IT systems.](https://www.ericsson.com/en/blog/2026/4/how-ericsson-and-aws-transform-oss-bss-with-cloud-and-ai-for-autonomous-networks) [TM Forum's Open APIs (TMF620, TMF641, TMF921) provide the standard integration layer for cross-domain autonomous action.](https://www.tmforum.org/learn/topics/intent-based-automation/)

### Data Platform

[A cross-domain correlated data platform with telco-trained models (LLM/ML) and integrated AI apps is the foundation for all L3+ autonomous capabilities.](https://www.infovista.com/learning-center/agentic-ai-in-telecom) [Without high-quality, real-time data across all domains, AI models cannot make reliable autonomous decisions.](https://www.capgemini.com/insights/research-library/autonomous-networks/)

### AI / ML Stack

[Key AI tools for autonomous network operations include AIOps platforms, RAN Intelligent Controllers (RIC), Network Data Analytics Functions (NWDAF), and observability platforms.](https://www.redhat.com/en/blog/4-ai-use-cases-telco-red-hats-autonomous-intelligent-network-solutions) [These tools enable predictive analytics, fault detection, automated remediation, performance optimization, and intelligent orchestration across domains.](https://developer.nvidia.com/blog/how-telcos-build-autonomous-networks-with-agentic-ai/)

**Enabler readiness by ANL level:**

| Enabler | L1 | L2 | L3 | L4 | L5 |
|---------|----|----|----|----|-----|
| [Basic telemetry & NMS](https://www.nokia.com/bell-labs/bell-labs-consulting/articles/autonomous-networks-what-is-the-current-state-and-how-to-move-forward/) | ✓ | ✓ | ✓ | ✓ | ✓ |
| [Cloud-native OSS/BSS](https://www.ericsson.com/en/blog/2026/4/how-ericsson-and-aws-transform-oss-bss-with-cloud-and-ai-for-autonomous-networks) | — | ✓ | ✓ | ✓ | ✓ |
| [Open APIs (TM Forum)](https://www.tmforum.org/learn/topics/intent-based-automation/) | — | ✓ | ✓ | ✓ | ✓ |
| [Domain AI/ML models + AIOps](https://www.redhat.com/en/blog/4-ai-use-cases-telco-red-hats-autonomous-intelligent-network-solutions) | — | — | ✓ | ✓ | ✓ |
| [RAN Intelligent Controller (RIC)](https://developer.nvidia.com/blog/how-telcos-build-autonomous-networks-with-agentic-ai/) | — | — | ✓ | ✓ | ✓ |
| [NWDAF (Network Data Analytics)](https://www.redhat.com/en/blog/4-ai-use-cases-telco-red-hats-autonomous-intelligent-network-solutions) | — | — | ✓ | ✓ | ✓ |
| [Cross-domain data platform](https://www.infovista.com/learning-center/agentic-ai-in-telecom) | — | — | — | ✓ | ✓ |
| [Digital Twin](https://www.ericsson.com/en/blog/2026/4/network-digital-twin-safe-autonomy) | — | — | — | ✓ | ✓ |
| [Intent Management APIs](https://www.tmforum.org/learn/topics/intent-based-automation/) | — | — | — | ✓ | ✓ |
| [Agentic / Cognitive AI](https://www.infovista.com/learning-center/agentic-ai-in-telecom) | — | — | — | — | ✓ |

---

## 10. Business Case & ROI

[Autonomous networks can deliver OpEx savings of $150–$300 million over five years per operator, with an ROI ranging from 1.7x to 3.4x and a payback period of 1.5 to 2.9 years.](https://www.capgemini.com/insights/research-library/autonomous-networks/) [Telcos anticipate investing an average of $87 million in autonomous networks over five years, with estimated savings of $150–$300 million during that period.](https://www.capgemini.com/insights/research-library/autonomous-networks/) [Most operators are targeting around 30% OpEx savings by 2028 through automation and AI-driven operations.](https://www.bain.com/insights/accelerating-autonomous-networks-a-reality-check-for-telcos/)

### ROI by ANL Level

| Level | Typical Investment | Expected Benefit | Key Value Driver |
|-------|-------------------|-----------------|-----------------|
| [L0 → L1](https://www.capgemini.com/solutions/autonomous-networks/) | Low (tooling & dashboards) | Faster fault detection, reduced MTTR | NOC efficiency |
| [L1 → L2](https://redhat.com/en/resources/intelligent-framework-for-networks-overview) | Medium (automation platforms, ZTP) | 15–20% reduction in manual tasks | Labour cost reduction |
| [L2 → L3](https://www.infosys.com/iki/perspectives/road-level4-autonomous-networks.html) | Medium-High (AI/ML platform, closed-loop) | 20–30% OpEx reduction, fewer outages | Predictive ops, energy savings |
| [L3 → L4](https://www.bain.com/insights/accelerating-autonomous-networks-a-reality-check-for-telcos/) | High (cross-domain orchestrator, digital twin) | 30–40% OpEx reduction, SLA improvement | Cross-domain automation at scale |
| [L4 → L5](https://www.tmforum.org/missions/autonomous-networks) | Very High (cognitive AI, full stack overhaul) | Near-zero human ops cost | Dark operations |

### Proven Real-World Numbers

- [**China Mobile** — saved 3,200 person-years of labour and 4 billion kWh of electricity, with 80% reduction in major network faults at L4.](https://www.telecoms.com/partner-content/china-mobile-accelerates-toward-ai-powered-l4-autonomous-network)
- [**Telefónica Vivo** — 90% efficiency gain in route convergence and 60% reduction in budget approval time through L4 network planning automation.](https://www.tmforum.org/news-insight/newsroom/tm-forum-accelerates-industry-momentum-toward-autonomous-networks)
- [**Orange** — targeting 20% reduction in network power consumption through L4 autonomy by 2025.](https://www.lightreading.com/ai-machine-learning/nokia-foresees-highly-autonomous-networks-as-soon-as-2026)
- [Using AIOps and predictive analytics, telcos can achieve up to 40% OpEx savings with improved efficiency and customer experience.](https://www.techmahindra.com/insights/whitepapers/dark-operations-using-ai-strategic-opex-advantage/)

---

## 11. Vendor & Tool Landscape

[The autonomous networks market is projected to reach $17.5 billion by 2029 at a CAGR of 20.1%.](https://omdia.tech.informa.com/om127729/autonomous-networks-navigating-the-vendor-maze) [Huawei, Nokia, and Ericsson have the broadest coverage across network domains, while OSS/BSS automation is led by Amdocs, Ericsson, and Oracle.](https://omdia.tech.informa.com/om127729/autonomous-networks-navigating-the-vendor-maze)

### Network Equipment & Automation

| Vendor | ANL Strength | Key Solution | Domains Covered |
|--------|-------------|-------------|----------------|
| [Ericsson](https://www.ericsson.com/en/ai/autonomous-networks) | L3–L4 certified | Predictive Cell Energy Mgmt, AI RAN | RAN, Core, OSS |
| [Nokia](https://www.nokia.com/newsroom/nokia-launches-autonomous-network-fabric-to-help-customers-accelerate-network-automation/) | L3–L4 | Autonomous Network Fabric | RAN, Core, IP, Fixed |
| [Huawei](https://blog.huawei.com/2023/03/22/what-do-level-4-autonomous-driving-networks-mean-for-operators/) | L4 (China-led) | ADN (Autonomous Driving Network) | RAN, Core, IP, Transport |
| [ZTE](https://www.tmforum.org/news-insight/newsroom/tm-forum-accelerates-industry-momentum-toward-autonomous-networks) | L3–L4 | Autonomous Network Platform | RAN, Core |
| [Cisco](https://www.cisco.com/c/en/us/solutions/collateral/networking/auton-ntwk-sp-wp.html) | L2–L3 | Crosswork Network Automation | IP, Transport |

### OSS / BSS & AI Platforms

| Vendor | Focus Area | Key Capability |
|--------|-----------|---------------|
| [Amdocs](https://www.amdocs.com/sites/default/files/2021-06/digital-transformation-platforms_-competitive-landscape-assessment.pdf) | OSS/BSS modernization | Cloud-native BSS, AI-driven service assurance |
| [Red Hat](https://www.redhat.com/en/resources/intelligent-framework-for-networks-overview) | Open platform | Intelligent framework for autonomous networks |
| [NVIDIA](https://developer.nvidia.com/blog/how-telcos-build-autonomous-networks-with-agentic-ai/) | AI infrastructure | Agentic AI platform for telco network ops |
| [AWS](https://www.ericsson.com/en/blog/2026/4/how-ericsson-and-aws-transform-oss-bss-with-cloud-and-ai-for-autonomous-networks) | Cloud + AI | OSS/BSS cloud transformation with AI |
| [Infovista](https://www.infovista.com/learning-center/agentic-ai-in-telecom) | Network analytics | AIOps and closed-loop assurance |

---

## 12. Risks & Challenges

[Most telcos operate between L1 and L3, and achieving L4 or L5 requires significant restructuring of operating models, talent, and infrastructure.](https://www.infosys.com/iki/perspectives/boost-efficiency-toward-autonomous-operations.html) [The biggest obstacles are technical debt, interoperability issues, AI talent gaps, and organizational mindset.](https://www.bain.com/insights/accelerating-autonomous-networks-a-reality-check-for-telcos/)

### Challenges by Transition

| Transition | Primary Risk | Organizational Risk | Mitigation |
|-----------|-------------|-------------------|-----------|
| [L0 → L2](https://www.fierce-network.com/broadband/accenture-79-telcos-still-level-01-autonomous-networks-maturity) | Legacy BSS/OSS limits data access | Resistance to process change | Modernize data layer first; prove value with quick wins |
| [L2 → L3](https://www.infosys.com/iki/perspectives/road-level4-autonomous-networks.html) | Poor data quality breaks ML models | Low trust in AI recommendations | Invest in data quality; use human-in-loop AI initially |
| [L3 → L4](https://mycom.com/blog/the-role-of-assurance-and-ai-in-building-level-4-autonomous-networks/) | Siloed domains, no cross-domain APIs | NOC teams fear job displacement | Cross-domain integration program; redefine NOC roles |
| [L4 → L5](https://www.tmforum.org/missions/autonomous-networks) | Edge case handling, regulatory concerns | Loss of operational control perception | Staged rollout; robust audit trail; regulatory engagement |

### Top Industry-Wide Blockers

| Blocker | Frequency | Impact |
|---------|-----------|--------|
| [Aging BSS/OSS platforms & technical debt](https://www.fierce-network.com/broadband/accenture-79-telcos-still-level-01-autonomous-networks-maturity) | 47% of telcos | Limits data access and API integration |
| [Limited AI/automation engineering talent](https://www.fierce-network.com/broadband/accenture-79-telcos-still-level-01-autonomous-networks-maturity) | 49% of telcos | Slows deployment and maintenance of AI models |
| [Vendor interoperability issues](https://www.bain.com/insights/accelerating-autonomous-networks-a-reality-check-for-telcos/) | Common at L3+ | Prevents cross-domain closed loops |
| [No clear ROI definition or measurement](https://www.capgemini.com/insights/research-library/autonomous-networks/) | Widespread | Stalls investment approval |
| [Data sovereignty & regulatory concerns](https://www.infosys.com/iki/perspectives/boost-efficiency-toward-autonomous-operations.html) | Growing at L4 | Restricts cross-border AI decision-making |
| [Incremental vs. transformational mindset](https://www.infosys.com/iki/perspectives/road-level4-autonomous-networks.html) | Cultural blocker | Telcos fix use cases piecemeal instead of reimagining operations end-to-end |

---

## 13. Gap Analysis — Worked Example

[The heatmap below shows an illustrative current-state scoring based on industry-average ANL maturity data from TM Forum and Bain & Company research.](https://www.bain.com/insights/is-your-telco-winning-the-race-to-autonomous-networks/) [It represents a typical mid-tier telco operator — not a leader, not a laggard — to serve as a baseline for gap identification.](https://www.bain.com/insights/accelerating-autonomous-networks-a-reality-check-for-telcos/)

**Industry-average current state (illustrative):**

| Domain | Fault Mgmt | Perf Mgmt | Config Mgmt | Security | Service Lifecycle | **Avg** |
|--------|-----------|----------|------------|----------|------------------|---------|
| RAN | 2 | 3 | 2 | 1 | 2 | **2.0** |
| Core | 2 | 2 | 2 | 1 | 2 | **1.8** |
| IP/Transport | 1 | 2 | 1 | 1 | 1 | **1.2** |
| OSS/BSS | 1 | 1 | 2 | 1 | 1 | **1.2** |
| Energy | 2 | 3 | 1 | 1 | 1 | **1.6** |
| Change Mgmt | 1 | 1 | 1 | 1 | 1 | **1.0** |
| **Avg** | **1.5** | **2.0** | **1.5** | **1.0** | **1.3** | **1.5** |

> [Security management is consistently the weakest dimension across all domains — the industry average sits at L1.](https://www.bain.com/insights/is-your-telco-winning-the-race-to-autonomous-networks/) [RAN and Energy are typically the most mature domains, reflecting vendor investment in AI-RAN and energy optimization tools.](https://inform.tmforum.org/features-and-opinion/telco-industry-further-standardizes-autonomous-network-assessment)

**Gap to L4 target:**

| Domain | Current Avg | Target (L4) | Gap | Priority |
|--------|------------|-------------|-----|----------|
| [RAN](https://www.fierce-network.com/cloud/telcos-hit-level-4-autonomous-network-milestone-says-tm-forum) | 2.0 | 4 | 2.0 | High — most mature, clearest path |
| [Core](https://www.capgemini.com/solutions/autonomous-networks/) | 1.8 | 4 | 2.2 | High — critical for service assurance |
| [Energy](https://www.ericsson.com/en/news/2025/6/tdc-net-and-ericsson-achieves-industry-first-certification-from-tm-forum-of-level-4-autonomy) | 1.6 | 4 | 2.4 | Medium — quick wins available via vendor tools |
| [IP/Transport](https://www.bain.com/insights/is-your-telco-winning-the-race-to-autonomous-networks/) | 1.2 | 4 | 2.8 | Medium — foundational for cross-domain |
| [OSS/BSS](https://www.infosys.com/iki/perspectives/road-level4-autonomous-networks.html) | 1.2 | 3 | 1.8 | High — enabler for all other domains |
| [Change Mgmt](https://www.fierce-network.com/broadband/accenture-79-telcos-still-level-01-autonomous-networks-maturity) | 1.0 | 3 | 2.0 | Critical — hardest domain, biggest risk |

---

## 14. Glossary

[Key terms used across the ANL framework and telco autonomous network discussions.](https://www.tmforum.org/learn/education/autonomous-network-levels-anl-model/)

| Term | Definition |
|------|-----------|
| [ANL](https://www.tmforum.org/learn/education/autonomous-network-levels-anl-model/) | Autonomous Network Levels — the 0–5 maturity scale defined by TM Forum |
| [ANLET](https://www.tmforum.org/learn/education/autonomous-network-levels-evaluation-tool-anlet/) | Autonomous Network Level Evaluation Tool — scenario-based self-assessment questionnaire |
| [ANLAV](https://www.tmforum.org/news-insight/newsroom/tm-forum-accelerates-industry-momentum-toward-autonomous-networks) | Autonomous Network Level Assessment Validation — TM Forum's formal certification programme |
| [MAPE-K](https://inform.tmforum.org/research-and-analysis/proofs-of-concept/full-network-autonomy-through-intent-management-enhanced-observability-knowledge-graphs-and-aiops-driven-closed-loops) | Monitor → Analyze → Plan → Execute → Knowledge — the closed-loop control model used at L3+ |
| [ZTP](https://redhat.com/en/resources/intelligent-framework-for-networks-overview) | Zero-Touch Provisioning — automated onboarding of network elements with no human intervention |
| [KEI](https://www.tmforum.org/oda/solutions/anl-solution-packs) | Key Effectiveness Indicator — TM Forum metrics for measuring ANL progress (e.g., automation rate, MTTR) |
| [Digital Twin](https://www.ericsson.com/en/blog/2026/4/network-digital-twin-safe-autonomy) | A virtual replica of the live network used to simulate and validate autonomous decisions before execution |
| [Intent Management](https://www.tmforum.org/learn/topics/intent-based-automation/) | A plane that translates high-level business goals into executable network configurations autonomously |
| [RIC](https://developer.nvidia.com/blog/how-telcos-build-autonomous-networks-with-agentic-ai/) | RAN Intelligent Controller — a platform enabling AI-driven control of radio access network functions |
| [NWDAF](https://www.redhat.com/en/blog/4-ai-use-cases-telco-red-hats-autonomous-intelligent-network-solutions) | Network Data Analytics Function — a 5G core component that provides real-time analytics to the network |
| [AIOps](https://www.capgemini.com/solutions/autonomous-networks/) | AI for IT Operations — the application of AI/ML to automate network monitoring, diagnosis, and remediation |
| [Closed Loop](https://inform.tmforum.org/research-and-analysis/proofs-of-concept/full-network-autonomy-through-intent-management-enhanced-observability-knowledge-graphs-and-aiops-driven-closed-loops) | An automated feedback cycle where the system detects, analyzes, decides, and acts without human intervention |
| [Knowledge Graph](https://inform.tmforum.org/research-and-analysis/proofs-of-concept/full-network-autonomy-through-intent-management-enhanced-observability-knowledge-graphs-and-aiops-driven-closed-loops) | A structured representation of network topology and relationships used by AI for reasoning and decision-making |
| [TMF921](https://www.tmforum.org/learn/topics/intent-based-automation/) | TM Forum's Intent Management API standard enabling operator-to-network intent communication |
| [NOC](https://www.capgemini.com/solutions/autonomous-networks/) | Network Operations Centre — the team responsible for monitoring and managing network performance and faults |

---

## 15. Key Standards & References

| Resource | Description |
|----------|-------------|
| [IG1252](https://www.tmforum.org/learn/education/autonomous-network-levels-anl-evaluation-methodology/) | General methodology for ANL evaluation |
| [IG1392 v2.0.0](https://www.tmforum.org/resources/introductory-guide/ig1392-autonomous-networks-levels-assessment-and-certification-whitepaper-v2-0-0/) | ANL Assessment & Certification Whitepaper |
| [IG1230 v1.1.1](https://www.tmforum.org/resources/introductory-guide/ig1230-autonomous-networks-technical-architecture-v1-1-1/) | Autonomous Networks Technical Architecture |
| [GB1059 ANLET v1.10](https://www.tmforum.org/resources/guidebook/gb1059-autonomous-network-level-evaluation-tool-anlet-v1-10/) | Autonomous Network Level Evaluation Tool |
| [TM Forum ANL Model](https://www.tmforum.org/learn/education/autonomous-network-levels-anl-model/) | Official ANL model education page |
| [TM Forum ANL Certification Path](https://www.tmforum.org/learn/education/autonomous-network-levels-anl-certification-path/) | Certification guidance for operators |
| [ANLET Evaluation Tool](https://www.tmforum.org/learn/education/autonomous-network-levels-evaluation-tool-anlet/) | Assessment tool used for ANL validation |
| [AN Resources Hub](https://www.tmforum.org/topics/an-resources/) | All TM Forum autonomous network resources |

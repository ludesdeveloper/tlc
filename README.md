# Autonomous Network Levels (ANL) — Telco Context

## What is ANL?

Autonomous Network Levels (ANL) is a maturity framework defined by **TM Forum** to measure how autonomous a telecom network's operations are. It ranges from Level 0 (fully manual) to Level 5 (fully autonomous), analogous to self-driving car autonomy levels.

The standard is grounded in **IG1252** (general methodology) and **IG1392** (assessment & certification whitepaper).

---

## ANL Level Definitions

| Level | Name | Description |
|-------|------|-------------|
| **L0** | Manual | All operations are manual. Monitoring is assisted but decisions and actions are human-driven. |
| **L1** | Assisted | System can issue alerts and suggestions, but humans still make decisions and take actions. |
| **L2** | Partial Autonomy | Automated execution under specific, predefined conditions. Human oversight remains required. |
| **L3** | Conditional Autonomy | System acts autonomously in defined scenarios. Humans handle exceptions and edge cases. |
| **L4** | High Autonomy | System independently makes decisions and takes actions in most scenarios. Human input only for exceptional cases. |
| **L5** | Full Autonomy | Fully autonomous across all scenarios and conditions. No human supervision required. |

---

## Use Cases by ANL Level

### L0 — Manual
All actions are human-initiated. No automation in place.

| Domain | Use Case Example |
|--------|-----------------|
| Fault Management | Engineers manually detect alarms via NMS dashboards and dispatch field teams |
| Performance | Manual collection of KPIs from network elements via CLI/scripts |
| Configuration | Manual provisioning of network devices using CLI or vendor GUI |
| Service | Manual order fulfillment and activation of SIM/broadband services |

> **Real-world status:** 79% of telcos (Accenture, 2025) still operate at L0/L1 due to aging BSS/OSS platforms and technical debt.

---

### L1 — Assisted
System assists humans with alerts, reports, and suggested actions — but humans decide and execute.

| Domain | Use Case Example |
|--------|-----------------|
| Fault Management | Automated alarm correlation and root cause suggestions surfaced to NOC engineers |
| Performance | Real-time threshold alerts and auto-generated performance reports |
| Configuration | Template-based configuration wizards with human approval |
| Service | Chatbot-assisted customer troubleshooting (tier-1 support) |
| Change Management | Automated pre-checks before maintenance windows |

> **Note:** Network change management remains hardest — mean autonomy level of just 1.9 across the industry.

---

### L2 — Partial Autonomy
System executes predefined tasks automatically; humans monitor and retain control.

| Domain | Use Case Example |
|--------|-----------------|
| Fault Management | Auto-restart of failed network functions (e.g., VNF restart on crash) |
| Performance | Automated load balancing across cells/links based on thresholds |
| RAN | Automated antenna parameter adjustment (e.g., T-Mobile's 30,000 antenna tweaks during Winter Storm Fern) |
| Configuration | Zero-touch provisioning (ZTP) for new network elements |
| Energy | Scheduled cell sleep/wake cycles during low-traffic hours |

> **Real-world status:** 84% of operators are currently in L1–L2. Most automation sits in the L2–L3 band.

---

### L3 — Conditional Autonomy
System autonomously monitors, analyzes, and acts within defined domains. Humans handle edge cases and approve cross-domain actions.

| Domain | Use Case Example |
|--------|-----------------|
| Fault Management | Closed-loop fault detection → diagnosis → auto-remediation within a single domain (e.g., core or RAN) |
| Core Network | Automated scaling and self-healing of core network functions (e.g., UPF, SMF) |
| RAN | Coverage and capacity optimization with dynamic parameter tuning |
| Performance | Predictive maintenance triggering automated config changes before degradation |
| Service Assurance | Automated SLA monitoring with self-correction for private line services |

---

### L4 — High Autonomy
System handles nearly all scenarios autonomously across multiple domains. Humans only involved in truly exceptional or novel cases.

| Domain | Use Case Example |
|--------|-----------------|
| Cross-domain Fault Management | Automated fault detection and recovery spanning RAN + core + IP simultaneously |
| Private Line Quality Assurance | End-to-end service quality monitoring and closed-loop correction without human input |
| RAN Energy Optimization | AI-driven predictive cell energy management (e.g., Ericsson's certified Predictive Cell Energy Management solution) |
| Network Provisioning | Intelligent optimal path computation and dynamic resource allocation for new services |
| Traffic Optimization | Real-time predictive traffic rerouting across domains |
| Self-healing | Precise root cause analysis triggering automatic service protection and recovery |

> **Real-world examples:**
> - **China Mobile** — achieved ANL4 in 8 core use cases; planning nationwide deployment
> - **Telefónica** — first two ANL4 milestones: *Fractal* (Brazil) and *NetOptimizer* (Germany)
> - **TDC NET + Ericsson** — first industry-certified L4 autonomy (TM Forum certified)
> - **20% of operators** have reached L4 in select domains; 35% expect to within 2 years

---

### L5 — Full Autonomy
Fully self-managing network — no human intervention in any scenario. Theoretical/aspirational for most operators.

| Domain | Use Case Example |
|--------|-----------------|
| End-to-end Operations | Network self-configures, self-heals, self-optimizes across all domains without any human trigger |
| Intent-based Networking | Operator sets business intent; network autonomously translates and executes at all layers |
| Security | Autonomous threat detection, containment, and recovery with zero human input |
| Service Lifecycle | Autonomous service design, launch, scaling, and retirement based on demand signals |

> **Real-world status:** Google Fiber reportedly targeted L5 for its backbone network by end of 2025. L5 remains largely aspirational for most operators.

---

## Industry Status (as of 2026)

- **TM Forum** reports a "significant change" milestone — more operators are validating Level 4 attainment in specific network domains.
- **Asian telcos** (e.g., China Mobile) are recognized leaders in autonomous network adoption.
- **T-Mobile (US)** is advancing toward intent-based networking, framing the network as "a giant agentic AI platform."
- An **Accenture study** found **79% of telcos are still at L0/L1**, with only **22%** expecting to reach L4.
- TM Forum has awarded **20+ ANL assessment certificates** to multiple operators by end of 2025.
- The assessment tool **ANLET** (AN Level Evaluation Tool) is being enhanced to reduce subjectivity.

---

## Key Dimensions Assessed

ANL assessment typically evaluates autonomy across these dimensions:

- **Fault Management** — detection, diagnosis, and recovery
- **Performance Management** — optimization and self-tuning
- **Configuration Management** — automated provisioning and changes
- **Security Management** — threat detection and response
- **Service Lifecycle Management** — end-to-end service automation

---

## Relevance to Telco Transformation

- ANL provides a **common language** for benchmarking network automation maturity.
- Helps telcos prioritize **AI/ML investment** in operations (AIOps, closed-loop automation).
- Directly tied to **cost efficiency** goals — higher autonomy = lower OpEx.
- Underpins **5G and beyond** network management strategies.
- Increasingly linked to **GenAI and agentic AI** use cases in network operations.

---

## Key Standards & References

| Resource | Description |
|----------|-------------|
| [IG1252](https://www.tmforum.org) | General methodology for ANL evaluation |
| [IG1392 v2.0.0](https://www.tmforum.org/resources/introductory-guide/ig1392-autonomous-networks-levels-assessment-and-certification-whitepaper-v2-0-0/) | ANL Assessment & Certification Whitepaper |
| [TM Forum ANL Model](https://www.tmforum.org/learn/education/autonomous-network-levels-anl-model/) | Official ANL model education page |
| [TM Forum ANL Certification Path](https://www.tmforum.org/learn/education/autonomous-network-levels-anl-certification-path/) | Certification guidance for operators |

---

## Sources

- [Telcos hit Level 4 autonomous network milestone — Fierce Network](https://www.fierce-network.com/cloud/telcos-hit-level-4-autonomous-network-milestone-says-tm-forum)
- [Autonomous networks: Level 0 to Level 5 — TM Forum Inform](https://inform.tmforum.org/research-and-analysis/reports/autonomous-networks-exploring-the-evolution-from-level-0-to-level-5)
- [Autonomous Network Levels (ANL) Model — TM Forum](https://www.tmforum.org/learn/education/autonomous-network-levels-anl-model/)
- [IG1392 ANL Assessment & Certification Whitepaper — TM Forum](https://www.tmforum.org/resources/introductory-guide/ig1392-autonomous-networks-levels-assessment-and-certification-whitepaper-v2-0-0/)
- [Road to Level 4 — RCR Wireless](https://www.rcrwireless.com/20260519/carriers/road-to-level-4-point-solutions-wall-to-wall-autonomy-tm-forum)
- [Accenture: 79% of telcos still at L0/L1 — Fierce Network](https://www.fierce-network.com/broadband/accenture-79-telcos-still-level-01-autonomous-networks-maturity)
- [High-value use cases for L4 autonomous networks — TM Forum Inform](https://inform.tmforum.org/features-and-opinion/new-tm-forum-project-to-demo-high-value-use-cases-for-level-4-autonomous-networks)
- [TDC NET + Ericsson L4 certification — Ericsson](https://www.ericsson.com/en/news/2025/6/tdc-net-and-ericsson-achieves-industry-first-certification-from-tm-forum-of-level-4-autonomy)
- [Is your telco winning the race to autonomous networks? — Bain & Company](https://www.bain.com/insights/is-your-telco-winning-the-race-to-autonomous-networks/)
- [How telcos build autonomous networks with agentic AI — NVIDIA](https://developer.nvidia.com/blog/how-telcos-build-autonomous-networks-with-agentic-ai/)
- [What is an autonomous network? — Ciena](https://www.ciena.com/insights/what-is/What-Is-an-Autonomous-Network.html)

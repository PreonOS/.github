<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PreonOS/.github/main/assets/preonos-banner-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/PreonOS/.github/main/assets/preonos-banner-light.png" />
  <img alt="PreonOS — The governed AI agent operating substrate, from edge to cloud." src="https://raw.githubusercontent.com/PreonOS/.github/main/assets/preonos-banner-dark.png" width="100%" />
</picture>

<br />

[![Stage: Private Preview](https://img.shields.io/badge/stage-private%20preview-475569?style=flat-square)](#platform-trajectory)
[![Deployment: Device · Edge · Cloud-Ready](https://img.shields.io/badge/deployment-device%20%C2%B7%20edge%20%C2%B7%20cloud--ready-0B0E13?style=flat-square)](#deployment-model)
[![Security: Policy-Enforced & Encrypted](https://img.shields.io/badge/security-policy--enforced%20%26%20encrypted-475569?style=flat-square)](#trust-and-security-principles)
[![Protocol: MCP Ready](https://img.shields.io/badge/protocol-MCP%20ready-64748B?style=flat-square)](#platform-pillars)
[![Inquiries: Partner With Us](https://img.shields.io/badge/inquiries-partner%20with%20us-1B222D?style=flat-square)](#partner-with-us)

---

## Why PreonOS?

In particle physics, *preons* are the fundamental sub-primitives that compose into stable, higher-order matter. **PreonOS** brings that same principle to autonomous AI: small, auditable, governed primitives — agents, skills, tools, memory, and adaptive UI — composing cleanly into durable multi-agent teams.

Modern AI agent systems force an unnecessary trade-off: surrender sensitive operational data to opaque, single-vendor cloud silos, or stitch together ungoverned local scripts without durable workflows, safe interfaces, or team-scale collaboration.

**PreonOS** is a governed **AI agent operating substrate** built to move autonomous agents from fragile prototypes to production-grade workflows. It pairs a durable **agent harness** with composable **domain packs**, isolated knowledge, and encrypted collaborative workspaces — engineered under one portable contract that runs directly on personal devices and private edge nodes today, and scales cleanly into private infrastructure and managed cloud environments.

Define agents, skills, workflows, scoped storage, policies, and adaptive UI once — then execute them wherever your data and users live, with deterministic governance and zero mandatory cloud lock-in.

---

## Examples of what you can build

<details open>
<summary>Health — A child's 12-month therapy plan</summary>

![Health — A child's 12-month therapy plan](../assets/examples/hero-health.gif)

</details>

<details>
<summary>IT — A scrum team taking a feature from story to release.</summary>

![IT — A scrum team taking a feature from story to release.](../assets/examples/hero-it.gif)

</details>

<details>
<summary>Law — A practice case argued before a judge and jury.</summary>

![Law — A practice case argued before a judge and jury.](../assets/examples/hero-law.gif)

</details>

<details>
<summary>Home — A calmer week for the whole household.</summary>

![Home — A calmer week for the whole household.](../assets/examples/hero-home.gif)

</details>

---

```mermaid
flowchart TB
    subgraph L1["Ecosystem & Surfaces"]
        A1["Composable Domain Packs"]
        A2["Adaptive Workspaces"]
        A3["Governed Agent UI"]
    end
    subgraph L2["Governed Agent Runtime & Harness"]
        B1["Durable Multi-Agent Workflows"]
        B2["Isolated Memory & Grounded RAG"]
        B3["Hardened MCP & Policy Audit"]
    end
    subgraph L3["Flexible Deployment Fabric"]
        C1["On-Device & Edge Nodes"]
        C2["Private VPC & Self-Hosted"]
        C3["Managed Cloud (Roadmap)"]
    end
    L1 --> L2 --> L3

    classDef surface fill:#0369A1,stroke:#38BDF8,stroke-width:2px,color:#FFFFFF
    classDef runtime fill:#5B21B6,stroke:#A78BFA,stroke-width:2px,color:#FFFFFF
    classDef fabric fill:#065F46,stroke:#34D399,stroke-width:2px,color:#FFFFFF
    class A1,A2,A3 surface
    class B1,B2,B3 runtime
    class C1,C2,C3 fabric
    style L1 fill:#082F49,stroke:#0EA5E9,stroke-width:2px,color:#FFFFFF
    style L2 fill:#2E1065,stroke:#8B5CF6,stroke-width:2px,color:#FFFFFF
    style L3 fill:#022C22,stroke:#10B981,stroke-width:2px,color:#FFFFFF
```

---

## Platform Pillars

### 1. Governed AI Agent Harness
- **Durable, long-horizon execution** — Designed for multi-step agentic work with structured execution loops, isolated and background sub-agents, intelligent context management, and progressive skill loading that hold up reliably across sessions and restarts.
- **Model freedom with data-locality governance** — Run local AI models on your own hardware with zero cloud dependency, or route to approved private-endpoint and cloud model providers under explicit, provenance-aware consent policies.
- **Fail-closed safety & auditability** — Every tool invocation, data access, and external action passes through layered guardrails, risk-tiered human-in-the-loop approvals, prompt-injection boundaries, and cryptographic audit trails.

### 2. Composable Domain Packs & Governed Agent UI
- **Build once, deploy everywhere** — Package domain expertise — specialized agents, workflows, skills, scoped storage, roles, and declarative or sandboxed interfaces — into cryptographically signed **domain packs** that extend one unified substrate without building separate apps or executing untrusted code inside the core runtime.
- **Safe, agent-generated interfaces** — Agents render structured, interactive cards and controls directly inside conversations under strict schema validation, role-based visibility, and enforced risk-tiered approval policies.
- **Role-adaptive workspaces** — Scale cleanly from focused everyday workspaces for end users to studio-grade governance and orchestration controls for builders and operators.

### 3. Isolated Memory, Grounded Knowledge & Open Connectivity
- **Zero cross-context leakage** — Persistent agent memory remains strictly separated from shared workspace search and document retrieval, protecting private context across users, teams, and sensitive workflows.
- **Built-in grounded retrieval (RAG)** — Deliver accurate, policy-gated answers grounded in workspace files, notes, conversations, and structured records across on-device, private, and cloud environments.
- **Hardened MCP connectivity** — Connect agents to external APIs, enterprise systems, and developer tools through standardized Model Context Protocol (MCP) sessions with sandboxing, schema verification, and expiring credentials.

### 4. Encrypted Collaboration & Multi-Environment Continuity
- **End-to-end encrypted workspaces** — Shared spaces combining messaging, encrypted file drives, collaborative rich-text notes, and schedules give humans and agents one sovereign collaboration fabric with fine-grained role permissions.
- **Portable identity & zero lock-in** — Retain cryptographic ownership of identity and encrypted workspace state without mandatory central servers, while preserving interoperability with organizational and managed cloud workspaces.
- **Cross-environment continuity** — Keep desktops, mobile devices, always-on edge nodes, and future cloud-hosted workspaces synchronized under one runtime contract.

---

## Deployment Model

PreonOS is engineered around decoupled runtime, storage, and transport boundaries so organizations choose the exact balance of sovereignty, collaboration scale, and turnkey operations they need — without rewriting agents or packs.

| Deployment Mode | Ideal For | Stage |
| :--- | :--- | :--- |
| **On-Device & Local** | Offline resilience, local inference, and strict personal or regulated privacy with zero mandatory server dependency | Core runtime (Private Preview) |
| **Edge & Self-Hosted** | Always-on team, household, or private-VPC nodes with encrypted sync and controlled compute | Core runtime (Private Preview) |
| **Managed Cloud & Enterprise** | Turnkey hosted agents, elastic cloud workloads, managed continuity, organization governance, and pack distribution | Architected · In Roadmap |

---

## Built for Every Layer of the Agent Economy

| Audience | What PreonOS Enables |
| :--- | :--- |
| **Enterprises & Regulated Teams** | Deploy auditable, human-in-the-loop AI workflows over sensitive data with deterministic guardrails, model-locality control, encrypted workspaces, and deployment freedom across edge, VPC, and cloud. |
| **Pack Builders & Vertical AI Teams** | Ship specialized AI applications as verifiable, portable domain packs — bundling agents, workflows, tools, scoped schemas, and adaptive UI — without rebuilding auth, sandboxing, or cross-platform runtime infrastructure. |
| **Engineering & Operations Teams** | Orchestrate durable, MCP-connected multi-agent workflows inside role-governed collaborative spaces backed by grounded organizational knowledge. |
| **Individuals & Power Users** | Run a private, cross-device AI workspace where sensitive data stays under your direct control and extends to cloud models or services strictly on your terms. |

---

## Trust and Security Principles

- **Deployment sovereignty, no mandatory lock-in** — Run sovereign on hardware you control with cryptographic identity and encrypted state, or extend to private infrastructure and managed cloud environments on your terms.
- **Explicit data-locality governance** — Local inference works out of the box with zero external calls; routing to cloud models, external tools, or cross-boundary sharing requires explicit, auditable consent.
- **Fail-closed by default** — Untrusted inputs, external MCP tools, domain packs, and agent-generated UI are strictly validated and isolated prior to execution.
- **No dark telemetry** — Local runtimes operate with zero behavioral tracking or hidden background data collection; operational observability in future managed environments stays transparent and policy-governed.

---

## Platform Trajectory

PreonOS is currently in **Private Preview** as we harden the core runtime and prepare our first staged public releases.

| Platform Track | Focus | Stage |
| :--- | :--- | :--- |
| **Core Agent Runtime & Harness** | Durable multi-agent orchestration, fail-closed tool & MCP governance, isolated memory/RAG, encrypted workspaces | Private Preview |
| **Pack SDK & Declarative UI Spec** | Public authoring tools, schemas, conformance suites, and developer documentation for composable domain packs | Opening Next |
| **Managed Cloud & Enterprise Control Plane** | Hybrid edge-to-cloud execution, managed continuity, organization governance, and enterprise scale | In Roadmap |
| **Pack Ecosystem & Registry** | Discovery, cryptographic verification, and distribution for reusable community and commercial packs | Planned |

---

## Partner With Us

We are actively engaging design partners, pack builders, enterprise pilots, and strategic partners ahead of our public milestones.

- **Website:** [preonos.com](https://preonos.com)
- **Partnerships, Early Access & Inquiries:** [support@preonos.com](mailto:support@preonos.com)
- **Security & Responsible Disclosure:** See our [Security Policy](https://github.com/PreonOS/.github/blob/main/SECURITY.md)

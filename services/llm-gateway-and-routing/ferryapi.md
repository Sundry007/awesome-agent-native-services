# FerryAPI

> **"Low-cost OpenAI-compatible AI API gateway for global businesses and developers."**

| | |
|---|---|
| **Website** | https://www.ferryapi.io |
| **Docs** | https://www.ferryapi.io/docs |
| **Pricing** | https://www.ferryapi.io/pricing |
| **Classification** | `agent-native` |
| **Category** | [LLM Gateway & Routing Services](README.md) |

---

## Official Website

https://www.ferryapi.io

---

## How to Use (Agent Onboarding)

**OpenAI-compatible REST ? point an existing OpenAI SDK client at FerryAPI's base URL and use a FerryAPI key.**

```bash
export OPENAI_API_KEY=...
export OPENAI_BASE_URL=https://api.ferryapi.io/v1
```

See the official docs: https://www.ferryapi.io/docs

---

## Agent Skills

**Status:** ?? No official AgentSkills catalog entry found.

```bash
npx clawhub@latest search ferryapi
```

---

## MCP

**Status:** ?? No first-party FerryAPI MCP server documented as a core product; integration is primarily **OpenAI-compatible HTTP**.

---

## What It Does

FerryAPI provides an **OpenAI-compatible AI API gateway** for teams and agents that need access to multiple practical model providers through one API surface. It focuses on scale-sensitive production use cases: unified API access, prepaid USD balance, usage billing, customer API key management, and model access such as DeepSeek, Qwen, Kimi, and MiMo where supported by the live product.

---

## Why It Is Agent-Native

| Criterion | Evidence |
|---|---|
| **Agent-first positioning** | Agents and agent-backed applications can call a single OpenAI-compatible endpoint instead of embedding provider-specific integrations |
| **Agent-specific primitive** | Customer API keys and usage billing make it possible to separate workloads, agents, tenants, or environments behind one gateway account |
| **Autonomy-compatible control plane** | Long-running agents can keep using one API surface while gateway-level billing and model access are managed outside the agent loop |
| **M2M integration surface** | REST API compatible with OpenAI-style clients and SDKs |
| **Identity / delegation** | API keys and account balance delegate model access without exposing separate upstream provider accounts in agent code |

---

## Primary Primitives

| Primitive | Description |
|---|---|
| **OpenAI-compatible API** | Drop-in API shape for existing OpenAI SDK clients |
| **Unified model access** | Access multiple practical model families through one gateway surface |
| **Prepaid balance** | Centralized USD balance for model usage |
| **Usage billing** | Track and bill usage at the gateway layer |
| **Customer API keys** | Create scoped keys for applications, customers, or agent workloads |

---

## Autonomy Model

```
Agent uses an OpenAI-compatible SDK
    ?
Client base URL points to FerryAPI
    ?
FerryAPI authenticates the request and routes to supported model access
    ?
Usage is billed against the FerryAPI account/key while the agent keeps one API integration
```

---

## Identity and Delegation Model

- API keys are created and managed in FerryAPI rather than exposing every upstream provider credential to agent code.
- Prepaid account balance and usage billing provide a control boundary for autonomous workloads.
- Separate keys can be used for different applications, tenants, environments, or agent jobs.

---

## Protocol Surface

| Interface | Detail |
|---|---|
| REST | OpenAI-compatible API base URL: `https://api.ferryapi.io/v1` |
| Docs | https://www.ferryapi.io/docs |
| Dashboard | Account balance, usage, and API key management |

---

## Human-in-the-Loop Support

Not a HITL product; account owners manage balance, keys, and usage policy outside the agent loop.

---

## Why Generic Alternatives Do Not Qualify

| Alternative | Why It Fails |
|---|---|
| **Direct single-provider API** | Ties every agent integration to one vendor and one billing surface |
| **Manual per-provider credential management** | Requires agents or app code to know every upstream provider account/key |
| **Ad hoc proxy script** | Usually lacks account balance, key management, and production usage billing |

---

## Use Cases

- **Cost-sensitive agent workloads** ? use lower-cost model options behind an OpenAI-compatible client
- **Multi-tenant AI apps** ? issue different gateway keys for products, tenants, or background jobs
- **Provider abstraction** ? keep agent code stable while model access changes behind the gateway

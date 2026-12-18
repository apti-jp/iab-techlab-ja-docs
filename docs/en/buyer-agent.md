---
title: "Ad Buyer Agent"
sidebarTitle: "Buyer Agent"
description: "AAMP's reference buyer agent: receives a campaign brief, allocates budget, researches seller inventory, negotiates and books deals over MCP, A2A and OpenDirect 2.1."
---

> **Source:** [index.md](https://github.com/IABTechLab/buyer-agent/blob/2067b3c/docs/index.md) in the [Buyer Agent](https://github.com/IABTechLab/buyer-agent) repository, an AAMP reference implementation by IAB Tech Lab, licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Links to pages not carried on this site go to the [published Buyer Agent documentation](https://iabtechlab.github.io/buyer-agent/).


The Ad Buyer Agent is an automated advertising buying system built on [CrewAI](https://crewai.com/) and the [IAB OpenDirect 2.1](https://iabtechlab.com/standards/opendirect/) protocol. It receives a campaign brief, allocates budget across channels, researches seller inventory, builds recommendations, and books deals — all through a single API.

You give the buyer a campaign brief describing what you want to buy. The agent does the rest: it discovers sellers, browses their inventory, negotiates pricing where your access tier allows, and books deals — pausing for your approval before committing spend. The result is a set of confirmed order lines with full audit trail, ready for delivery.

Part of the IAB Tech Lab Agent Ecosystem — see also the [Seller Agent](/docs/en/seller-agent).

<Note>
**Alpha Release**: The buyer agent is in active development. Core deal flow (brief, research, negotiate, book) is functional end-to-end.
</Note>

## Key Capabilities

**Discovery & Research**

- Multi-seller discovery via [AAMP](https://iabtechlab.com/standards/aamp-agentic-advertising-management-protocols/) registry with trust verification and capability filtering
- Channel-specialist agents research seller catalogs via MCP and A2A protocols
- Progressive media-kit browsing from summary through full product details and pricing

**Negotiation & Pricing**

- Tiered identity strategy with 4 access tiers (public, seat, agency, advertiser) and progressive rate discounts
- Multi-turn negotiation with a pluggable strategy interface — threshold strategy today; adaptive and competitive strategies are planned
- Human-in-the-loop approval gate before committing spend

**Execution & Booking**

- Structured campaign briefing with objectives, budget, dates, audience, and KPIs
- Portfolio-manager agent splits budget across 4 channels (branding, CTV, mobile, performance)
- Quote-then-book deal flow via IAB Deals API v1.0 with DealStore persistence
- Linear TV scatter buying with DMA-level targeting, CPP/CPM pricing, and daypart selection

**Observability & Lifecycle**

- Formal order state machine with 12 deal states, guard conditions, and audit trail
- Event bus with 38 event types, fail-open emission, subscriber dispatch, and SQLite persistence
- Severity-based change request management for post-deal modifications

## Access Methods

The buyer agent communicates with seller agents using three protocols:

| Protocol | Use Case | Speed |
|----------|----------|-------|
| **[MCP](https://iabtechlab.github.io/buyer-agent/api/mcp-client/)** | Automated tool calls — structured, deterministic | Fast |
| **[A2A](https://iabtechlab.github.io/buyer-agent/api/a2a-client/)** | Conversational discovery & negotiation | Moderate |
| **[REST](https://iabtechlab.github.io/buyer-agent/api/overview/)** | Operator dashboards, legacy integration | Fast |

CrewAI tools use MCP by default. A2A is used for discovery and complex negotiations.
See [Protocol Overview](https://iabtechlab.github.io/buyer-agent/api/protocols/) for detailed comparison.

## API Endpoints

The buyer agent exposes 18 endpoints across 7 categories:

| Category | Endpoints |
|----------|-----------|
| **Health** | `GET /health` |
| **Authentication** | `POST /auth/api-keys/operator`, `GET /auth/api-keys`, `GET /auth/api-keys/{key_id}`, `DELETE /auth/api-keys/{key_id}` |
| **Bookings** | `POST /bookings`, `GET /bookings/{job_id}`, `POST /bookings/{job_id}/approve`, `POST /bookings/{job_id}/approve-all`, `GET /bookings` |
| **Products** | `POST /products/search` |
| **Events** | `GET /events`, `GET /events/{event_id}` |
| **Buyer Orders** | `GET /api/v1/buyer/orders`, `GET /api/v1/buyer/orders/{order_id}/audit` |
| **Reporting** | `GET /reports/{job_id}`, `GET /meta/campaigns`, `GET /meta/report` |

See the [API Overview](https://iabtechlab.github.io/buyer-agent/api/overview/) for full details, or the [auto-generated endpoint inventory](https://iabtechlab.github.io/buyer-agent/reference/endpoints/) for the byte-exact list.

## Documentation

### Getting Started

- [Quickstart](https://iabtechlab.github.io/buyer-agent/getting-started/quickstart/) — install, configure, run, and connect to a seller agent

### Architecture & Reference

- [Agent Hierarchy](https://iabtechlab.github.io/buyer-agent/architecture/agent-hierarchy/) — portfolio manager, channel specialists, and tool agents
- [AgentCore Architecture](https://iabtechlab.github.io/buyer-agent/architecture/agentcore/) — Bedrock AgentCore deployment topology
- [Tools Reference](https://iabtechlab.github.io/buyer-agent/architecture/tools/) — all CrewAI tools available to agents
- [Configuration](https://iabtechlab.github.io/buyer-agent/guides/configuration/) — environment variables, seller connections, and feature flags
- [API Reference](https://iabtechlab.github.io/buyer-agent/api/overview/) — all endpoints, models, and curl examples
- [Protocol Overview](https://iabtechlab.github.io/buyer-agent/api/protocols/) — comparison of MCP, A2A, and REST
- [Order State Machine](https://iabtechlab.github.io/buyer-agent/state-machines/order-lifecycle/) — 12 deal states with guard conditions and audit trail
- [Event Bus](https://iabtechlab.github.io/buyer-agent/event-bus/overview/) — 38 event types with fail-open emission and persistence

### Guides

- [Buyer Guide Overview](https://iabtechlab.github.io/buyer-agent/guides/overview/) — end-to-end buyer workflow orientation and topic map
- [AgentCore Deployment](https://iabtechlab.github.io/buyer-agent/guides/agentcore-deployment/) — Bedrock AgentCore managed runtime
- [Deal Booking](https://iabtechlab.github.io/buyer-agent/guides/deal-booking/) — end-to-end quote-then-book workflow
- [Negotiation](https://iabtechlab.github.io/buyer-agent/guides/negotiation/) — multi-turn negotiation strategies and deal flow
- [Identity & Access Tiers](https://iabtechlab.github.io/buyer-agent/guides/identity/) — tiered pricing and buyer identity resolution
- [Media Kit Browsing](https://iabtechlab.github.io/buyer-agent/guides/media-kit/) — progressive disclosure of seller inventory
- [Multi-Seller Discovery](https://iabtechlab.github.io/buyer-agent/guides/multi-seller/) — AAMP registry and trust verification
- [Linear TV Buying](https://iabtechlab.github.io/buyer-agent/guides/linear-tv/) — scatter, upfront, DMA targeting, and CPP/CPM pricing

### Integration

- [MCP Client](https://iabtechlab.github.io/buyer-agent/api/mcp-client/) — structured tool calls to seller agents
- [A2A Client](https://iabtechlab.github.io/buyer-agent/api/a2a-client/) — conversational discovery and negotiation
- [Seller Agent Integration](https://iabtechlab.github.io/buyer-agent/integration/seller-agent/) — connecting to seller agents and the OpenDirect protocol


---
title: "Ad Seller Agent"
sidebarTitle: "Seller Agent"
description: "AAMP's reference seller agent: an OpenDirect 2.1 compliant system for automated ad selling, from inventory discovery to deal execution and SSP distribution."
---

> **Source:** [index.md](https://github.com/IABTechLab/seller-agent/blob/9c3eee0/docs/index.md) in the [Seller Agent](https://github.com/IABTechLab/seller-agent) repository, an AAMP reference implementation by IAB Tech Lab, licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Links to pages not carried on this site go to the [published Seller Agent documentation](https://iabtechlab.github.io/seller-agent/).


The Ad Seller Agent is an **IAB OpenDirect 2.1 compliant** programmatic advertising seller system. It enables automated ad selling through AI agents, supporting the full lifecycle from inventory discovery through deal execution, SSP distribution, and post-deal management.

**Manage everything from Claude, ChatGPT, or any MCP-compatible AI assistant** — the seller agent exposes 46 MCP tools for conversational setup and day-to-day operations. An interactive setup wizard walks publishers through configuration step by step.

Part of the IAB Tech Lab Agent Ecosystem — see also the [Buyer Agent](/docs/en/buyer-agent).

## Access Methods

| Protocol | Endpoint | Best For |
|----------|----------|----------|
| **[MCP](https://iabtechlab.github.io/seller-agent/api/mcp/)** | `/mcp/` (Streamable HTTP), `/mcp-sse/sse` (legacy) | Primary interface — 46 tools for Claude, ChatGPT, Codex, Cursor, and buyer agents |
| **[A2A](https://iabtechlab.github.io/seller-agent/api/a2a/)** | *(planned — not yet served)* | Conversational agent interactions — natural language, multi-turn |
| **[REST API](https://iabtechlab.github.io/seller-agent/api/overview/)** | `/api/v1/*` | Programmatic access — 87 endpoints across 25 groups |

## Key Capabilities

- **46 MCP tools** for Claude, ChatGPT, Codex, Cursor, and Windsurf — interactive setup wizard + full operations
- **87 REST endpoints** across 25 categories covering the complete ad selling workflow
- **Pluggable ad server** support — Google Ad Manager and FreeWheel (Streaming Hub + Buyer Cloud)
- **Multi-SSP distribution** — PubMatic (MCP), Index Exchange (REST), Magnite (REST) with routing rules
- **IAB Deals API v1.0** — standardized deal push to buyer DSPs
- **Curator support** — Agent Range pre-registered, fee-based curation with schain
- **Tiered pricing engine** with rate card API and buyer-context-aware discounts
- **Multi-round automated negotiation** with configurable strategies
- **Order state machine** with 12 states and 20 transitions
- **Deal lifecycle** — create, migrate, deprecate, and track lineage across deal evolution
- **Scheduled inventory sync** with incremental change detection and type overrides
- **Human-in-the-loop approval gates** with configurable guard conditions
- **Supply chain transparency** — sellers.json parsing and OpenRTB schain in deal responses
- **Event bus** for full observability of system activity (22 event types)
- **Agent-to-agent discovery** and trust management via IAB AAMP registry

## Getting Started

### Recommended: Interactive Setup Wizard

1. **Developer** deploys the server and connects ad server + SSPs → [Developer Setup](https://iabtechlab.github.io/seller-agent/guides/developer-setup/)
2. **Publisher ops** adds seller agent to Claude (desktop/web), ChatGPT, or Codex → wizard guides through business setup → [Setup Guide](https://iabtechlab.github.io/seller-agent/guides/claude-desktop-setup/)

### Manual Setup

- [Quickstart](https://iabtechlab.github.io/seller-agent/getting-started/quickstart/) — install, run, and make your first API call
- [Publisher Setup Guide](https://iabtechlab.github.io/seller-agent/guides/publisher-setup/) — step-by-step manual configuration

## Documentation Sections

### AI Assistant Setup

- [Claude (Desktop & Web)](https://iabtechlab.github.io/seller-agent/guides/claude-desktop-setup/) — publisher setup via interactive wizard
- [ChatGPT / Codex Setup](https://iabtechlab.github.io/seller-agent/guides/chatgpt-setup/) — OpenAI configuration
- [Developer Setup](https://iabtechlab.github.io/seller-agent/guides/developer-setup/) — infrastructure and credential setup

### API Reference

- [API Overview](https://iabtechlab.github.io/seller-agent/api/overview/) — all 87 endpoints grouped by tag
- [MCP Protocol](https://iabtechlab.github.io/seller-agent/api/mcp/) — 46 MCP tools for Claude, ChatGPT, and buyer agents
- [A2A Protocol](https://iabtechlab.github.io/seller-agent/api/a2a/) — conversational agent-to-agent interface
- [Agent Discovery](https://iabtechlab.github.io/seller-agent/api/agent-discovery/) — `/.well-known/agent.json` and trust registry
- [Authentication](https://iabtechlab.github.io/seller-agent/api/authentication/) — API keys, access tiers, and agent trust
- [Quotes](https://iabtechlab.github.io/seller-agent/api/quotes/) — non-binding price quotes
- [Orders](https://iabtechlab.github.io/seller-agent/api/orders/) — order creation and state machine transitions
- [Change Requests](https://iabtechlab.github.io/seller-agent/api/change-requests/) — post-deal modifications

### Publisher Guide

- [Publisher Setup](https://iabtechlab.github.io/seller-agent/guides/publisher-setup/) — setup checklist (or use the wizard)
- [Deployment](https://iabtechlab.github.io/seller-agent/guides/deployment/) — Docker, CloudFormation, Terraform, and AgentCore
- [AgentCore Deployment](https://iabtechlab.github.io/seller-agent/guides/agentcore-deployment/) — Bedrock AgentCore managed runtime
- [Configuration](https://iabtechlab.github.io/seller-agent/guides/configuration/) — all environment variables
- [Inventory Sync](https://iabtechlab.github.io/seller-agent/guides/inventory-sync/) — GAM, FreeWheel, scheduled sync, overrides
- [Media Kit](https://iabtechlab.github.io/seller-agent/guides/media-kit/) — packages, tiers, featured items
- [Pricing & Access Tiers](https://iabtechlab.github.io/seller-agent/guides/pricing-rules/) — rate card, discounts, yield optimization
- [Approval & HITL](https://iabtechlab.github.io/seller-agent/guides/approval-rules/) — approval gates and guard conditions
- [Buyer & Agent Management](https://iabtechlab.github.io/seller-agent/guides/agent-management/) — API keys, trust, registration

### Architecture

- [System Overview](/docs/en/seller-agent-architecture) — components and how they connect
- [AgentCore Architecture](https://iabtechlab.github.io/seller-agent/architecture/agentcore/) — Bedrock AgentCore deployment topology and data flow
- [Data Flow](https://iabtechlab.github.io/seller-agent/architecture/data-flow/) — sequence diagrams for key workflows
- [Storage](https://iabtechlab.github.io/seller-agent/architecture/storage/) — backend interface and key conventions

### State Machines

- [Order Lifecycle](https://iabtechlab.github.io/seller-agent/state-machines/order-lifecycle/) — 12 states, 20 transitions
- [Change Request Flow](https://iabtechlab.github.io/seller-agent/state-machines/change-request-flow/) — validation and approval pipeline

### Event Bus

- [Event Bus Overview](https://iabtechlab.github.io/seller-agent/event-bus/overview/) — all 22 event types and usage

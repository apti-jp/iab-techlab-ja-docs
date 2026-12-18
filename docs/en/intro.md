---
title: Introduction
---

# Welcome to the IAB Tech Lab Docs

This site collects IAB Tech Lab specifications in their original English and in Japanese translation. Choose a language with the "Japanese" and "English" tabs at the top, then follow the pages in the left navigation.

- First page of the Japanese edition: [/docs/ja/ads-txt-1.1](/docs/ja/ads-txt-1.1)
- First page of the English edition: [/docs/en/ads-txt-1.1](/docs/en/ads-txt-1.1)

---

## About the translations

### Translator, original author and license

| Item | Details |
|------|---------|
| Translation | Advertisers and Publishers Transparency Initiative (APTI) |
| Original author | IAB Technology Laboratory (IAB Tech Lab) |
| License | [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/) |

**Disclaimer**: These translations are not official IAB Tech Lab publications. The translator is responsible for their accuracy.

### Included specifications

#### Transparency and authorization
- **ads.txt 1.1** - A text file specification for publishers to declare their authorized sellers
- **app-ads.txt** - The ads.txt specification for mobile apps
- **sellers.json** - A JSON specification for ad tech providers to publish seller information
- **buyers.json 1.0** - A JSON specification for publishing buyer information
- **SupplyChain Object** - An OpenRTB extension object for identifying every party in the supply chain
- **DemandChain Object 1.0** - A specification for identifying every party in the demand chain

#### Protocols
- **OpenRTB v3.0** - The standard interface for real-time bidding (RTB)

#### Implementation guides and supporting material
- **ads.txt 1.1 Implementation Guide** - A guide to implementing ads.txt
- **CTV app-ads.txt Explainer Guide** - Guidance on ads.txt and app-ads.txt for inventory sharing in CTV/OTT

#### AAMP (Agentic Advertising Management Protocols)
- **AAMP Overview** - An overview of IAB Tech Lab's agentic initiative (AAMP) and how its repositories fit together
- **OpenProposal 1.0** - The core AAMP 3.0 object: a machine-readable description of what is bought and sold, from initial brief to binding commercial terms
- **OpenProposal Changelog / Open Questions** - Changes from draft 1 to 1.0, and how draft 1's open questions were resolved
- **Agentic RTB Framework 1.0** - A specification for using agent-driven containers in OpenRTB and digital advertising
- **Deals API 1.0** - An API specification for synchronizing deal information between buy-side and sell-side platforms
- **Agentic Audiences Systems and Models** - The end-to-end architecture of Agentic Audiences
- **Agentic Audiences Embedding Exchange (Draft v0.1)** - A wire format for exchanging contextual embeddings between agents
- **Agentic Audiences Embedding Taxonomy (Draft v0.1)** - A classification of the embeddings exchanged through Agentic Audiences
- **Agentic Direct** (reference implementation) - A2A and MCP orchestration for OpenDirect v2.1
- **Buyer Agent / Seller Agent** (reference implementations) - AAMP's reference buyer and seller agents, with architecture overviews
- **Registry Agent** (example) - An example agent for the Tech Lab Agent Registry

---

## Using the docs from AI tools (MCP server)

The documentation on this site can be searched and read directly by AI tools through a Model Context Protocol (MCP) server.

### MCP server URL

```
https://iab-docs.apti.jp/mcp
```

### Supported AI tools

Any MCP-capable AI tool can use it, for example:

- **Claude Desktop** - Anthropic's Claude desktop app
- **Claude Code** - Anthropic's CLI tool
- **Cursor** - AI-powered code editor
- **VS Code** - with an MCP extension

Add the URL above to your AI tool's MCP server settings. See each tool's documentation for the exact steps.

---
title: "AAMP Overview"
sidebarTitle: "AAMP Overview"
description: "An overview of IAB Tech Lab's Agentic Advertising Management Protocols (AAMP): what the initiative covers, how its repositories fit together, and which AAMP documents this site carries."
---

> This page is an editorial summary written by APTI for this site. It is not an IAB Tech Lab document. The authoritative description of AAMP is the [AAMP hub repository](https://github.com/IABTechLab/AAMP).

## What AAMP is

AAMP (Agentic Advertising Management Protocols) is the umbrella initiative under which all of IAB Tech Lab's agentic work is developed in partnership with the advertising ecosystem. It is an open-source framework that supports agentic transactions, in which AI agents act for buyers and sellers, in digital advertising.

AAMP is not a single frozen specification. Each component lives in its own repository and is versioned independently with semantic versioning. Releases are published as GitHub tags and release notes, and alignment across repositories is handled through governance coordination. The AAMP hub references the stable releases.

## Release history

| Release | Date | Highlights |
| :--- | :--- | :--- |
| AAMP 2.0 | April 2026 | Transaction-ready Buyer Agent and Seller Agent SDKs ([announcement](https://iabtechlab.com/aamp-2-0-release-brings-transaction-ready-buyer-and-seller-agent-sdks/)) |
| AAMP 2.3 | July 30, 2026 | Enterprise-grade infrastructure, privacy diligence and pricing safeguards ([announcement](https://iabtechlab.com/press-releases/iab-tech-lab-releases-aamp-2-3-bringing-enterprise-grade-infrastructure-and-privacy-diligence-to-agentic-advertising/)) |
| AAMP 3.0 | September 22, 2026 (draft) | OpenProposal introduced for public comment ([announcement](https://iabtechlab.com/press-releases/iab-tech-lab-introduces-aamp-3-0-with-openproposal/)) |
| OpenProposal 1.0 | December 16, 2026 | Version 1.0 of the core AAMP 3.0 object, revised from public comments |

## AAMP repositories

The AAMP hub lists the following repositories.

| Repository | Role | On this site |
| :--- | :--- | :--- |
| [Agentic Direct](https://github.com/IABTechLab/agentic-direct) | Core communication framework and orchestration layer for agent interaction, built on OpenDirect 2.1 with A2A and MCP | [Agentic Direct](/docs/en/agentic-direct) (reference implementation) |
| [Buyer Agent](https://github.com/IABTechLab/buyer-agent) | Reference implementation of demand-side agent logic and decision workflows | [Buyer Agent](/docs/en/buyer-agent), [Architecture](/docs/en/buyer-agent-architecture) |
| [Seller Agent](https://github.com/IABTechLab/seller-agent) | Reference implementation of supply-side coordination and marketplace interaction | [Seller Agent](/docs/en/seller-agent), [Architecture](/docs/en/seller-agent-architecture) |
| [OpenProposal](https://github.com/IABTechLab/OpenProposal) | Standard for publishers to define advertising products and packages and to represent them in RFP responses | [OpenProposal 1.0](/docs/en/openproposal-1.0), [Changelog](/docs/en/openproposal-1.0-changelog), [Open Questions](/docs/en/openproposal-1.0-open-questions) |
| [Registry Agent (Example)](https://github.com/IABTechLab/registry-agent-example) | Example of agent discovery, registration and coordination with the Tech Lab Agent Registry | [Registry Agent](/docs/en/registry-agent) (example code) |
| [Agentic RTB Framework (ARTF)](https://github.com/IABTechLab/agentic-rtb-framework) | Foundation for agent services that run inside a host platform and that the orchestrating platform calls directly | [Agentic RTB Framework 1.0](/docs/en/agentic-rtb-framework-1.0/en) |
| [Agentic Audiences](https://github.com/IABTechLab/agentic-audiences) | Open protocol for exchanging embeddings (identity, contextual and reinforcement signals) between advertising agents | [Systems and Models](/docs/en/agentic-audiences-systems-and-models), [Embedding Exchange](/docs/en/agentic-audiences-embedding-exchange), [Embedding Taxonomy](/docs/en/agentic-audiences-embedding-taxonomy) |

The [Deals API 1.0](/docs/en/deal-api-1.0), which synchronizes deal information between buy-side and sell-side platforms, is the basis for the "Agentic Deals" work in AAMP and is listed in this section as well.

## Documents in this section

- **OpenProposal 1.0**: the core AAMP 3.0 object, describing what is bought and sold from the initial brief to binding commercial terms.
- **OpenProposal Changelog** and **Open Questions**: what changed from draft 1 to 1.0, and where each open question of draft 1 landed.
- **Agentic RTB Framework 1.0**: agent-driven containers for OpenRTB and digital advertising.
- **Deals API 1.0**: an API for synchronizing deal information between platforms.
- **Agentic Audiences Systems and Models**: the end-to-end architecture of Agentic Audiences.
- **Agentic Audiences Embedding Exchange (Draft v0.1)**: a wire format for exchanging embeddings between agents.
- **Agentic Audiences Embedding Taxonomy (Draft v0.1)**: a classification of the embeddings exchanged through Agentic Audiences.

The Agentic Direct, Buyer Agent, Seller Agent and Registry Agent repositories are reference implementations, not specifications. This site carries their main documentation under "Reference Implementations"; commands and code in those pages refer to the repositories themselves.

- **Agentic Direct**: A2A and MCP orchestration for OpenDirect v2.1.
- **Buyer Agent** and **Seller Agent**: the home page and architecture overview of each SDK. Their other guides and API references are on the [Buyer Agent](https://iabtechlab.github.io/buyer-agent/) and [Seller Agent](https://iabtechlab.github.io/seller-agent/) documentation sites.
- **Registry Agent**: an example agent for the Tech Lab Agent Registry. Its repository does not state a license.

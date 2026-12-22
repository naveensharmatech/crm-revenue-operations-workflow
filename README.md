<p align="center"><img src="docs/assets/banner.svg" alt="CRM Revenue Operations Workflow" width="100%"></p>

<h1 align="center">CRM Revenue Operations Workflow</h1>

<p align="center"><strong>A HubSpot webhook gateway and payload-formatting design for revenue-operations automation.</strong></p>

<p align="center">
<img alt="HubSpot" src="https://img.shields.io/badge/HubSpot-CRM-ff7a59?style=flat-square&logo=hubspot&logoColor=white">
<img alt="Zapier" src="https://img.shields.io/badge/Zapier-Integration-FF6B35?style=flat-square&logo=zapier&logoColor=white">
<img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-Code_nodes-F7DF1E?style=flat-square&logo=javascript&logoColor=black">
</p>

## Overview

Revenue operations teams need CRM events they can trust downstream: when a contact or deal changes in HubSpot, other systems should receive clean, consistently mapped data — not raw webhook payloads that every consumer must re-interpret.

This repository documents a middleware design for that flow: capture HubSpot events, transform and normalise the payload with JavaScript code nodes, map fields to a database schema, and persist the result with retry and fallback handling. It is a design and documentation repository; the patterns are intended to be implemented in your own HubSpot, Zapier, and database accounts.

## Architecture

```mermaid
flowchart LR
  A["HubSpot event"] --> B["Webhook middleware"]
  B --> C["Format payload"]
  C --> D["Map fields"]
  D --> E[("Database write")]
  C -.->|invalid payload| F["Retry / fallback"]
```

1. **Capture** — webhook listeners receive HubSpot contact and deal update events.
2. **Transform** — JavaScript code nodes format and normalise the payload: timestamps, casing, types, and nested properties.
3. **Map** — source fields are aligned to database columns with an explicit mapping, so schema changes are visible in one place.
4. **Persist** — the mapped record is written to the database; failures follow retry and fallback logic instead of being dropped silently.

## Key capabilities

| Capability | Purpose |
| --- | --- |
| Webhook listeners | Capture HubSpot contact/deal updates |
| Payload formatting | Transform and normalise data structures |
| Code node examples | JavaScript customisation patterns |
| Field mapping | Database column alignment |
| Timestamp handling | Date/time standardisation |
| Error handling | Retry and fallback logic |

## Documentation

- [Setup Guide](docs/SETUP.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Payload and mapping examples](docs/ARCHITECTURE.md)

## Built by Naveen Sharma

**AI Automation & Integration Engineer | SaaS Implementation Specialist**

- SaaS implementation and workflow QA experience, including Bolt Healthcare (Aug 2022–May 2026, contract): configured intake workflows, conditional logic, and data mapping inside their platform.
- HubSpot, Zapier, Make, and n8n workflow design.

[Portfolio](https://naveensharma.net/) · [Opility](https://opility.com/) · [LinkedIn](https://www.linkedin.com/in/naveensharmatech/)

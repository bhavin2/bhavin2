<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/timeline-dark.svg" />
  <img src="./assets/timeline-light.svg" alt="Bhavin Shah: career timeline" width="100%" />
</picture>

## The story so far

I've spent **14+ years** building connected systems that span device firmware, cloud platforms, and user interfaces. My early work on video streaming and building management taught me how to debug across layers—from codec selection to network packet analysis. That foundation led me into IoT at scale: I architected ingestion pipelines for **1 million** smart water meters on Azure, then moved into smart-appliance connectivity where I integrate Android HMI, provisioning, and device-to-cloud state synchronization.

Today I focus on two frontiers: making appliance troubleshooting intelligent through agentic AI and LLMs, and building enterprise AI products that ground responses in real documents. I shipped ArrowGPT on Azure OpenAI with RAG pipelines serving **20K daily users**, and I'm now developing an AI system that analyzes appliance logs and supervisor states to pinpoint root causes automatically. I work across Kotlin, Python, TypeScript, and cloud platforms—and I'm comfortable moving between embedded concerns, REST API design, and frontend state management.

## Milestone work

| Initiative | Scope | Outcome |
|---|---|---|
| ArrowGPT | Enterprise generative AI on Azure OpenAI | **20K daily users**, **35% faster** response times, citation-backed RAG answers |
| Smart Water Meter Platform | IoT ingestion for ~**1M** devices | Azure DPS, Stream Analytics, Databricks; **25% faster** API responses after load testing |
| Smart Cooking Appliance | Android HMI, provisioning, claiming, OTA | Device-to-cloud state sync, Wi-Fi config, factory reset, commercial laundry connectivity |
| Snapbricks Gateway | IoT stream processing and device management | Vue.js SPA, firmware updates, Wi-Fi/Bluetooth discovery, REST integration |
| Video Management System | RTSP streaming and camera discovery | H.264/MJPEG codecs, WebSocket player, PTZ controls, cross-browser support |
| Secure Building Panels | Multithreaded server and device management | **90%+ code coverage**, 24/7 uptime, WPF Windows application |

<details><summary>Behind ArrowGPT</summary>

I designed and delivered ArrowGPT as a secure, scalable enterprise AI application. The backend uses ASP.NET Core REST APIs deployed on Azure App Service and AKS with Microsoft Entra ID, Managed Identity, and Azure Key Vault for authentication and secrets. I exposed APIs through Azure API Management and implemented OAuth 2.0 and JWT for **20K active users**.

The core innovation is the RAG pipeline: document ingestion with chunking, embedding generation via Azure OpenAI, and hybrid vector search with Azure AI Search. This grounds responses in enterprise documents and provides citations. I integrated LLMs with prompt engineering to deliver context-aware answers with **average response time under 200 ms**. The frontend uses AngularJS components and services bound to the REST APIs.

</details>

## Credentials

- Bachelor of Engineering, Computer Engineering, Gujarat University
- Azure AI Fundamentals (AI-900)

## What's next

[Email](mailto:bhavin44@gmail.com) · [LinkedIn](https://www.linkedin.com/in/bhavin-shah-49726034/) · [GitHub](https://github.com/bhavin2)

## Projects

- [fwaudit](https://github.com/bhavin2/fwaudit) — Offline firmware image auditor for embedded Linux and IoT that extracts containers in memory under safety limits and reports hardcoded credentials, private…
- [pickpath](https://github.com/bhavin2/pickpath) — An offline-first warehouse picking PWA where reconnect conflicts become supervisor exception tasks instead of silently overwritten picks.
- [asofrag](https://github.com/bhavin2/asofrag) — A Python RAG tool for HR teams that answers handbook questions using the policy clauses in force on a specified date and validates citations.
- [mcpgate](https://github.com/bhavin2/mcpgate) — A Python security gateway for the Model Context Protocol that fronts many MCP servers with OAuth bearer validation, per-client tool RBAC, rate limits, audit…
- [falsehit](https://github.com/bhavin2/falsehit) — A FastAPI gateway for LLM teams that caches OpenAI-compatible chat calls with calibrated similarity thresholds, tenant isolation, and measured cost savings.
- [permitflow](https://github.com/bhavin2/permitflow) — A municipal permitting workflow where a declared statechart compiles to PostgreSQL constraints and a trigger, so illegal status transitions are rejected by the…
- [syncboard](https://github.com/bhavin2/syncboard) — A local-first collaborative kanban app: offline edits queue in IndexedDB and sync via a WebSocket relay, with Yjs CRDTs resolving concurrent edits…
- [gridboard](https://github.com/bhavin2/gridboard) — A real-time dispatch console for a grid operator that downsamples under backpressure and marks panels STALE instead of showing old data as live.
- [planprice](https://github.com/bhavin2/planprice) — An offline Go CLI that prices Terraform plans and diffs cost between plans from a pinned AWS price snapshot, with PR-ready Markdown and CI cost gates.

# Nikos Korres — HI-OS Architecture

Systems architect and educational engineer behind **[the [able] way](https://the-able-way.replit.app/the-able-way/)** (*A structure for thinking, making, learning & living*), building **fail-closed cryptographic approval gates** and **process-integrity middleware** for AI agents, n8n workflows, and high-stakes operational pipelines.

---

## Featured Open-Source Demonstrator

### [HI-OS Process Gate — Reference Adapter](https://github.com/nkorres78-bit/hios-gate-reference-adapter)
[![Live Sandbox Smoke Test](https://github.com/nkorres78-bit/hios-gate-reference-adapter/actions/workflows/main.yml/badge.svg)](https://github.com/nkorres78-bit/hios-gate-reference-adapter/actions/workflows/main.yml)

Verify cryptographic payload binding, 1-byte tamper rejection (`409 HOLD`), fail-closed admission (`200 ADVANCE`), and `ONCE_PER_PROCESS` anti-replay in 20 seconds:

- **3-Click Live Browser Demo:** https://the-able-way.replit.app/api/sandbox/gate/demo
- **OpenAPI 3.1 Spec + Zero-Dependency Node.js Client + n8n Workflow Template (MIT):** https://github.com/nkorres78-bit/hios-gate-reference-adapter

---

## Architecture Boundary

- **Open-Source (MIT):** Reference client adapters, OpenAPI contracts, n8n fail-closed templates, and the ephemeral public test sandbox.
- **Closed-Source / Proprietary:** The **HI-OS Process Evidence & PostgreSQL v3 Admission Core** (transactional policy-epoch locking, durable SQL replay accounting, least-privilege DB fencing, and owner-triggered reconciliation) — available for bounded **30-day B2B staging pilots** and partner licensing.

---

## Connect, Research & Pilot Requests

- **Request a 30-Day Staging Pilot:** [Open a structured Pilot Request Issue](https://github.com/nkorres78-bit/hios-gate-reference-adapter/issues/new?template=b2b-pilot-request.yml)
- **Project Website (the [able] way):** https://the-able-way.replit.app/the-able-way/ · [Enterprise & DPIP](https://the-able-way.replit.app/the-able-way/#enterprise-dpip) · [Research](https://the-able-way.replit.app/the-able-way/#research)
- **Zenodo Core Documentation DOI:** https://doi.org/10.5281/zenodo.19036473

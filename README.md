# Awesome-Procurement-Purchasing

# Top Procurement & Purchasing Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Purchase Orders, Approval Workflows & Self-Hosted Procure-to-Pay Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Procurement & Purchasing**. These tools help organizations control buying—from purchase requisitions and vendor selection through purchase orders, goods receipt, and invoice matching—without relying on spreadsheets and email approvals.

**Examples** include Sage Procurement, Coupa, Zip, Procurify, Precoro, Airbase, Order.co, Negotiatus, Jaggaer, GEP SMART, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence**, though it splits between **ERP-embedded purchasing** and **standalone procure-to-pay workflows**. **ERPNext** and **Odoo** provide mature purchasing modules within full ERPs . **Ledgerloop** is the standout standalone option—an AGPL-3.0 procure-to-pay workflow built around **deterministic invoice matching and human approval gates**, with AI confined to PDF parsing and investigation . **VendorBridge** and **manziosee/procure-to-pay-system** demonstrate full RFQ-to-invoice workflows in modern stacks . The gap versus SaaS is supplier network effects and depth: no open-source project matches Coupa's spend intelligence or Jaggaer's supplier management out of the box.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Coupa](https://www.coupa.com/)**  
  Business spend management platform covering procurement, invoicing, expenses, and treasury. Strong on spend visibility and savings tracking; widely adopted by mid-market and enterprise companies.

- **[Zip](https://ziphq.com/)**  
  Intake-to-procure platform that orchestrates purchase requests, approvals, and vendor management across existing ERP and procurement systems. Positioned as a modern front door for procurement.

- **[Procurify](https://www.procurify.com/)**  
  Cloud e-procurement software-as-a-service aimed at making purchasing easy and compatible across operating systems.

- **[Precoro](https://precoro.com/)**  
  Procurement and spend management platform with purchase orders, approvals, budgets, and supplier management. Positioned for mid-sized companies wanting a modern alternative to legacy suites.

- **[Airbase](https://www.airbase.com/)**  
  Procurement and spend management platform combining purchase orders, approvals, and expense tracking; positioned for companies wanting control over SaaS and vendor spend.

- **[Order.co](https://www.order.co/)**  
  Procurement platform focused on automating purchasing for multi-location businesses; combines ordering, invoicing, and spend visibility.

- **[Negotiatus](https://www.negotiatus.com/)**  
  Procurement platform for multi-location businesses; automates purchasing workflows and vendor management.

- **[Jaggaer](https://www.jaggaer.com/)**  
  AI-powered procurement and supplier management platform serving 1,400+ enterprises, managing $2.9 trillion in annual spend and connecting 13 million suppliers globally.

- **[GEP SMART](https://www.gep.com/)**  
  Unified procurement platform covering sourcing, contracts, purchasing, and spend analytics; positioned for enterprises wanting end-to-end source-to-pay.

- **[Sage Procurement](https://www.sage.com/)**  
  Procurement capabilities within Sage's ERP and business management suite; suited for organizations already on Sage financials.

## Open-Source GitHub Projects

- **[Ledgerloop](https://github.com/DylanMerigaud/ledgerloop)**  
  Open-source procure-to-pay workflow (AGPL-3.0) built by a former procurement fintech engineer. **Critical design principle**: invoice matching and approval gates are **deterministic code**, never a model's guess. Matching compares quantities and unit prices line-by-line against PO and goods receipt with a 1% price tolerance, returning clean/exception/duplicate verdicts. The approval engine walks a graph of gates; a bill posts only when every active gate has human approval. AI is confined to reading vendor PDFs into structured invoices and an "investigator" agent that proposes recommendations—never holds the pen on outcomes . **Best for**: teams wanting a self-hosted procure-to-pay workflow where payment decisions are exact and repeatable.

- **[VendorBridge](https://github.com/Dhruv3595/VendorBridge)**  
  Full-stack procurement and vendor management ERP (Node.js + PostgreSQL + React) covering **vendor management, RFQ processing, quotation comparison, approval workflows, purchase order generation, invoicing, and procurement analytics**. Demo accounts for Admin, Officer, Manager, and Vendor roles . **Best for**: teams wanting a working RFQ-to-invoice reference implementation with role-based access.

- **[manziosee/procure-to-pay-system](https://github.com/manziosee/procure-to-pay-system)**  
  Comprehensive Procure-to-Pay system with Django REST API backend and React TypeScript frontend, featuring **multi-level approval workflows** and AI-powered document processing. Supports Staff, Approver Level 1/2, and Finance roles; OCR for image-based documents, PDF text extraction, and proforma/receipt validation . **Best for**: teams wanting a Python/Django backend with multi-level approvals and document processing.

- **[ERPNext](https://github.com/frappe/erpnext)**  
  Open-source ERP (GPL-3.0) with **material requests, RFQs with a supplier portal, and scorecards** in one system. Multi-level workflows and budget controls are documented. Frappe Cloud hosting from $5/month . **Best for**: SMBs wanting purchasing inside a complete open-source ERP with a path to managed hosting.

- **[Odoo Purchase](https://github.com/odoo/odoo)**  
  Open-source ERP (LGPL-3.0) with purchase orders, approvals, receiving, and supplier invoices. Two-step approval with optional third above an amount threshold. Odoo Community is free to self-host; hosted plans start around $20/user/month. **Best for**: organizations wanting modular purchasing alongside CRM, inventory, and accounting.

- **[Enterprise-DNA-OS Purchasing for Claude Code](https://github.com/Enterprise-DNA-OS/purchasing-for-claude-code)**  
  MIT-licensed purchasing system that is "just a database and Claude Code." Covers **purchase orders, receipts, invoice differences, and budget commitments** in a database you own. Includes **34 CLI commands and 35 slash recipes** for weekly purchasing jobs: approvals, late deliveries, invoice matching, budget headroom . **Best for**: purchasing administrators wanting AI-agent-driven purchasing workflows without a SaaS platform.

### Additional Strong Open-Source Options

- **OpenTradeIntel** — Apache-2.0 procurement and B2B sourcing intelligence engine. Queries EU public procurement notices from the official TED Search API, normalizes them into typed tenders, and ranks them against a local supplier catalog. Deterministic 0–100 matching with component breakdown; no API key, LLM, or database required by core features . **Best for**: sourcing teams wanting public tender intelligence without external AI dependencies.
- **OpenProcurement (Prozorro)** — Open-source e-procurement system (Apache-2.0) developed for Ukraine's public procurement. Modeled on the Open Contracting Data Standard, with centralized database and API integration across 50+ platforms. Used for government tenders, asset sales, and defence procurement . **Best for**: public-sector procurement and transparent tendering workflows.
- **Rakit** — Laravel ERP starter kit (MIT) with inventory, purchasing, and sales on a stock ledger. Purchasing supports draft, submit, approve, and receive with approval as its own permission. SQLite by default; 7 releases in 6 months . **Best for**: Laravel/PHP teams wanting a purchasing foundation with traceable stock movements.

**Frameworks for building custom systems**: For **deterministic procure-to-pay with human approval gates**, **Ledgerloop** is the only open-source project explicitly designed around "the model never holds the pen" . For **a working RFQ-to-invoice reference implementation**, **VendorBridge** or **manziosee/procure-to-pay-system** demonstrate the full workflow . For **purchasing inside a complete ERP**, **ERPNext** or **Odoo** are the mature choices . For **AI-agent-driven purchasing with CLI access**, **Enterprise-DNA-OS** provides database-plus-agent workflows . For **public tender intelligence**, **OpenTradeIntel** and **OpenProcurement** address sourcing and transparency use cases . None of these match Coupa's spend intelligence or Jaggaer's supplier network out of the box—open-source gives you workflow and data ownership, not the network effect.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Deterministic matching vs. AI**: Ledgerloop's core design principle is that invoice matching and approval gates must be exact, repeatable code—AI only parses PDFs and proposes recommendations . Evaluate AI-procurement tools against this standard before trusting them with payment decisions.
- **Open-source purchasing comes from two paths**: ERP-embedded modules (ERPNext, Odoo) provide mature purchasing within full ERPs ; standalone workflows (Ledgerloop, VendorBridge, manziosee) focus specifically on procure-to-pay . Choose based on whether you need an ERP or a focused purchasing tool.
- **Approval workflows vary significantly**: Odoo documents two-step approval with optional third above an amount threshold; ERPNext documents multi-level workflows and budget controls. Verify approval capabilities against your controls requirements.
- **Open source removes the license fee, not the cost**: Hosting, implementation, upgrades, and support remain. Only Frappe and Odoo publish prices for their hosted services .

---

**Made for procurement leaders, finance teams, and developers evaluating purchasing and spend management infrastructure.**  
Let's be honest about the gap between enterprise procurement suites and open-source purchasing workflows.

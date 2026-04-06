# Preconstruction Intelligence Platform

## 1. Project Overview

Preconstruction Intelligence Platform is a **web platform for turning construction plan sets into structured scope reviews and bid-ready outputs** for specialty structural subcontractors. It replaces slow, error-prone manual review workflows with a **document-first pipeline**: teams upload PDFs, the system extracts and organizes information, and AI-assisted analysis produces **evidence-linked determinations** that feed review, correction, and export—not one-off chat transcripts. The product is designed for **high-stakes preconstruction**, where traceability and consistency matter as much as speed.

## 2. My Role

**Sole architect, product designer, and developer.**

I owned the product end-to-end: **problem framing and scope**, **system and data architecture**, **written specifications** (behavior, data contracts, and operational rules a team could build from), and **hands-on implementation** across the database, API surface, frontend, and worker service. I prioritized phases using **domain research**, **risk-driven requirements** (auditability, liability-sensitive UX), and **incremental validation** against real project samples—not a big-bang rewrite.

## 3. Architecture Overview

### System diagram

```mermaid
flowchart TB
  subgraph Client["Browser"]
    UI["Web application"]
  end

  subgraph Supabase["Managed backend"]
    Auth["Authentication"]
    DB[("PostgreSQL + Row Level Security")]
    Store["Object storage\n(PDFs, extracted text, artifacts, exports)"]
  end

  subgraph Worker["Background worker (container)"]
    Q["Job queue poller\n(leases, retries, idempotency)"]
    H["Job handlers\n(ingestion, AI calls, validation, export)"]
  end

  subgraph AI["External AI platform"]
    LLM["Large language model APIs\n(citations-capable analysis, structured follow-ups)"]
    Files["Document hosting for model context"]
  end

  UI --> Auth
  UI --> DB
  UI --> Store
  Q --> DB
  H --> DB
  H --> Store
  H --> LLM
  H --> Files
```

### Core components (what each does)

- **Web application** — Authenticated UI for projects, versions, uploads, and (as built out) review status and outputs; calls server APIs and reflects long-running work via queries and refresh patterns.
- **PostgreSQL (with RLS)** — **Multi-tenant system of record**: projects, document inventory, queued work, normalized review results, human corrections, and audit-oriented metadata—not ad hoc JSON as the primary store.
- **Object storage** — Durable files (source PDFs, extracted text, generated workbooks, pipeline artifacts) with paths tied to database records.
- **Background worker** — Pulls **queued jobs** with **leasing and retries**, runs CPU- and IO-heavy steps without blocking the browser, and coordinates **deterministic** and **model-assisted** stages.
- **AI provider integration** — **Long-context document analysis** with **native citation-style grounding** where supported, plus **separate structured passes** where API constraints require it; raw model outputs are treated as **candidates**, not the database truth.
- **Specifications & domain docs** — Blueprint-style documents that define pipeline stages, validation rules, and contracts so implementation stays aligned with product intent.

## 4. Key Product Decisions

| Decision | Why |
|----------|-----|
| **Canonical relational model for reviewed scope** | Business output must be queryable, diffable, and exportable; storing "one big AI blob" breaks reporting, corrections, and revision comparison. |
| **Explicit multi-stage job pipeline** | Plan-set processing is **minutes, not milliseconds**; a queue with status and retries gives predictable operations, failure recovery, and room to add steps without redesigning the UX. |
| **Separate browser app and worker service** | Keeps the UI responsive, isolates heavy PDF and ML-adjacent work in a **container-friendly** runtime, and matches how teams deploy and scale in practice. |
| **Multi-tenancy via database-enforced access rules** | Row-level security aligns **data isolation** with a **single shared schema**—simpler ops than per-tenant databases while still enforcing company boundaries in the data layer. |
| **Evidence-linked results at the product level** | For preconstruction, **"why does the system say this?"** is as important as the answer; grounding is a product requirement, not an implementation detail. |
| **First-class human corrections with provenance** | Experts must override the model; corrections need **taxonomy and rationale** so exports and audits remain defensible. |
| **Deterministic extraction and validation around non-deterministic AI** | **OCR, parsing, normalization, and gates** stay in code; the model focuses on judgment under constraints—balancing cost, debuggability, and repeatability. |
| **Phased delivery toward estimate and delta features** | **Core review trust** (ingest → analyze → correct → export) comes before advanced estimating and **revision-to-revision** comparison, which depend on stable canonical data. |

## 5. Technical Stack

| Layer | Technology |
|--------|------------|
| **Frontend** | Next.js (App Router), React, TypeScript, Tailwind CSS, component library (Radix-based UI kit), TanStack Query |
| **Backend (API)** | Next.js route handlers and server-side integration with auth and storage |
| **Database & auth** | Supabase (PostgreSQL, JWT auth, row-level security policies) |
| **Storage** | Supabase Storage (segmented buckets for sources, text, artifacts, outputs) |
| **Worker** | Python (job polling, handlers, validation libraries, spreadsheet generation tooling), containerized deployment |
| **AI / ML (product)** | Commercial LLM APIs; PDF text and table extraction libraries; optional OCR; prompt and schema design documented internally |
| **Infrastructure (typical)** | Managed Postgres and storage from Supabase; worker on a container platform; web on a managed Node host |
| **Testing / quality** | Fixture-driven regression mindset for pipeline accuracy; linting and typechecking in the web app; benchmark and scoring concepts defined in project docs |

## 6. AI & Intelligent Features

**Problem the AI solves for the user:** Reading large, heterogeneous plan sets and narratives to **surface scope judgments and quantities** that would take an expert many hours—while still allowing **human override** when documents are ambiguous or noisy.

**Approach (product-level):** A combination of **document extraction and layout-aware text processing**, **keyword and structural signals** from deterministic passes, and **LLM-based analysis** with **page- or block-level grounding** where the API supports it. Follow-up passes can use **structured output** when that does not conflict with citation-style features. The workflow is **asynchronous**: users upload and track progress rather than waiting on a single chat response.

**How it fits the workflow:** Uploads land in storage and trigger **queued work**; the system moves through **ingestion → analysis → validation → normalization** into structured records; reviewers see **confidence and provenance** (as the UI matures) and apply **corrections** before export.

*No model weights, training data, proprietary prompts, or step-by-step pipeline code are described here.*

## 7. Product Development Methodology

Delivery is organized into **numbered phases** (foundation → data model → worker queue → upload/ingestion → AI review and validation → review/correction UX → exports → estimating → revision comparison → calculators and polish). Each phase has **explicit acceptance ideas** (e.g., end-to-end paths, benchmark fixtures, liability-oriented UX gates).

**Prioritization:** **Risk-first**—get tenancy, auth, schema correctness, and job orchestration right before scaling AI surface area; **trust-first**—evidence, corrections, and export discipline before advanced estimator automation.

**Progression:** A working **authenticated product shell** and **database backbone** precede **worker automation** and **AI-heavy steps**; **estimating** and **delta** work are sequenced behind a trustworthy review core.

**QA / validation:** Emphasis on **regression fixtures** built from real historical jobs (redacted where needed), scoring scope outcomes against expert baselines, and **pre-export checks** so low-trust items are visible—not silently shipped.

## 8. Current Status

**✅ Complete**
- Product and technical **blueprint/spec** aligned to implementation tasks
- **Monorepo** layout: web app, worker service, shared migrations
- **Authentication**, tenancy-aware **project management** UI patterns
- **PostgreSQL schema**, enums, **RLS**, and related migrations for the core domain
- **Job queue** model (status, leasing, retries, idempotency concepts) and **worker skeleton**
- **Storage** buckets conceptually separated by purpose

**🔧 In progress**
- **Upload-to-queue** path (browser → storage → records → intake jobs) and hardening
- **Worker handlers** for full ingestion through review stages

**📋 Planned**
- End-to-end **extraction and indexing**, **AI scope analysis**, validation and **normalization** into final tables
- **Review UI** with confidence and evidence experience; **correction** workflows
- **Workbook/report export** with acknowledgment gates for low-confidence items
- **Estimator** features pending finalized business worksheets and templates
- **Revision comparison (delta)** and **field calculators**
- Broader **multi-user roles**, dashboard analytics, and Q&A over canonical data

## 9. What This Project Demonstrates

- **Systems thinking:** Multi-service architecture (web, worker, DB, storage, external AI) with clear separation of concerns
- **Product ownership:** Phased roadmap, scope discipline, and tradeoffs spelled out for **trust, cost, and operability**—not just "feature complete"
- **Technical program skills:** Spec writing, **schema and API contracts**, migration discipline, and coordination of **async workflows**
- **AI product judgment:** Using models where they add leverage; **constraining** them with validation, human corrections, and export gates
- **Domain-aware delivery:** Designing for **regulated-feeling** B2B workflows (evidence, audit, defensible overrides) without optimizing only for demo polish
- **Execution breadth:** Comfortable spanning **frontend UX**, **backend integration**, **SQL/RLS**, and **Python worker** operations

---

*This README is intended for portfolio and recruiting contexts. It intentionally omits proprietary business rules, prompts, internal folder maps, and implementation specifics that would enable cloning or replicate competitive differentiation.*
# Preconstruction-Intelligence-Platform

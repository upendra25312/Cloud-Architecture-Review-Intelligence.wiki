# Cloud Architecture Review Intelligence — Product Requirements Document

**Version:** 1.2  
**Status:** Active — Audit Remediated  
**Authors:** Architecture & Product Leadership Team  
**Last Updated:** 2026-05-09  
**GitHub Repo:** [Cloud-Architecture-Review-Intelligence](https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence)  
**Change Log:** v1.2 — Incorporates all findings from [PRD Audit Report v1.1](PRD-Audit-Report): 3 Critical fixes (C-01 Vision IaC, C-02 Model Router preview risk, C-03 rule count 14→16), 8 Major fixes (M-01 RBAC clarification, M-02 gpt-4.5-preview pricing/exclusion, M-03 auth architecture, M-04 SVG Vision handling, M-05 eval corpus 50+ fixtures, M-06 Guardrail 6, M-07 adoption KPIs, M-08 PDF export spec), plus: Admin Dashboard (Section 6.8, FR-DASH-001..010), Rate Limiting (Section 6.9, FR-RATE-001..007), Reviewer Notes on Findings without state transition (FR-FIND-015..018, PATCH `/api/reviews/{id}/findings/{findingId}/note`), User Authentication Architecture (Section 9.10, FR-AUTH-001..005), Future Multi-Cloud Review design (Section 6.10, FR-MULTI-001..006: separate Foundry agents per cloud provider with provider-specific MCP Server and vector store), and **Project Workspace** (Section 6.11, FR-PROJ-001..015): first-class project entity with `arbprojects` Table Storage table, project-prefixed blob storage (`{projectId}/...`), 8 new project management Functions (22 → 30 total), full-project ZIP export, and read-only SAS share links.

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement](#2-problem-statement)
3. [Product Vision & Strategic Goals](#3-product-vision--strategic-goals)
4. [Target Personas & Use Cases](#4-target-personas--use-cases)
5. [Competitive Landscape](#5-competitive-landscape)
6. [Functional Requirements](#6-functional-requirements)
   - 6.1 Document Upload & Extraction
   - 6.2 AI Review Engine
   - 6.3 Findings Management
   - 6.4 Scorecard & Dashboard
   - 6.5 Export & Artifact Generation
   - 6.6 Review History & Audit Trail
   - 6.7 Admin & Observability
   - 6.8 Admin Dashboard (NEW v1.2)
   - 6.9 Rate Limiting (NEW v1.2)
   - 6.10 Future: Multi-Cloud Review
   - 6.11 Project Workspace (NEW v1.2)
7. [Non-Functional Requirements](#7-non-functional-requirements)
8. [AI Agent Architecture](#8-ai-agent-architecture)
9. [Security & Compliance Requirements](#9-security--compliance-requirements)
10. [Cost Model & Budget Governance](#10-cost-model--budget-governance)
11. [Success Metrics & KPIs](#11-success-metrics--kpis)
12. [Roadmap](#12-roadmap)
13. [Assumptions & Constraints](#13-assumptions--constraints)
14. [Risks & Mitigations](#14-risks--mitigations)
15. [Glossary](#15-glossary)
16. [AI Evaluation Framework (Evals)](#16-ai-evaluation-framework-evals)

---

## 1. Executive Summary

**Cloud Architecture Review Intelligence (CARI)** is a project-scoped Azure architecture review workspace that transforms how cloud architects, pre-sales engineers, and solution architects produce Architecture Review Board (ARB) artifacts. CARI ingests customer-uploaded documents — High-Level Designs, Statements of Work, Infrastructure-as-Code manifests, and architecture diagrams — then extracts evidence, executes an AI-powered review against Microsoft's Well-Architected Framework (WAF), Cloud Adoption Framework (CAF), and Azure Landing Zone (ALZ) rubrics, and produces scored findings with full traceability, reviewer override capability, and exportable artifacts. The result is a structured, repeatable, exportable review output — not a chat conversation, and not a static checklist.

CARI addresses a critical gap in the Azure ecosystem: between the depth of the WAF/CAF/ALZ frameworks and the practical reality of time-constrained pre-sales and architecture engagements. Today, a first-pass architecture review for a net-new Azure workload requires anywhere from four to twelve hours of manual effort — researching regional service availability, cross-referencing pricing, validating identity and network topology against security baselines, and writing findings that a review board can act on. CARI compresses this to a sub-two-minute AI-assisted pass, producing findings that meet the bar of an ARB submission while preserving full human reviewer authority over every output. The human decides — the model recommends.

From an alliance and pre-sales perspective, CARI operates as a force-multiplier across the three major cloud providers' partner ecosystems. While the current implementation targets Azure workloads, the architecture's trust model, deterministic rules engine, and export contract are explicitly designed for extension to AWS Well-Architected and GCP Architecture Framework reviews. This positions CARI as a cloud-agnostic architecture intelligence platform for partner organizations who manage multi-cloud customer portfolios. Alliance partners at Microsoft, AWS, and GCP benefit directly: CARI reduces time-to-proposal, accelerates deal qualification, and produces customer-ready artifacts that demonstrate rigorous due diligence — a tangible differentiator in competitive bids.

The product is live on Azure (M1 complete) with a $60/month hard budget cap, deployed in East US 2, and built entirely on Managed Identity — no stored API keys. The AI backbone is Azure AI Foundry Agents API (gpt-4.1-mini GlobalStandard, 100K TPM) with a 3-file vector knowledge store and live Microsoft Learn grounding via MCP Server. The architecture was deliberately constructed to maintain sub-$0.05 cost per review while delivering enterprise security posture, making CARI viable for both high-volume partner programs and individual architect teams.

---

## 2. Problem Statement

### 2.1 Current Pain Points by Persona

#### Cloud Architects (Azure)

Manual ARB preparation consumes 4–12 hours per engagement. Architects must simultaneously hold in working memory: the customer's design, regional service availability constraints, WAF/CAF/ALZ rubric requirements, pricing assumptions, and the specific output format that the review board expects. There is no consistent tooling to assist this process. Findings are written ad hoc, traceability to source documents is weak, and different architects produce materially different outputs for equivalent designs — making portfolio-level review or audit difficult. When a finding is challenged, the architect must manually re-trace their reasoning back to the source document or framework reference.

Quantified impact:
- **4–12 hours** per architecture review (first-pass to ARB-ready artifact)
- **30–50% rework rate** on findings that fail ARB scrutiny due to insufficient evidence citation
- **No audit trail** for reviewer override decisions — compliance risk in regulated industries
- **Zero reuse** across similar project reviews — each review starts from a blank page

#### Pre-Sales / Solutions Architects

Pre-sales cycles demand rapid first-pass assessments: does this service exist in the customer's required region? Is the proposed service tier priced within the customer's budget envelope? Are there known blockers in the customer's security or compliance posture? Currently, pre-sales architects synthesize this from scattered sources — Azure pricing calculator, regional availability tables, security documentation — with no unified workflow. The typical pre-sales architecture assessment takes 2–6 hours and produces an artifact that is difficult to reuse or version-control.

Quantified impact:
- **2–6 hours** per pre-sales assessment
- **15–25% miss rate** on regional service availability gaps in first proposals
- Customer-facing artifacts are **inconsistently formatted**, reducing credibility in competitive bids
- **No structured handoff** from pre-sales assessment to post-sale architecture review

#### Alliance Partners (Microsoft, AWS, GCP)

Partner organizations manage dozens to hundreds of concurrent customer engagements across multiple cloud providers. Each provider's review framework (WAF, AWS Well-Architected, GCP Architecture Framework) has its own structure, scoring model, and output expectations. Partners lack a unified tool to execute these reviews consistently. Reviews are frequently ad hoc, quality varies by individual consultant, and there is no mechanism to enforce framework compliance or capture institutional knowledge across the partner practice.

Quantified impact:
- **No standardized review process** across partner teams — quality is person-dependent
- **40–60% of partner-led reviews** do not produce a structured, exportable artifact in the first pass
- Framework version drift: partners often work from outdated WAF/CAF versions rather than live documentation
- No mechanism to demonstrate review rigor to cloud provider alliance teams during QBRs

#### Senior Directors (Cloud Solutions Architecture)

Senior Directors need fast, structured visibility into the architecture posture of deals in the pipeline. Currently, this requires a verbal briefing or a manually assembled slide deck — neither of which is structured, searchable, or reusable. There is no mechanism to see across a portfolio of reviews: which services are most commonly flagged, which regions have the most blockers, which customers have Critical findings open.

Quantified impact:
- **1–3 hours per deal** to assemble a briefing from architect notes
- No portfolio-level analytics — every review is siloed
- No ability to audit reviewer decisions after the fact

#### Cloud Engineers

Engineers need clarity on scope: which specific services are in scope, which findings have implementation consequences, and what the reviewer decided about each finding. Without a structured review artifact, engineers must interpret free-text design documents and meeting notes, leading to misaligned implementations and expensive rework.

---

## 3. Product Vision & Strategic Goals

### 3.1 Three-Year Vision

> By 2029, CARI is the standard review instrument for Azure architecture engagements across Microsoft's partner ecosystem — replacing ad hoc manual review with a structured, AI-assisted workflow that any architect can execute in under five minutes, producing exportable artifacts that meet the bar of formal ARB submission, with full traceability to evidence and framework references.

CARI extends to AWS and GCP review frameworks, enabling alliance partners to run multi-cloud portfolio reviews from a single workspace. Review output feeds directly into governance workflows, compliance audits, and executive reporting — eliminating the manual assembly of architecture posture summaries.

### 3.2 Strategic Goals

| # | Goal | Measurable Success Criteria | Timeframe |
|---|------|-----------------------------|-----------|
| **SG-1** | Reduce architect time-to-artifact | First-pass ARB artifact in ≤ 5 minutes end-to-end (upload → export). P95 review latency < 120 seconds. Review completion rate > 80%. | Q4 2026 |
| **SG-2** | Establish framework-grounded AI review quality | AI finding accuracy ≥ 85% (reviewed against expert panel). Fallback-to-parametric-knowledge rate < 10%. T3 (Microsoft Learn) citation rate > 60% on informational findings. | Q2 2027 |
| **SG-3** | Enable partner-scale multi-cloud portfolio reviews | Multi-cloud review support (Azure + AWS + GCP) available. Partner organizations can run > 500 reviews/month at < $0.05/review. Portfolio-level dashboard available for Senior Directors. | Q4 2027 |

---

## 4. Target Personas & Use Cases

### Persona 1: Sales Architect

**Description:** Works in a cloud provider or partner sales team. Responsible for first-pass qualification of new customer opportunities — establishing whether the proposed Azure services are a fit for the customer's requirements (region, compliance, price point).

**Primary Job-to-be-Done:** Quickly determine whether a proposed Azure architecture is viable for the customer's constraints, and produce a customer-ready artifact that demonstrates due diligence.

**Key Pain Points:**
- Spends 2–4 hours per deal researching region and service availability manually
- Artifact quality is inconsistent across the team — no standard template
- Cannot demonstrate that the review was grounded in current Microsoft documentation

**Use Cases:**

1. **Regional Fit Assessment:** Upload customer SOW with a list of required Azure services. CARI flags services not available in the customer's required region (e.g., a specific AI service not yet GA in UAE North), generates a findings export, and provides a Microsoft Learn citation for each availability gap.
2. **Pre-bid Architecture Sanity Check:** Upload a competitor's proposed HLD (supplied by the customer). CARI scores it against WAF domains and produces a structured finding set with Critical/High items highlighted — used to build a differentiated counter-proposal.
3. **Customer-Facing Architecture Snapshot:** Export a scorecard PDF showing which WAF domains are covered and which have open findings — used in a customer presentation to demonstrate rigor.

---

### Persona 2: Pre-Sales / Solutions Architect

**Description:** Translates customer requirements into a scoped Azure design. Owns the handoff from sales qualification to post-sale architecture. Must balance technical rigor with speed — proposals are often due in 48–72 hours.

**Primary Job-to-be-Done:** Produce a scoped, evidence-grounded architecture review that can be handed to the post-sale team without rework.

**Key Pain Points:**
- Must simultaneously address security, reliability, cost, and operations domains in every review — no structured assist
- Evidence traceability is weak: the reviewer's reasoning is not captured, making handoff lossy
- No mechanism to record which assumptions were made (e.g., "we assumed BCDR is out of scope") in a structured, auditable way

**Use Cases:**

1. **Requirements-to-Design Review:** Upload customer requirements document and proposed HLD. CARI extracts evidence, runs AI review, produces findings with domain scores. Pre-sales architect accepts/rejects/edits each finding, adding context. Exports the annotated artifact for the handoff package.
2. **Exclusion Documentation:** For out-of-scope services or domains, the architect uses CARI's reviewer override to mark findings as "excluded — not in scope" with a note. This creates an auditable record of what was explicitly descoped.
3. **Service Assumption Validation (Q2 2026):** Upload the proposed service list. CARI checks each service against the region + compliance matrix and flags assumptions (e.g., "Premium tier assumed for SLA compliance — customer has not confirmed tier selection").

---

### Persona 3: Cloud Architect

**Description:** Technically deep architect responsible for designing and validating Azure workloads. Uses CARI as a checklist validation and evidence collection tool — not as a substitute for architectural judgment, but as a structured instrument for capturing and communicating that judgment.

**Primary Job-to-be-Done:** Produce a complete, traceable ARB submission artifact that can be defended under board scrutiny, with every finding tied to evidence and every reviewer decision recorded.

**Key Pain Points:**
- ARB submissions without traceability are rejected — finding must cite a source document or framework reference
- Manual review misses findings in domains outside the architect's specialty (e.g., a security-specialist architect may under-report cost findings)
- No reusable project record — each review is ephemeral

**Use Cases:**

1. **Full WAF Review with Evidence:** Upload HLD, IaC (Terraform), and architecture diagrams. CARI extracts evidence from all three, runs the 14-rule deterministic engine plus AI review across all 6 WAF domains, and produces scored findings with source citations. Architect reviews each finding, accepts or edits, and exports the ARB submission package.
2. **Reviewer Override with Audit:** For a finding the architect disagrees with (e.g., a network finding that the IaC already addresses), the architect sets state to `rejected` with a note. This decision is recorded in the audit trail with timestamp and reviewer identity — creating a defensible record for compliance.
3. **Reusable Project Record:** A completed review is stored as a project record. Six months later, a post-implementation review can compare the original ARB findings against the actual deployed configuration, using CARI as a point of continuity.

---

### Persona 4: Cloud Engineer

**Description:** Implements the approved architecture. Uses CARI's review output to understand scope, translate findings into implementation tasks, and verify that the design they are building matches what was reviewed.

**Primary Job-to-be-Done:** Understand precisely which services, configurations, and constraints are in scope, and what the reviewer decided about each implementation-relevant finding.

**Key Pain Points:**
- Free-text design documents are ambiguous — engineers make scope assumptions that cause rework
- No structured list of implementation-relevant findings to drive sprint planning
- Cannot distinguish a finding that was accepted, rejected, or escalated — all look the same in a static document

**Use Cases:**

1. **Implementation Backlog from Findings:** Filter CARI findings by severity (Critical/High) and reviewer state (accepted, accepted-with-edits). Export a structured list of implementation-required items with context notes from the reviewer.
2. **IaC Validation Cross-Reference:** Upload the deployed IaC alongside the original design IaC. CARI extracts both and surfaces diffs relevant to accepted findings — flagging implementation gaps before go-live.
3. **Scope Clarification:** Use the reviewer's `missingEvidence` and `exclusions` fields to identify what was explicitly out of scope — reducing ambiguity-driven scope creep.

---

### Persona 5: Senior Director, Cloud Solutions Architecture

**Description:** Leads an architecture or pre-sales team. Needs fast, structured visibility into the architecture posture of deals in the pipeline. Not involved in individual finding review, but accountable for the quality and consistency of team outputs and for reporting to cloud provider alliance teams.

**Primary Job-to-be-Done:** Assess architecture posture across the pipeline at a glance, identify systemic issues (recurring Critical findings, regional gaps, service misuse patterns), and demonstrate review rigor to alliance partners.

**Key Pain Points:**
- No portfolio visibility — reviews are siloed per project
- QBR reporting requires manual assembly of review outcomes
- Cannot validate that team reviews are following framework standards without reading each artifact

**Use Cases:**

1. **Pipeline Architecture Posture Review:** View a portfolio dashboard showing all active reviews, their scorecard results by domain, and any open Critical findings. Identify deals with unresolved Critical blockers before they reach ARB.
2. **Alliance QBR Artifact:** Export an anonymized portfolio summary showing review volume, finding distribution by severity, and framework domain coverage — used in Microsoft/AWS/GCP alliance QBRs to demonstrate partner review rigor.
3. **Team Quality Calibration:** Compare scorecard distributions across team members reviewing similar workload types. Identify systematic under-scoring in specific domains (e.g., all team members consistently score Cost Optimization low) and drive calibration.

---

## 5. Competitive Landscape

### 5.1 Comparison Matrix

| Dimension | CARI | Manual ARB Process | Generic AI (Copilot, Gemini, GPT-4) | Azure Advisor | AWS Well-Architected Tool |
|-----------|------|--------------------|--------------------------------------|---------------|--------------------------|
| **Time to first artifact** | < 5 min | 4–12 hours | 30–60 min (prompt engineering required) | Instant (for deployed resources) | 2–4 hours (questionnaire) |
| **Input type** | Customer documents (PDF, IaC, HLD) | Human memory + docs | Unstructured prompt | Live Azure resource graph | Questionnaire answers |
| **Framework grounding** | WAF + CAF + ALZ + live MCP | WAF + CAF (human recall) | Parametric knowledge (stale) | Azure Advisor rules | AWS WA Framework |
| **Output structure** | Scored findings, domain scorecard, exportable | Free-text notes | Free-text | Recommendations list | Structured report |
| **Evidence traceability** | Per-finding evidence basis + source tier | Manual — often none | None | N/A (advisor knows the config) | None |
| **Reviewer authority** | Full (draft → accepted → rejected → escalated) | Implicit | None | None | None |
| **Audit trail** | Yes — immutable per decision | No | No | No | No |
| **Cost per review** | < $0.05 | ~$500–2,000 (architect hours) | ~$0.10–$0.50 (API) + prompt effort | Free | Free |
| **Multi-cloud** | Azure now, AWS/GCP roadmap | Framework-dependent | Varies by prompt | Azure only | AWS only |
| **Export formats** | JSON, PDF, Excel (roadmap) | Manual Word/PPT | Copy-paste | Export advisor data | PDF/Excel |
| **Repeatable process** | Yes — same inputs → same structured output | No — person-dependent | No — prompt-dependent | Yes (for same resource state) | Partially |

### 5.2 Differentiation Narrative

**vs. Manual ARB Process:** CARI does not replace the architect — it eliminates the mechanical labor of evidence gathering, framework cross-referencing, and finding structuring. The architect's judgment is captured as reviewer decisions with notes, not lost in a meeting. The artifact is produced in minutes rather than hours, and the traceability that manual review cannot provide is built in by design.

**vs. Generic AI Assistants:** Generic AI assistants are answer-scoped: they respond to one prompt, have no persistent project memory, cannot extract structured evidence from uploaded documents, do not produce a repeatable artifact, and their knowledge of Azure service availability and pricing is parametric (stale). CARI is project-scoped: it maintains a review workspace, executes a deterministic rules engine before the AI pass, always cites sources with trust tier labels, and produces a structured exportable contract. The 4-tier trust model means CARI's outputs are explicitly grounded and explicitly disclaimed — generic AI assistants provide no such transparency.

**vs. Azure Advisor:** Azure Advisor is a deployed-resource intelligence tool — it requires live Azure resources to analyze. CARI operates on design documents before deployment, enabling pre-deployment review. CARI also covers organizational and process domains (governance, operational excellence) that Advisor cannot assess from resource configuration alone.

**vs. AWS Well-Architected Tool:** The AWS WA Tool requires a manual questionnaire and produces a structured report for AWS workloads. It has no document extraction, no AI review pass, and no cross-provider applicability. CARI's roadmap targets AWS WA framework integration — enabling a partner to run equivalent reviews for AWS workloads from the same workspace, rather than context-switching between provider-specific tools.

> **Key differentiator principle:** CARI recommends; the human decides. Every AI-generated finding is a draft until a human reviewer accepts, edits, rejects, or escalates it. This is not an advisory tool that outputs answers — it is a workflow product that structures the review process and captures the reviewer's authority.

---

## 6. Functional Requirements

### 6.1 Document Upload & Extraction

CARI processes two complementary document modalities: **textual content** (extracted via Azure Document Intelligence) and **visual content** (analyzed via Azure AI Vision Computer Vision). Architecture diagrams, network topology exports, Visio/draw.io images, and embedded screenshots in PDFs carry rich structural information that text extraction alone cannot capture. Azure AI Vision's image analysis, object detection, and spatial understanding capabilities are applied to all uploaded images and to image pages within uploaded PDFs, producing a visual evidence layer that feeds the rules engine and the Foundry agent alongside the text-extracted evidence.

#### 6.1.1 Text Extraction Requirements

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-DOC-001 | System SHALL accept PDF, DOCX, PPTX, PNG, JPEG, SVG, and JSON/HCL file uploads per project review | P0 | Max 50 MB per file, 10 files per review |
| FR-DOC-002 | System SHALL extract structured text from uploaded documents using Azure Document Intelligence | P0 | F0 free tier (500 pages/month); fallback to S0 on quota exhaustion |
| FR-DOC-003 | System SHALL store extracted text in Azure Blob Storage under the review's project scope | P0 | Container: `arb-inputfiles` |
| FR-DOC-004 | System SHALL index extracted text chunks in Azure AI Search for evidence retrieval | P0 | Silent fallback: semantic search → simple search on free tier |
| FR-DOC-005 | System SHALL display extraction status per document with progress indication | P1 | Polling via Table Storage job record |
| FR-DOC-006 | System SHALL surface a `missingEvidence` list when required document types are absent | P1 | e.g., no IaC detected, no network diagram detected |
| FR-DOC-007 | System SHALL tag each uploaded document with its trust tier assignment (T1 = customer evidence) | P0 | Used by rules engine and AI agent for evidence prioritization |
| FR-DOC-008 | System SHALL enforce document retention per project scope — no cross-project document leakage | P0 | Security requirement |

#### 6.1.2 Computer Vision Requirements (Azure AI Vision)

Azure AI Vision is integrated alongside Document Intelligence to extract structural and semantic information from uploaded architecture diagrams, network topology images, infrastructure drawings, and any PNG/JPEG content embedded in PDFs. The vision analysis result is stored alongside the text extraction result and passed to the Foundry agent as a distinct evidence type (`source: "vision"`, `trustTier: "T1"`).

**Supported Computer Vision capabilities in CARI:**

| Capability | Use in CARI | Azure AI Vision Feature |
|-----------|-------------|------------------------|
| Caption / Dense Captions | Generate natural-language description of each diagram for agent context | `ImageAnalysis` - `CAPTION`, `DENSE_CAPTIONS` |
| Object Detection | Identify Azure service icons, boundary boxes, connectors, firewalls, gateways | `ImageAnalysis` - `OBJECTS` |
| Tag Extraction | Extract service names, labels, and cloud resource markers from diagrams | `ImageAnalysis` - `TAGS` |
| OCR on Images | Extract text from whiteboard photos, hand-drawn diagrams, diagram labels | `ImageAnalysis` - `READ` (via Azure Document Intelligence layout model for embedded images) |
| People Detection | Detect user/actor personas in use-case and user-journey diagrams | `ImageAnalysis` - `PEOPLE` |
| Smart Crop | Identify the most information-dense region in large multi-panel diagrams | `ImageAnalysis` - `SMART_CROPS` |

**Example: Architecture Diagram Analysis**

When a reviewer uploads a network topology PNG:
1. Azure AI Vision runs `ImageAnalysis` with features: CAPTION, DENSE_CAPTIONS, OBJECTS, TAGS, READ
2. The caption: *"Azure architecture diagram showing a hub-and-spoke network topology with Virtual WAN hub connecting four spoke VNets. No Web Application Firewall or Application Gateway visible."*
3. Dense captions add zone-level descriptions for each sub-region of the diagram
4. Tags: `["Azure VNet", "spoke network", "hub", "subnet", "peering", "no-WAF"]`
5. Objects: bounding boxes for each detected Azure service icon
6. This vision evidence is passed to the Foundry agent as: `evidenceType: "diagram-analysis"`, enabling the agent to reason about what is present AND absent in the diagram

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-VISION-001 | System SHALL invoke Azure AI Vision ImageAnalysis on all uploaded PNG and JPEG files; SVG files SHALL be rasterized to PNG (server-side, using sharp or canvas) before vision analysis | P0 | Azure AI Vision does not natively accept SVG — rasterization required. Features: CAPTION, DENSE_CAPTIONS, OBJECTS, TAGS, READ |
| FR-VISION-002 | System SHALL extract vision analysis results and store them alongside text extraction results in Blob Storage | P0 | `evidenceType: "diagram-analysis"`, `source: "vision"` |
| FR-VISION-003 | System SHALL pass vision analysis results to the Foundry agent as a structured evidence block in the review user message | P0 | Enables agent to reason about what is visually absent (e.g., no WAF in diagram) |
| FR-VISION-004 | System SHALL apply OCR (READ feature) to extract text labels from diagrams, supplementing Document Intelligence text extraction | P0 | Especially valuable for embedded images in PDFs that Document Intelligence cannot extract as structured text |
| FR-VISION-005 | Vision evidence SHALL be labeled T1 trust tier (customer evidence) — same trust level as text-extracted content | P0 | Vision analysis of customer-uploaded diagram is customer evidence |
| FR-VISION-006 | System SHALL tag vision findings that identify a specific Azure service by service name from the object detection tags | P1 | e.g., tag `"Azure Application Gateway"` → maps to NET rule evaluation |
| FR-VISION-007 | System SHALL surface diagram analysis results in the UI as an expandable "Visual Evidence" section per uploaded image | P1 | Enables reviewer to verify vision analysis accuracy |
| FR-VISION-008 | System SHALL use Azure AI Vision Smart Crops to identify the high-information region of large diagrams and extract a focused crop for dense caption analysis | P1 | Improves caption relevance for complex multi-panel architecture diagrams |
| FR-VISION-009 | System SHALL detect if an uploaded image contains a network topology diagram (hub-spoke, mesh, star) and tag it accordingly for the rules engine | P1 | Improves NET-001/NET-002 rule evaluation accuracy |
| FR-VISION-010 | Vision analysis SHALL fall back gracefully if Azure AI Vision returns a confidence < 0.5 on object detection — surfacing a `low-confidence-vision` flag rather than blocking the review | P0 | Hand-drawn or low-resolution diagrams may have poor detection confidence |
| FR-VISION-011 | System SHALL NOT store raw uploaded images beyond the review retention period (90 days); vision analysis JSON results are stored, not the original image binaries (unless explicitly retained) | P1 | Storage cost governance |
| FR-VISION-012 | System SHALL display a human-readable summary of the vision analysis (caption + top 5 tags) on the document card in the upload confirmation step | P1 | Helps reviewer confirm the diagram was correctly understood |

### 6.2 AI Review Engine

#### 6.2.1 Deterministic Rules Engine (16 Rules)

The deterministic rules engine is the first pass in every review. It executes synchronously against the extracted document evidence and the project metadata before any LLM call is made. Rules produce findings with full evidence citation and severity, and their output is merged with AI agent findings before scorecard computation. Rules are designed to be fast (< 1 second total), deterministic (same inputs always produce same outputs), and zero-cost (no model tokens consumed).

**Rule Catalog:**

| Rule ID | Framework | Domain | Description | CriticalBlocker |
|---------|-----------|--------|-------------|-----------------|
| REG-001 | WAF | Governance | Target region must be specified in project metadata | No |
| REG-002 | WAF | Governance | All specified services must be confirmed GA in target region | Yes (if service not GA) |
| IAM-001 | WAF | Security | Managed Identity usage must be present in IaC or design | Yes |
| IAM-002 | WAF | Security | Privileged roles (Owner, Contributor) must not be assigned at subscription scope | Yes |
| NET-001 | WAF | Security | Network topology document must be present or declared out of scope | No |
| NET-002 | WAF | Security | Public endpoints must not be used for storage or database services without justification | Yes |
| REL-001 | WAF | Reliability | Recovery Time Objective (RTO) and Recovery Point Objective (RPO) must be declared | No |
| REL-002 | WAF | Reliability | Multi-region or availability zone strategy must be declared for Tier-1 workloads | No |
| OPS-001 | WAF | Operational Excellence | Monitoring and alerting strategy must be referenced in design | No |
| OPS-002 | WAF | Operational Excellence | CI/CD pipeline or deployment strategy must be referenced | No |
| GOV-001 | CAF | Governance | Resource tagging policy must be referenced or applied in IaC | No |
| GOV-002 | CAF | Governance | Cost center or budget assignment must be declared | No |
| COST-001 | CAF | Cost Optimization | SKU/tier selection must be documented with justification | No |
| COST-002 | CAF | Cost Optimization | Auto-scaling or right-sizing strategy must be referenced for compute resources | No |
| DOC-001 | Internal | Governance | High-Level Design document must be present | No |
| DOC-002 | Internal | Governance | Infrastructure-as-Code (IaC) or equivalent deployment manifest must be present | No |

> Note: REG-002, IAM-001, IAM-002, and NET-002 are the four rules capable of setting `criticalBlocker: true`. A review with any active critical blocker receives an automatic `defer` or `reject` recommendation regardless of AI agent output.

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-RULES-001 | System SHALL execute all 16 deterministic rules before the AI agent pass | P0 | Rules run synchronously; AI agent runs after |
| FR-RULES-002 | System SHALL produce a rules-engine finding for each triggered rule with severity, domain, and evidence basis | P0 | Source field = `rules-engine` |
| FR-RULES-003 | WAF rules SHALL cover: REG-001/002 (region), IAM-001/002 (identity), NET-001/002 (network), REL-001/002 (reliability), OPS-001/002 (operations) | P0 | 10 WAF rules |
| FR-RULES-004 | CAF rules SHALL cover: GOV-001/002 (governance), COST-001/002 (cost) | P0 | 4 CAF rules |
| FR-RULES-005 | Internal rules SHALL cover: DOC-001 (missing HLD), DOC-002 (missing IaC) | P0 | 2 internal rules |
| FR-RULES-006 | Rules engine findings SHALL be merged with AI agent findings before scorecard computation | P0 | Deduplication by rule ID |
| FR-RULES-007 | Rules engine SHALL set `criticalBlocker: true` on findings that meet hard-block criteria | P0 | Propagated to `criticalBlockers` array in output |
| FR-RULES-008 | Rules engine SHALL evaluate each rule against T1 (customer-uploaded) evidence first; rules that cannot be evaluated due to missing evidence SHALL produce a `missingEvidence` entry rather than a negative finding | P1 | Avoids false-positive penalization |
| FR-RULES-009 | Each rule SHALL declare its minimum evidence requirement (e.g., REL-001 requires RTO/RPO fields or explicit "not applicable" declaration) | P1 | Evidence contract for each rule |
| FR-RULES-010 | Rules engine output SHALL include the rule version and evaluation timestamp per finding | P0 | Reproducibility and audit |

#### 6.2.2 Azure AI Foundry Agents API Review + Model Router

CARI uses **Azure AI Foundry Model Router** as the LLM backend for the Foundry agent. Model Router is an intelligent dispatching layer within Azure AI Foundry that selects the optimal model from the configured model pool based on the complexity, length, and domain characteristics of each review request — without requiring the application to make routing decisions. This replaces direct `gpt-4.1-mini` deployment assignment with a managed routing layer that balances quality, cost, and latency.

**Model Router routing logic for CARI:**

| Review Complexity | Routed To | Rationale |
|------------------|-----------|-----------|
| Simple: < 3 documents, < 5 services, DOC-only findings | `gpt-4.1-mini` | Low token cost; sufficient for well-structured designs |
| Standard: 3–6 documents, 5–10 services, multi-domain findings | `gpt-4.1` | Better reasoning for cross-domain finding synthesis |
| Complex: > 6 documents, > 10 services, Critical blockers suspected, vision evidence present | `gpt-4.1` | Full reasoning capacity for high-stakes reviews; see Note below |
| Fallback (Model Router unavailable) | `gpt-4.1-mini` (direct) | Maintains M1 behavior; no review blocking |

> **Note (v1.2 — C-02 fix):** `gpt-4.5-preview` is excluded from the production router pool. Although Model Router can theoretically dispatch to it, `gpt-4.5-preview` is a preview API subject to breaking changes, quota changes, and deprecation without the 30-day notice window guaranteed for GA models. At ~$75/$150 per 1M tokens (input/output), a single complex review could cost ~$2–3, pushing monthly costs near the $60 cap at moderate volume. The model pool is limited to `gpt-4.1-mini` and `gpt-4.1` (both GA) until `gpt-4.5` reaches GA status. See Risk R-9 and Assumption A-T09.

Model Router automatically adjusts routing as new model versions become available in Azure AI Foundry — CARI does not require code changes when Foundry adds new models to the router pool.

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-AI-001 | System SHALL submit review data to Foundry Agents API via the thread → run → poll → delete lifecycle | P0 | Threads deleted after response extraction |
| FR-AI-002 | Agent SHALL be backed by Foundry Model Router (not a single fixed model deployment) for intelligent routing across the configured model pool | P0 | Model Router replaces direct `gpt-4.1-mini` assignment; routing is transparent to application code |
| FR-AI-003 | Agent SHALL use File Search tool against the 3-file vector knowledge store (rubrics, runtime guidance, output schema) | P0 | Vector store in Foundry: `cari-knowledge-store` |
| FR-AI-004 | Agent SHALL use Microsoft Learn MCP Server for live documentation grounding on informational findings | P1 | T3 trust tier; always cited with URL |
| FR-AI-005 | System SHALL poll run status with exponential backoff (max 90 seconds before timeout) | P0 | Status: queued → in_progress → completed/failed |
| FR-AI-006 | System SHALL validate agent response against the output schema before accepting it | P0 | JSON schema validation; fallback to deterministic-only output on schema failure |
| FR-AI-007 | Agent output SHALL conform to the standard contract: recommendation, confidence, findings[], scorecard, criticalBlockers[], missingEvidence[], reviewerActions[] | P0 | See Section 8 for full contract |
| FR-AI-008 | System SHALL enforce a TPM quota guard: reject reviews that would exceed the configured TPM limit and return a `quota-exceeded` status | P1 | Table Storage quota tracking; TPM limit set per model in router config |
| FR-AI-009 | Agent SHALL label each finding with its source tier (agent / rules-engine / fallback) | P0 | Transparency requirement |
| FR-AI-010 | System SHALL apply T4 (parametric knowledge) label and explicit disclaimer when no T1/T2/T3 grounding exists for a finding | P0 | Trust model enforcement |
| FR-AI-011 | System SHALL log the model name returned by Model Router for each review run (captured from run metadata) | P1 | Cost attribution and quality correlation |
| FR-AI-012 | System SHALL include vision evidence (FR-VISION-002 output) in the Foundry agent user message as a structured `visualEvidence[]` array | P0 | Enables agent to reason about architecture diagrams |

### 6.3 Findings Management

The finding state machine is the core human-reviewer authority mechanism. Every AI-generated finding starts in `draft` state and must be explicitly acted on by a human reviewer before it can be included in an export artifact. The state transitions below are enforced server-side — client-side state manipulation does not alter the authoritative record in Table Storage.

```
draft
  ├─→ accepted             (reviewer confirms finding as-is)
  ├─→ accepted-with-edits  (reviewer modifies finding text before accepting)
  ├─→ rejected             (reviewer disagrees — finding excluded from scorecard)
  └─→ escalated            (finding requires decision outside reviewer's authority)
```

Terminal states: `accepted`, `accepted-with-edits`, `rejected`, `escalated`  
Re-opening: a reviewer may re-open a terminal finding (returning to `draft`) with a mandatory note — this event is also recorded in the audit trail.

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-FIND-001 | Each finding SHALL have a reviewer state: `draft` → `accepted` \| `accepted-with-edits` \| `rejected` \| `escalated` | P0 | State machine enforced server-side |
| FR-FIND-002 | Reviewer SHALL be able to add a freeform note to any finding state transition | P0 | Stored with audit record |
| FR-FIND-003 | Reviewer SHALL be able to edit the finding text when transitioning to `accepted-with-edits` | P0 | Original AI text preserved in audit trail |
| FR-FIND-004 | Reviewer SHALL be able to escalate a finding with a target audience (e.g., "escalate to CISO") | P1 | `escalated` state with metadata |
| FR-FIND-005 | System SHALL enforce that `criticalBlocker` findings cannot be set to `accepted` without an explicit acknowledgment | P1 | UX guardrail — checkbox pattern |
| FR-FIND-006 | Reviewer actions SHALL be immutably recorded in the audit trail with timestamp, reviewer identity, state transition, and note | P0 | Compliance requirement |
| FR-FIND-007 | System SHALL support bulk state transitions on findings of the same severity | P2 | UX efficiency |
| FR-FIND-008 | System SHALL display finding severity (Critical / High / Medium / Low) with visual differentiation | P0 | Color-coded + icon in UI |
| FR-FIND-009 | System SHALL display `learnMoreUrl` as a clickable link for T3-grounded findings | P0 | Traceability |
| FR-FIND-010 | System SHALL allow a reviewer to re-open a terminal finding (back to `draft`) with a mandatory re-open note | P1 | Supports iterative review |
| FR-FIND-011 | System SHALL display the trust tier badge (T1/T2/T3/T4) on every finding card | P1 | Transparency for reviewer |
| FR-FIND-012 | System SHALL surface `reviewerActions[]` items from the agent as a task list on the review summary page | P1 | Reviewer workflow guidance |
| FR-FIND-013 | System SHALL filter findings by domain, severity, reviewer state, and source (agent/rules-engine/fallback) | P1 | Navigation in large finding sets |
| FR-FIND-014 | System SHALL display the `evidenceBasis` field with a collapsible quote from the source document | P1 | Inline traceability |
| FR-FIND-015 | Reviewer SHALL be able to add or update a freeform note on any finding at any time, without requiring a state transition | P0 | End-user comment use case: reviewer types their comment, clicks Save Note, note is persisted immediately and reflected in the review record and audit trail |
| FR-FIND-016 | Finding notes SHALL be versioned: each note save appends a new audit record with timestamp and reviewer identity; the note history is viewable in the finding inspector panel | P1 | Enables review of comment evolution |
| FR-FIND-017 | Finding note text SHALL be included in all export formats (JSON, PDF, Excel) alongside the finding record | P0 | Notes are part of the ARB artifact |
| FR-FIND-018 | PATCH `/api/reviews/{reviewId}/findings/{findingId}/note` endpoint SHALL accept `{ "note": "string" }` and return the updated finding record with `noteUpdatedAt` timestamp | P0 | REST API contract for note-only updates |

### 6.4 Scorecard & Dashboard

The scorecard is computed from the set of accepted and accepted-with-edits findings at any point during review. Rejected findings are excluded. Draft findings are counted separately (as pending). The scorecard recomputes on every reviewer state transition — providing a live view of review progress.

**Scoring model:** Each domain score (0–100) is derived from the severity-weighted ratio of accepted findings with no outstanding issues to the total applicable findings in that domain. Critical findings carry a weight of 4x, High 2x, Medium 1x, Low 0.5x. A domain with zero applicable findings receives a score of 100 (not penalized for absence of evidence). A domain with one accepted Critical finding and no others scores in the 60–70 range; unresolved Critical findings cap a domain at 40.

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-SCORE-001 | System SHALL compute domain scores across 6 WAF domains: Security, Reliability, Cost Optimization, Operational Excellence, Performance Efficiency, Governance | P0 | 0–100 scale per domain |
| FR-SCORE-002 | Scorecard SHALL be recomputed after each reviewer state transition | P0 | Accepted findings contribute; rejected findings excluded |
| FR-SCORE-003 | System SHALL display an overall review recommendation: `approve` / `approve-with-conditions` / `defer` / `reject` | P0 | Computed from AI agent + rules engine |
| FR-SCORE-004 | System SHALL display a `confidence` indicator (low / medium / high) on the overall recommendation | P0 | Reflects evidence coverage |
| FR-SCORE-005 | Dashboard SHALL surface any open `criticalBlockers` prominently above the scorecard | P0 | Cannot be hidden by UI state |
| FR-SCORE-006 | System SHALL display finding count by severity and reviewer state as a summary table | P1 | Quick status scan |
| FR-SCORE-007 | System SHALL highlight domains with score < 50 as requiring attention | P1 | Visual threshold indicator |
| FR-SCORE-008 | System SHALL display the percentage of findings in terminal state as a review completion progress indicator | P1 | "12 of 18 findings reviewed" |
| FR-SCORE-009 | System SHALL prevent the overall recommendation from being upgraded (e.g., `defer` → `approve`) while any `criticalBlocker` finding remains in `draft` or `accepted` state | P0 | Critical blocker gate |
| FR-SCORE-010 | Scorecard domain scores SHALL be displayed as both a numeric value and a visual indicator (e.g., progress bar or radar chart) | P2 | Q2 2026 UX improvement |

### 6.5 Export & Artifact Generation

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-EXPORT-001 | System SHALL export the complete review as a structured JSON artifact (agent output contract) | P0 | Machine-readable, version-controlled |
| FR-EXPORT-002 | System SHALL export a human-readable PDF report conforming to the ARB submission format (see FR-EXPORT-002a–e below) | P1 | Uses `pdfkit` or `puppeteer` (headless Chromium) server-side; ≤ 30s generation |
| FR-EXPORT-002a | PDF SHALL include a cover page: project name, review date, reviewer identity, overall recommendation, confidence, and DRAFT/FINAL watermark | P1 | DRAFT while any findings in draft state |
| FR-EXPORT-002b | PDF SHALL include a 6-domain scorecard table with numeric scores and a pass/fail indicator per domain (< 50 = Needs Attention) | P1 | Visual domain health summary |
| FR-EXPORT-002c | PDF SHALL include a findings register sorted by severity (Critical first), showing: ID, title, description, domain, reviewer state, reviewer note, evidence basis, learnMoreUrl | P1 | Full traceability for ARB submission |
| FR-EXPORT-002d | PDF SHALL include an assumption log listing all project-level assumptions captured during review | P1 | Scope documentation |
| FR-EXPORT-002e | PDF SHALL include a reviewer sign-off block: reviewer name, date, review board submission date (editable field) | P1 | ARB formal submission requirement |
| FR-EXPORT-003 | System SHALL export an Excel finding register with all fields (severity, state, note, evidence, learnMoreUrl) | P2 | Q3 2026 |
| FR-EXPORT-004 | Exports SHALL include metadata: project name, review date, model version, reviewer identity | P0 | Audit completeness |
| FR-EXPORT-005 | Exports SHALL include the complete audit trail of reviewer state transitions | P1 | Compliance requirement |
| FR-EXPORT-006 | System SHALL support audience-based export presets (Technical / Executive / Alliance Partner) | P2 | Q3 2026 |
| FR-EXPORT-007 | All exports SHALL be stamped with `DRAFT` watermark until all findings are in a terminal state | P1 | Review integrity |

### 6.6 Review History & Audit Trail

The audit trail is an append-only log in Azure Table Storage (`arbreviews` table). Each entry is a discrete event with a composite row key of `{reviewId}_{timestamp}_{uuid}`. No entry is ever updated or deleted. The audit trail is the authoritative record of reviewer authority — it is what makes CARI's outputs defensible at an ARB, compliance audit, or post-incident review.

**Audit event types:**

| Event Type | Trigger |
|------------|---------|
| `review.created` | Review record first written |
| `review.extraction.complete` | All documents extracted and indexed |
| `review.agent.started` | Foundry agent run submitted |
| `review.agent.completed` | Agent response received and validated |
| `review.agent.timeout` | Agent run exceeded 90s; fallback applied |
| `finding.state.transition` | Reviewer changes finding state |
| `finding.text.edited` | Reviewer edits finding text (accepted-with-edits) |
| `finding.reopened` | Terminal finding returned to draft |
| `review.exported` | Export artifact generated |
| `review.export.downloaded` | Signed URL accessed |

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-AUDIT-001 | System SHALL maintain an immutable audit trail per review, stored in Azure Table Storage (`arbreviews`) | P0 | Append-only pattern |
| FR-AUDIT-002 | Audit trail SHALL record: event type, timestamp (UTC), user identity, previous state, new state, and notes | P0 | Per-finding granularity |
| FR-AUDIT-003 | System SHALL retain review records for a minimum of 90 days | P1 | Configurable retention |
| FR-AUDIT-004 | System SHALL display the full audit trail in the UI per review and per finding | P1 | Inspector panel |
| FR-AUDIT-005 | System SHALL record the AI model version and agent ID used for each review run | P0 | Reproducibility |
| FR-AUDIT-006 | System SHALL record the vector store file versions used for each review run | P1 | Knowledge base provenance |
| FR-AUDIT-007 | Audit trail row keys SHALL be constructed with timestamp + UUID to ensure append-only ordering | P0 | No row key collisions |
| FR-AUDIT-008 | System SHALL expose an audit trail export endpoint that returns all events for a review in chronological JSON format | P1 | Compliance data portability |
| FR-AUDIT-009 | System SHALL record export events (generated + downloaded) with the requesting identity | P1 | Tracks artifact distribution |

### 6.7 Admin & Observability

Observability is built on Application Insights (`appi-arb-review-prod`) with a Log Analytics workspace (`law-arb-review-prod`) as the data sink. All Azure Function invocations are auto-instrumented. Custom events and metrics are emitted at key points in the review lifecycle. The Application Insights workspace is retained at the Pay-as-you-go tier with 5 GB/month free ingestion — sufficient for current review volume.

**Custom events taxonomy:**

| Custom Event | Properties | Purpose |
|-------------|------------|---------|
| `ReviewStarted` | reviewId, projectName, documentCount | Funnel entry |
| `ReviewCompleted` | reviewId, durationMs, findingCount, recommendation | P95 latency KPI |
| `AgentTimeout` | reviewId, elapsedMs | Reliability alert |
| `FindingStateChanged` | reviewId, findingId, fromState, toState | Reviewer behavior |
| `ReviewExported` | reviewId, format, audience | Export usage KPI |
| `T4FallbackUsed` | reviewId, findingId | AI quality signal |
| `QuotaGuardTriggered` | reviewId, currentTpm | TPM management |

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-ADMIN-001 | System SHALL expose Application Insights telemetry for all Function invocations with duration, status, and dependency calls | P0 | `appi-arb-review-prod` |
| FR-ADMIN-002 | System SHALL emit a custom metric `review.duration.ms` per completed review | P0 | KPI tracking |
| FR-ADMIN-003 | System SHALL emit a custom metric `review.token.usage` per review run (input + output + tool tokens separately) | P0 | Cost governance |
| FR-ADMIN-004 | System SHALL emit a custom metric `review.fallback.tier` indicating when T4 (parametric) knowledge was used | P1 | AI quality monitoring |
| FR-ADMIN-005 | System SHALL alert on budget threshold events: $40 (warning), $55 (hard alert), via email to `alert_email` | P0 | Azure Cost Management budget |
| FR-ADMIN-006 | System SHALL expose a `/health` endpoint returning dependency status: Storage OK/FAIL, AI Search OK/FAIL, Foundry OK/FAIL, Document Intelligence OK/FAIL | P1 | Uptime monitoring |
| FR-ADMIN-007 | System SHALL log structured JSON to Application Insights for all review lifecycle events using the custom event taxonomy above | P0 | KQL queryable logs |
| FR-ADMIN-008 | M2 Admin copilot (NOT STARTED) SHALL connect to Resource Graph, Cost Management, and App Insights via MCP for read-only admin queries | P2 | M2 milestone — not started |
| FR-ADMIN-009 | System SHALL emit an alert when P95 review latency exceeds 150 seconds over any 15-minute window | P1 | Performance degradation detection |
| FR-ADMIN-010 | System SHALL provide a daily usage summary email to `alert_email` showing: reviews started, completed, exported, and token spend | P2 | Operational visibility |

### 6.8 Admin Dashboard (v1.2 — NEW)

The Admin Dashboard provides a single-pane read-only operational view of solution health, cost consumption, resource state, token utilization, and Foundry agent performance analytics. It is accessible at `/admin/dashboard` (restricted to `CARI-Admin` Entra group — see Section 9.10, FR-AUTH-005). All data is read via Managed Identity — no additional credentials required.

**Dashboard panels and data sources:**

| Panel | Data Source | Azure API / SDK |
|-------|-------------|-----------------|
| Reviews completed (daily/weekly/monthly) | App Insights custom events | KQL: `customEvents | where name == "ReviewCompleted"` |
| Solution cost (current month, YTD) | Azure Cost Management API | `GET /subscriptions/{subId}/providers/Microsoft.Consumption/usageDetails` |
| Deployed resources (count by type) | Azure Resource Graph | `resources | where resourceGroup == "rg-arb-review-prod" | summarize count() by type` |
| Token usage (total, per-model, remaining quota) | Table Storage `arbquota` + App Insights metric `review.token.usage` | Table Storage SDK |
| Foundry agent utilization (run count, avg duration, timeout rate) | App Insights custom events | KQL: `customEvents | where name in ("ReviewStarted","ReviewCompleted","AgentTimeout")` |
| Agent efficiency (finding acceptance rate, T4 fallback rate) | App Insights custom metrics | `review.fallback.tier`, reviewer state events |

**Implementation approach:**
- 4 new Azure Functions (read-only): `arbAdminDashboard`, `arbAdminCost`, `arbAdminResources`, `arbAdminTokens`
- All return JSON; frontend polls at 60-second interval (not real-time)
- Azure Cost Management API call requires the Function App MI to have `Cost Management Reader` role on the subscription scope (add to `rbac.tf`)
- Azure Resource Graph query uses `@azure/arm-resourcegraph` SDK with Managed Identity
- **Cost impact: $0** — all data sources are either free (App Insights queries) or included in existing services

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-DASH-001 | System SHALL provide an `/admin/dashboard` page showing: reviews completed (daily/weekly/monthly trend), current month cost, resource count by type, token usage vs. quota, Foundry agent run count and timeout rate | P2 | M2 milestone — Q2 2026 |
| FR-DASH-002 | Admin dashboard SHALL query App Insights via KQL for review metrics | P2 | Read-only; uses Managed Identity |
| FR-DASH-003 | Admin dashboard SHALL query Azure Cost Management API for current month + MTD spend | P2 | Requires `Cost Management Reader` role for Function App MI |
| FR-DASH-004 | Admin dashboard SHALL display token consumption: total tokens this month, tokens per model (mini vs. gpt-4.1), remaining monthly quota, projected end-of-month spend | P2 | Sourced from `arbquota` Table Storage + App Insights |
| FR-DASH-005 | Admin dashboard SHALL display Foundry agent analytics: total runs, success/timeout/fallback split, average run duration, P95 run duration | P2 | App Insights custom events |
| FR-DASH-006 | Admin dashboard SHALL display agent efficiency metrics: finding acceptance rate, reviewer edit distance trend, T4 fallback rate | P2 | App Insights custom metrics |
| FR-DASH-007 | Admin dashboard SHALL require `CARI-Admin` Entra group membership; non-admin users receive HTTP 403 | P0 | Security requirement — prevents cost data exposure |
| FR-DASH-008 | Admin dashboard data SHALL refresh every 60 seconds; no real-time streaming required | P2 | Cost-free polling pattern |
| FR-DASH-009 | Admin dashboard SHALL display the deployed resource list (type, name, status) by querying Azure Resource Graph | P2 | Read-only resource inventory |
| FR-DASH-010 | Admin dashboard SHALL display a budget consumption gauge: current spend vs. $40 warning / $55 alert / $60 cap thresholds | P2 | Visual budget awareness |

### 6.9 Rate Limiting (v1.2 — NEW)

Rate limiting protects the $60/month budget from accidental or malicious token wastage. It uses the existing `arbquota` Table Storage table (already provisioned in M1) with a token bucket pattern — no additional infrastructure required.

**Rate limit tiers:**

| Limit | Scope | Threshold | Response |
|-------|-------|-----------|----------|
| Per-user hourly review rate | Per authenticated `userId` | 5 reviews/hour | HTTP 429 + `Retry-After` header |
| Global daily review rate | All users combined | 100 reviews/day | HTTP 429 + `Retry-After` header |
| Monthly token cap | Global (all models combined) | 1,500,000 tokens/month | HTTP 429 + reset date in response |
| Per-review token guard | Per review submission | 30,000 tokens estimated | HTTP 429 before Foundry call; `quota-exceeded` status |

**Token bucket implementation:**
- `arbquota` table partition key: `rate-limit`, row key: `{userId}:{YYYY-MM-DD-HH}` for hourly; `global:{YYYY-MM-DD}` for daily
- Function reads + increments counter atomically using Table Storage ETag optimistic concurrency
- Monthly token cap tracked in row key `global:tokens:{YYYY-MM}` with `totalTokens` and `lastUpdated` properties
- Token counts updated after each Foundry run completes (not before) — prevents double-counting on timeout

**HTTP 429 response contract:**
```json
{
  "error": "rate_limit_exceeded",
  "limitType": "per-user-hourly | global-daily | monthly-token-cap",
  "retryAfterSeconds": 3600,
  "resetAt": "2026-05-09T15:00:00Z",
  "currentUsage": 5,
  "limit": 5
}
```

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-RATE-001 | System SHALL enforce a per-user rate limit of 5 review submissions per hour; excess requests SHALL return HTTP 429 with `Retry-After` header | P0 | Token bucket in `arbquota` Table Storage |
| FR-RATE-002 | System SHALL enforce a global daily rate limit of 100 review submissions per day across all users; excess requests SHALL return HTTP 429 | P1 | Prevents single-day cost spike |
| FR-RATE-003 | System SHALL enforce a monthly token cap of 1,500,000 tokens across all models; when cap is reached, new reviews SHALL return HTTP 429 with the monthly reset date | P0 | ~75 reviews at gpt-4.1-mini; protects against runaway cost |
| FR-RATE-004 | Rate limit counters SHALL use Table Storage ETag-based optimistic concurrency to prevent race conditions under concurrent submissions | P0 | Required for correct counting under Azure Functions multi-instance deployment |
| FR-RATE-005 | HTTP 429 response SHALL include: `error`, `limitType`, `retryAfterSeconds`, `resetAt` (UTC ISO-8601), `currentUsage`, and `limit` fields | P1 | Client UX: display wait time to user |
| FR-RATE-006 | System SHALL surface rate limit status in the UI: "You have used X of 5 hourly reviews. Resets at HH:00 UTC." | P1 | Reviewer UX — prevent surprise 429s |
| FR-RATE-007 | Rate limit counters SHALL reset automatically at the appropriate cadence (hourly, daily, monthly) without manual intervention | P0 | Time-bucket key rotation handles reset automatically |

### 6.10 Future: Multi-Cloud Review

**Architecture decision (v1.2):** Multi-cloud review will use **separate Foundry agents per cloud provider**, not a single shared agent with multiple MCP tools. Each provider agent is specialized with:
- Provider-specific knowledge files in its own Foundry vector store (AWS WA rubrics, GCP Architecture Framework rubrics)
- Provider-specific MCP Server as a grounding tool (AWS Knowledge MCP Server, Google Cloud MCP Server)
- Provider-specific deterministic rules engine (AWS-specific rules, GCP-specific rules)

A **Cloud Router function** routes each review to the correct provider agent based on the `reviewFramework` project metadata field (`azure | aws | gcp`). The output contract (Section 8.4) is framework-agnostic — the same findings JSON schema works for all three providers.

See the architectural trade-off analysis in the design documentation for the full rationale (separate agents vs. single multi-tool agent).

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-MULTI-001 | System SHALL support AWS Well-Architected Framework review as a selectable review mode (`reviewFramework: "aws"`) | P3 | 2027+ |
| FR-MULTI-002 | System SHALL support GCP Architecture Framework review as a selectable review mode (`reviewFramework: "gcp"`) | P3 | 2027+ |
| FR-MULTI-003 | Each cloud provider review SHALL use a dedicated Foundry agent with provider-specific knowledge files and a provider-specific MCP Server tool | P3 | AWS: AWS Knowledge MCP Server; GCP: Google Cloud MCP Server |
| FR-MULTI-004 | A Cloud Router function SHALL route review requests to the correct provider agent based on `reviewFramework` in project metadata | P3 | No changes required to the shared output contract |
| FR-MULTI-005 | Export artifacts SHALL be labeled with the review framework used (`Azure WAF`, `AWS Well-Architected`, `GCP Architecture Framework`) | P3 | Prevent cross-framework confusion |
| FR-MULTI-006 | Multi-cloud portfolio dashboard SHALL aggregate reviews across all three provider frameworks with per-framework filtering | P3 | Senior Director use case |

---

### 6.11 Project Workspace (v1.2 — NEW)

A **Project** is the top-level organizing entity in CARI. It groups all reviews, uploaded documents, output artifacts, and audit records for a single customer engagement under one named workspace. This solves the "flat blob" problem: without projects, all review artifacts land in a single unstructured container, making per-customer lifecycle management (bulk export, sharing, archival, deletion) impossible without scanning every object.

**Design decisions:**

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Project ID format | ULID (26-char, time-sortable, URL-safe) | Natural chronological sort; no UUID scrambling; safe in blob prefix and URL path |
| Blob prefix | `{projectId}/` directly as the blob name prefix | No extra mapping table; prefix = projectId is the single source of truth |
| Storage | New `arbprojects` Table Storage table (4th table, $0 additional) | Consistent with existing pattern; zero fixed cost |
| Function count | +8 new Functions (22 → 30 total) | Each project endpoint is its own Function for independent scaling and RBAC |
| ZIP export strategy | Stream to blob first, return redirect URL | Avoids the 512 MB Function memory cap on large multi-review projects |
| Backward compatibility | Reviews without `projectId` use `unassigned/{reviewId}/` prefix | No migration of existing records; new reviews opt-in |
| SAS share | Time-limited read-only SAS scoped to `{projectId}/` prefix | Enables partner sharing without auth system changes |
| Lifecycle | ZIP exports auto-deleted after 7 days via blob lifecycle policy | Prevents accumulation; projects themselves are retained 90 days |

**Blob structure (both containers):**

```
arb-inputfiles/                          ← uploaded source documents
  {projectId}/
    {reviewId}/
      {originalFilename}.pdf
      {originalFilename}.docx
      {originalFilename}.png

arb-outputfiles/                         ← generated artifacts
  {projectId}/
    reviews/
      {reviewId}/
        scorecard.json
        findings.json
        evidence-map.json
        vision-analysis.json
    exports/
      {reviewId}-{timestamp}-review.pdf
      {reviewId}-{timestamp}-findings.xlsx
      {reviewId}-{timestamp}-findings.csv
    project-export-{timestamp}.zip       ← full project archive (auto-delete 7 days)
```

**`arbprojects` Table Storage schema:**

| Field | Type | Description |
|-------|------|-------------|
| `PartitionKey` | string | userId (Entra Object ID) — scopes list queries to owner |
| `RowKey` | string | projectId (ULID) — time-sortable, URL-safe |
| `name` | string | Display name, e.g., "Contoso Azure Migration 2026" |
| `customerName` | string | Customer / engagement name |
| `description` | string | Optional freeform description |
| `reviewFramework` | string | `azure` \| `aws` \| `gcp` (default: `azure`) |
| `targetRegions` | string | JSON array, e.g., `["eastus2"]` |
| `status` | string | `active` \| `completed` \| `archived` |
| `reviewCount` | number | Denormalized — updated on every review completion (O(1) list query) |
| `lastReviewedAt` | string | ISO datetime of most recent review completion |
| `blobPrefix` | string | Always equals `projectId` — stored for explicit contract clarity |
| `createdAt` | string | ISO datetime |
| `updatedAt` | string | ISO datetime |
| `tags` | string | JSON array, e.g., `["migration","greenfield"]` |

**New API Endpoints (8 Functions):**

| Method | Path | Function | Description |
|--------|------|----------|-------------|
| POST | `/api/projects` | `arbCreateProject` | Create new project; returns projectId (ULID) |
| GET | `/api/projects` | `arbListProjects` | List user's projects, paginated, sorted newest-first |
| GET | `/api/projects/{id}` | `arbGetProject` | Project details + all reviews + aggregate domain scores |
| PATCH | `/api/projects/{id}` | `arbUpdateProject` | Update name, description, status, tags |
| DELETE | `/api/projects/{id}` | `arbDeleteProject` | Soft-delete (status → `archived`); optional blob cleanup flag |
| GET | `/api/projects/{id}/reviews` | `arbListProjectReviews` | Paginated list of reviews within project |
| GET | `/api/projects/{id}/export` | `arbExportProject` | Stream ZIP of all project artifacts to blob; return redirect URL |
| POST | `/api/projects/{id}/share` | `arbShareProject` | Generate time-limited (7-day) read-only SAS URL for `{projectId}/` prefix |

**`blobPath` helper (added to `arb-review-store.js`):**

```javascript
function blobPath(projectId, reviewId, artifact) {
  const prefix = projectId || `unassigned`;
  if (artifact === 'upload') return `${prefix}/${reviewId}/`;
  if (artifact === 'scorecard') return `${prefix}/reviews/${reviewId}/scorecard.json`;
  if (artifact === 'findings') return `${prefix}/reviews/${reviewId}/findings.json`;
  if (artifact === 'export-pdf') return `${prefix}/exports/${reviewId}-${Date.now()}-review.pdf`;
  if (artifact === 'export-zip') return `${prefix}/project-export-${Date.now()}.zip`;
  return `${prefix}/reviews/${reviewId}/${artifact}`;
}
```

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-PROJ-001 | System SHALL maintain a `arbprojects` Table Storage table as the authoritative project registry | P0 | 4th table alongside `arbreviews`, `arbjobs`, `arbquota` |
| FR-PROJ-002 | Project IDs SHALL be ULIDs (Universally Unique Lexicographically Sortable Identifiers) — 26-char, time-ordered, URL-safe | P0 | Natural sort = creation order; no collision risk; safe in blob names and URL paths |
| FR-PROJ-003 | All blob objects for a project SHALL be stored under the prefix `{projectId}/` in both `arb-inputfiles` and `arb-outputfiles` containers | P0 | Prefix IS the projectId — no separate mapping required |
| FR-PROJ-004 | System SHALL provide `POST /api/projects` to create a new project; request body: `{ name, customerName, description?, reviewFramework?, targetRegions?, tags? }` | P0 | Returns `{ projectId, blobPrefix, createdAt }` |
| FR-PROJ-005 | System SHALL provide `GET /api/projects` to list the authenticated user's projects, sorted newest-first, with pagination (cursor-based using ULID continuation token) | P0 | Returns `{ projects[], nextCursor }` |
| FR-PROJ-006 | System SHALL provide `GET /api/projects/{id}` returning project metadata, all review summaries within the project, and aggregate domain scores computed across all accepted findings | P1 | Aggregate scores: O(n reviews) scan at query time; cache in project record if > 20 reviews |
| FR-PROJ-007 | System SHALL provide `PATCH /api/projects/{id}` to update `name`, `description`, `status`, `tags`, and `targetRegions`; ETag-based optimistic concurrency | P0 | Cannot change `reviewFramework` after first review is created |
| FR-PROJ-008 | System SHALL provide `DELETE /api/projects/{id}` to soft-delete (set `status: archived`) with an optional `?purgeBlobs=true` flag that permanently deletes all blobs under the project prefix | P1 | Purge is irreversible — requires explicit confirmation flag in request body |
| FR-PROJ-009 | System SHALL provide `GET /api/projects/{id}/reviews` returning paginated review records within the project, sorted by `createdAt` descending | P1 | Supports filter params: `?status=completed`, `?domain=Security` |
| FR-PROJ-010 | System SHALL provide `GET /api/projects/{id}/export` that streams a ZIP archive of all project artifacts (all review scorecards, findings, exports) to `arb-outputfiles/{projectId}/project-export-{timestamp}.zip`, then returns a redirect (302) to a time-limited (1-hour) SAS read URL | P1 | Streaming to blob avoids 512 MB Function memory limit; large projects (10+ reviews) complete without timeout |
| FR-PROJ-011 | System SHALL provide `POST /api/projects/{id}/share` returning a 7-day read-only SAS URL scoped to the `{projectId}/` prefix of `arb-outputfiles` | P2 | Enables partner sharing without requiring Entra ID; URL is single-use for download |
| FR-PROJ-012 | Review creation (`POST /api/arb/start` or equivalent) SHALL accept an optional `projectId` field; if omitted, the review SHALL be stored under prefix `unassigned/{reviewId}/` for backward compatibility | P0 | No breaking change to existing integrations |
| FR-PROJ-013 | `arbprojects` `reviewCount` and `lastReviewedAt` fields SHALL be updated atomically (via Table Storage Merge) on every review completion | P0 | Denormalization enables O(1) project list queries without scanning review records |
| FR-PROJ-014 | ZIP export blobs (`project-export-*.zip`) SHALL be auto-deleted after 7 days via Azure Blob Storage lifecycle management policy | P1 | Storage cost governance; prevents accumulation of large archives |
| FR-PROJ-015 | Project metadata SHALL be included in all export artifacts (JSON, PDF, Excel) in the `projectContext` header block: projectId, projectName, customerName, reviewFramework, targetRegions | P0 | ARB submission traceability |

---

## 7. Non-Functional Requirements

### 7.1 Performance

| ID | Requirement | Threshold |
|----|-------------|-----------|
| NFR-PERF-001 | P95 end-to-end review latency (upload → findings rendered) | < 120 seconds |
| NFR-PERF-002 | P50 end-to-end review latency | < 60 seconds |
| NFR-PERF-003 | Document extraction latency per page | < 2 seconds/page |
| NFR-PERF-004 | UI page load time (Time to Interactive) | < 3 seconds on 10 Mbps connection |
| NFR-PERF-005 | Export generation latency | < 10 seconds for JSON; < 30 seconds for PDF |
| NFR-PERF-006 | Concurrent review capacity without degradation | ≥ 10 simultaneous reviews |

### 7.2 Reliability

| ID | Requirement | Threshold |
|----|-------------|-----------|
| NFR-REL-001 | Monthly uptime SLA | ≥ 99.5% (excluding planned maintenance) |
| NFR-REL-002 | Review completion rate (submitted → findings available) | ≥ 99% (excluding user-cancelled) |
| NFR-REL-003 | Foundry agent timeout handling | Graceful fallback to rules-engine-only output |
| NFR-REL-004 | AI Search semantic fallback | Automatic silent fallback to simple search; no user-visible error |
| NFR-REL-005 | Document extraction failure | Surfaces `missingEvidence` entry; review proceeds without extracted document |
| NFR-REL-006 | Job state persistence | All in-flight review jobs survive Function cold starts via Table Storage |

### 7.3 Security

> All security requirements in this section must be met before any production deployment. There is no grace period or partial compliance accepted. Security is not a phase-2 concern — it was designed in from M1.

| ID | Requirement |
|----|-------------|
| NFR-SEC-001 | Zero API keys or secrets in application code or environment variables (except FOUNDRY_AGENT_ID in Key Vault) |
| NFR-SEC-002 | All service-to-service authentication via Managed Identity (System-assigned) |
| NFR-SEC-003 | All data in transit encrypted (TLS 1.2+) |
| NFR-SEC-004 | All data at rest encrypted (Azure Storage Service Encryption, AES-256) |
| NFR-SEC-005 | No cross-tenant data access — each review scoped to its project container |
| NFR-SEC-006 | Prompt injection protection: agent system prompt is immutable in Foundry; user-supplied content is passed as user message only |
| NFR-SEC-007 | RBAC enforced at resource level — Managed Identity has least-privilege role assignments only |
| NFR-SEC-008 | Audit trail records are append-only; no delete or update operations on audit records |

### 7.4 Cost

| ID | Requirement |
|----|-------------|
| NFR-COST-001 | Total monthly Azure spend SHALL NOT exceed $60 USD under any usage pattern |
| NFR-COST-002 | Cost per review SHALL remain < $0.05 (model tokens) at all usage levels |
| NFR-COST-003 | Budget alerts SHALL be configured at $40 (warning) and $55 (action-required) |
| NFR-COST-004 | Free tier services (AI Search, Document Intelligence, Static Web Apps, Functions Consumption) SHALL be retained unless a tier upgrade is approved by a budget owner |
| NFR-COST-005 | Preview-status AI models (e.g., gpt-4.5-preview) SHALL NOT be included in the production Model Router pool until the model reaches GA status and its pricing has been validated against the $60/month cap |

### 7.5 Accessibility

| ID | Requirement |
|----|-------------|
| NFR-ACC-001 | Frontend SHALL conform to WCAG 2.1 Level AA |
| NFR-ACC-002 | All severity indicators SHALL use color AND icon/label (not color alone) |
| NFR-ACC-003 | All interactive elements SHALL be keyboard-navigable |
| NFR-ACC-004 | All images and diagrams SHALL have descriptive alt text |

### 7.6 Compliance

| ID | Requirement |
|----|-------------|
| NFR-COMP-001 | All data SHALL reside in East US 2 (no cross-region replication unless explicitly approved) |
| NFR-COMP-002 | Audit trail records SHALL be retained for a minimum of 90 days |
| NFR-COMP-003 | System SHALL not log the content of customer-uploaded documents in Application Insights |
| NFR-COMP-004 | System SHALL support export of all review data for a given project on request (GDPR-style data portability) |

---

## 8. AI Agent Architecture

### 8.1 System Architecture Diagram

```mermaid
graph TB
    subgraph Frontend["Frontend — Azure Static Web Apps (Free)"]
        UI[Next.js App<br/>East US 2]
    end

    subgraph API["API Layer — Azure Functions Consumption Y1 (30 Functions)"]
        Upload[Upload Function]
        Review[Review Trigger Function]
        Poll[Status Poll Function]
        Findings[Findings CRUD Functions]
        Export[Export Functions]
        Projects[Project Management Functions<br/>arbCreateProject · arbListProjects<br/>arbGetProject · arbUpdateProject<br/>arbDeleteProject · arbListProjectReviews<br/>arbExportProject · arbShareProject]
    end

    subgraph AIFoundry["Azure AI Foundry Project — proj-arb-review-prod"]
        ModelRouter[Model Router<br/>Intelligent LLM dispatch<br/>gpt-4.1-mini · gpt-4.1]
        Agent[cari-arb-review-agent<br/>Foundry Agents API]
        VectorStore[Vector Store<br/>rubrics · runtime-guidance<br/>output-schema]
        Embedding[text-embedding-3-large<br/>120K TPM]
        Agent --> ModelRouter
    end

    subgraph KnowledgeSources["Knowledge Sources"]
        T1[T1: Customer Documents<br/>arb-inputfiles blob]
        T2[T2: WAF/CAF/ALZ Rubrics<br/>vector store]
        T3[T3: Microsoft Learn<br/>MCP Server — live]
        T4[T4: Model Parametric<br/>last resort + flagged]
    end

    subgraph Storage["Storage — starbrevprod01"]
        Blob[Blob Storage<br/>arb-inputfiles/{projectId}/<br/>arb-outputfiles/{projectId}/<br/>arb-agent-knowledge]
        Tables[Table Storage<br/>arbreviews · arbjobs<br/>arbquota · arbprojects]
    end

    subgraph Search["Azure AI Search (Free)"]
        Index[arb-docs index<br/>semantic → simple fallback]
    end

    subgraph DocInt["Document Intelligence F0"]
        Extract[PDF/DOCX/Image<br/>Extraction]
    end

    subgraph Vision["Azure AI Vision"]
        VisionAPI[Image Analysis<br/>Caption · Objects · Tags<br/>OCR · Smart Crops]
    end

    subgraph Observability["Observability"]
        AppInsights[Application Insights<br/>appi-arb-review-prod]
        LogAnalytics[Log Analytics<br/>law-arb-review-prod]
    end

    subgraph KeyVault["Key Vault — kv-arb-review-prod"]
        AgentID[FOUNDRY_AGENT_ID<br/>Standard SKU]
    end

    UI -->|HTTPS| Upload
    UI -->|HTTPS| Review
    UI -->|HTTPS| Poll
    UI -->|HTTPS| Findings
    UI -->|HTTPS| Export

    Upload -->|Managed Identity| Blob
    Upload -->|Managed Identity| Extract
    Upload -->|Managed Identity PNG/JPEG/SVG| VisionAPI
    Extract -->|text chunks| Index
    Extract -->|text chunks| Blob
    VisionAPI -->|vision evidence JSON| Blob

    Review -->|Managed Identity| KeyVault
    Review -->|read FOUNDRY_AGENT_ID| AgentID
    Review -->|Agents API — Managed Identity| Agent
    Agent -->|File Search| VectorStore
    Agent -->|MCP tool call| T3
    Review -->|job state| Tables
    Review -->|quota check| Tables

    Findings -->|Managed Identity| Tables
    Export -->|Managed Identity| Blob

    Agent -.->|trust tiers| T1
    Agent -.->|trust tiers| T2
    Agent -.->|trust tiers| T4

    Upload -->|telemetry| AppInsights
    Review -->|telemetry| AppInsights
    AppInsights --> LogAnalytics
```

### 8.2 Review Workflow

```mermaid
sequenceDiagram
    participant U as User (Architect)
    participant FE as Frontend (Next.js)
    participant FN as Azure Functions
    participant DI as Document Intelligence
    participant AV as Azure AI Vision
    participant AIS as AI Search
    participant RE as Rules Engine
    participant FA as Foundry Agents API
    participant TS as Table Storage

    U->>FE: Upload documents + start review
    FE->>FN: POST /api/upload (files)
    FN->>DI: Extract text (Managed Identity)
    DI-->>FN: Extracted text chunks
    par Vision analysis (PNG/JPEG/SVG→PNG rasterized)
        FN->>AV: ImageAnalysis — CAPTION, DENSE_CAPTIONS, OBJECTS, TAGS, READ
        AV-->>FN: caption, denseCaptions[], objects[], tags[], text[]
    end
    FN->>AIS: Index chunks (Managed Identity)
    FN->>TS: Create job record (status: extracting)
    FN-->>FE: Upload complete

    U->>FE: Trigger review
    FE->>FN: POST /api/reviews/start
    FN->>TS: Read job record
    FN->>RE: Run 16 deterministic rules
    RE-->>FN: Rules-engine findings[]
    FN->>FA: POST /threads (create thread)
    FN->>FA: POST /threads/{id}/messages (review data + extracted evidence)
    FN->>FA: POST /threads/{id}/runs (trigger ARB-Review-Agent)
    FN->>TS: Update job status: running

    loop Poll every 3s (max 90s)
        FN->>FA: GET /threads/{id}/runs/{runId}
        FA-->>FN: status: queued | in_progress | completed
    end

    FA-->>FN: status: completed
    FN->>FA: GET /threads/{id}/messages
    FA-->>FN: Assistant message (JSON findings + scorecard)
    FN->>FA: DELETE /threads/{id}
    FN->>FN: Merge rules-engine + AI findings
    FN->>FN: Validate against output schema
    FN->>TS: Write review record (status: complete)
    FN-->>FE: Findings + scorecard

    U->>FE: Review findings (accept/edit/reject/escalate)
    FE->>FN: PATCH /api/reviews/{id}/findings/{findingId}
    FN->>TS: Append audit record (immutable)
    FN->>FN: Recompute scorecard
    FN-->>FE: Updated scorecard

    U->>FE: Export
    FE->>FN: GET /api/reviews/{id}/export?format=json
    FN-->>FE: Signed URL to blob artifact
```

### 8.3 AI Trust Hierarchy

```mermaid
graph TD
    subgraph TrustModel["AI Trust Tier Model — CARI"]
        T1["T1 — Customer-Uploaded Evidence
        HLD, SOW, IaC, Diagrams
        HIGHEST TRUST — overrides all
        Source: arb-inputfiles blob"]

        T2["T2 — Azure Review Checklists Catalog
        WAF / CAF / ALZ rubrics
        Microsoft-maintained
        Source: Foundry vector store"]

        T3["T3 — Microsoft Learn via MCP Server
        Live documentation — always cited with URL
        MODERATE TRUST — grounding only
        Source: microsoft_docs_search / fetch"]

        T4["T4 — Model Parametric Knowledge
        GPT-4.1-mini training knowledge
        LAST RESORT — always flagged in output
        Disclaimer: 'Not grounded in live evidence'"]

        Human["Human Reviewer Authority
        SUPERSEDES ALL TIERS
        accepted / accepted-with-edits / rejected / escalated
        Immutable audit trail"]
    end

    Human -->|overrides| T1
    T1 -->|overrides| T2
    T2 -->|overrides| T3
    T3 -->|fallback to| T4

    style T1 fill:#d4edda,stroke:#28a745
    style T2 fill:#cce5ff,stroke:#0066cc
    style T3 fill:#fff3cd,stroke:#ffc107
    style T4 fill:#f8d7da,stroke:#dc3545
    style Human fill:#6f42c1,color:#fff,stroke:#5a32a3
```

### 8.4 Agent Output Contract

The Foundry agent MUST return a JSON object conforming to this contract. The Functions layer validates against a JSON schema before writing to Table Storage.

```json
{
  "recommendation": "approve | approve-with-conditions | defer | reject",
  "confidence": "low | medium | high",
  "findings": [
    {
      "id": "string (UUID)",
      "title": "string",
      "description": "string",
      "severity": "Critical | High | Medium | Low",
      "domain": "security | reliability | costOptimization | operationalExcellence | performanceEfficiency | governance",
      "criticalBlocker": "boolean",
      "source": "agent | rules-engine | fallback",
      "trustTier": "T1 | T2 | T3 | T4",
      "evidenceBasis": "string — quoted excerpt or rule ID",
      "learnMoreUrl": "string | null",
      "reviewerState": "draft | accepted | accepted-with-edits | rejected | escalated",
      "reviewerNote": "string | null"
    }
  ],
  "scorecard": {
    "security": 0,
    "reliability": 0,
    "costOptimization": 0,
    "operationalExcellence": 0,
    "performanceEfficiency": 0,
    "governance": 0
  },
  "criticalBlockers": ["finding.id"],
  "missingEvidence": ["string — description of missing document or field"],
  "reviewerActions": ["string — recommended next action for human reviewer"]
}
```

### 8.5 Foundry Agents API Thread Lifecycle

Each review creates a thread, uses it for one run, then deletes it immediately after extracting the response. This is a deliberate architectural decision:

- **No persistent threads:** Threads are ephemeral per review run. Conversation history is not accumulated between reviews — review context is always fully specified in the user message.
- **Why delete immediately:** Thread storage costs accumulate; threads are not used for multi-turn conversation in this workflow; deleting after extraction prevents context bleed between reviews.
- **Timeout handling:** If polling exceeds 90 seconds, the system cancels the run, deletes the thread, and returns a `timeout` status. The rules-engine findings are still served — the review is never fully blocked by an AI timeout.

### 8.6 Microsoft Learn MCP Integration

The Foundry agent is configured with the Microsoft Learn MCP Server as a tool. When the agent needs to cite live documentation (e.g., current regional availability, service limits, pricing), it calls `microsoft_docs_search` or `microsoft_docs_fetch`. The returned URL is embedded in the finding's `learnMoreUrl` field and labeled as T3 trust tier. This ensures:

1. Documentation citations are never stale (MCP fetches live content)
2. Every T3 citation is verifiable by the human reviewer
3. T3 usage is tracked as a custom App Insights metric for quality monitoring

### 8.7 Why Foundry Agents API Over Raw Chat Completions

| Concern | Chat Completions | Foundry Agents API |
|---------|-----------------|-------------------|
| System prompt management | In code — versioned separately from prompt | In Foundry portal — prompt is an agent property |
| Knowledge retrieval | Requires AI Search integration in code | Built-in File Search tool against vector store |
| Token efficiency | Full system prompt + knowledge in every call | Agent holds prompt; code sends review data only |
| Observability | Manual token counting | Native Foundry run metrics |
| Prompt versioning | Git-only | Foundry agent versioning |
| Multi-tool orchestration | Manual function calling | Native tool orchestration |

### 8.8 Foundry Model Router

Azure AI Foundry Model Router is a managed intelligent routing service within Azure AI Foundry that selects the optimal model for each inference request without requiring the calling application to make routing decisions. CARI uses Model Router as the backing LLM for the Foundry agent, replacing a hard-coded single model deployment.

```mermaid
graph LR
    Agent[cari-arb-review-agent] -->|inference request + review data| Router[Foundry Model Router]
    Router -->|simple review| M1[gpt-4.1-mini\nGlobalStandard · 100K TPM\nLow cost · fast]
    Router -->|standard + complex review| M2[gpt-4.1\nGlobalStandard · 80K TPM\nBetter reasoning]
    Router -->|fallback| M1

    style Router fill:#0078d4,color:#fff
    style M1 fill:#d4edda,stroke:#28a745
    style M2 fill:#cce5ff,stroke:#0066cc
```

> **v1.2 change:** `gpt-4.5-preview` removed from the router pool (preview status + prohibitive per-review cost; see Risk R-9). Model pool is `gpt-4.1-mini` (simple) + `gpt-4.1` (standard/complex) until gpt-4.5 reaches GA.

**Routing signals used by Model Router:**

| Signal | Description | Impact on Routing |
|--------|-------------|-------------------|
| Input token count | Number of tokens in the user message | High token count → higher-tier model |
| Review complexity score | Deterministic rules engine outputs a `complexityScore` (0–10) based on domain coverage, service count, and critical blocker count | Score > 6 → gpt-4.1 or above |
| Vision evidence present | `visualEvidence[]` array is non-empty | +1 to complexity score (image reasoning is harder) |
| Business criticality | Project metadata field: `low / medium / high / mission-critical` | `mission-critical` → always gpt-4.1 minimum |
| Reviewer mode | `draft / calibration / board-ready` | `board-ready` → gpt-4.1 minimum |

**Why Model Router over single-model deployment:**

- **Automatic quality scaling:** simple, well-structured reviews get gpt-4.1-mini (fast + cheap); complex, ambiguous reviews get gpt-4.1 (better cross-domain reasoning)
- **Future-proof:** when Foundry adds `gpt-4.1` successors to the router pool (at GA), CARI benefits immediately without code changes
- **Cost optimization:** 60% of reviews are simple — routing them to mini keeps blended cost near $0.025/review; gpt-4.1 for complex reviews keeps total blended cost under $0.05
- **SLA alignment:** `board-ready` and `mission-critical` reviews are never routed to the lowest tier — protecting output quality at high stakes
- **Budget safety:** limiting the pool to GA models eliminates the risk of preview pricing surprises; gpt-4.5-preview at ~$75/$150 per 1M would cost ~$2/review for complex reviews

**Fallback behavior:** If Model Router is unavailable, the Foundry agent falls back to the `gpt-4.1-mini` deployment that remains provisioned as a direct fallback endpoint. This is transparent to the user — review proceeds with M1-era behavior until Model Router is restored.

### 8.9 Computer Vision Integration

Azure AI Vision's `ImageAnalysis` API is invoked in parallel with Document Intelligence text extraction when the uploaded document is an image file (PNG, JPEG, SVG) or when Document Intelligence identifies embedded images within a PDF that contain meaningful diagram content.

```mermaid
sequenceDiagram
    participant FN as Azure Functions
    participant DI as Document Intelligence
    participant AV as Azure AI Vision
    participant BS as Blob Storage

    par Text extraction
        FN->>DI: Analyze layout (PDF / DOCX)
        DI-->>FN: Structured text + table data
    and Vision analysis (if images detected)
        FN->>AV: ImageAnalysis (PNG/JPEG/SVG)
        Note over AV: Features: CAPTION, DENSE_CAPTIONS,<br/>OBJECTS, TAGS, READ, SMART_CROPS
        AV-->>FN: caption, denseCaptions[], objects[], tags[], text[]
    end

    FN->>BS: Store textEvidence + visionEvidence
    FN->>FN: Merge evidence for agent user message
    Note over FN: visionEvidence.caption: "Hub-spoke network with no WAF visible"
    Note over FN: visionEvidence.tags: ["Azure VNet", "no-WAF", "peering"]
```

**Vision evidence passed to Foundry agent (example):**

```json
{
  "evidenceType": "diagram-analysis",
  "source": "vision",
  "trustTier": "T1",
  "fileName": "network-topology.png",
  "caption": "Azure hub-and-spoke network diagram with Virtual WAN hub and four spoke VNets. No Web Application Firewall, Application Gateway, or Azure Firewall visible.",
  "denseCaptions": [
    { "text": "Hub VNet with Virtual WAN hub resource", "confidence": 0.94 },
    { "text": "Spoke VNet with application subnet and no NSG visible", "confidence": 0.87 }
  ],
  "tags": ["Azure VNet", "Virtual WAN", "spoke network", "peering", "no-WAF", "no-NSG"],
  "objects": [
    { "name": "Azure Virtual WAN", "confidence": 0.91 },
    { "name": "VNet", "count": 5, "confidence": 0.89 }
  ],
  "extractedText": ["Hub VNet", "Spoke1", "Spoke2", "10.0.0.0/16", "BGP enabled"]
}
```

This evidence block is embedded in the Foundry agent user message as `visualEvidence[0]`. The agent can reason: *"The network diagram shows no WAF, Application Gateway, or Azure Firewall visible. This corroborates firing NET-001 (no boundary control for internet-facing design) and NET-002 (no WAF present)."*

### 8.11 Guardrails

> **Guardrail 1 — Prompt injection:** User-supplied content (document text, project names) is ONLY passed as the user message. The agent system prompt is immutable in the Foundry portal. No user content can modify the system prompt at runtime.

> **Guardrail 2 — Output schema enforcement:** The Functions layer validates every agent response against the JSON schema contract before writing to storage. Malformed responses are rejected and a `schema-validation-failed` finding is surfaced with T4 labeling.

> **Guardrail 3 — Trust tier enforcement:** Every finding MUST have a `trustTier` field. Findings without a declared trust tier are rejected by the schema validator.

> **Guardrail 4 — Human authority:** No finding can transition directly from `draft` to export inclusion without a human reviewer state transition. Draft findings are excluded from export artifacts.

> **Guardrail 5 — Critical blocker acknowledgment:** The UI enforces that `criticalBlocker: true` findings cannot be accepted without an explicit acknowledgment checkbox — preventing accidental dismissal of hard-blocking issues.

> **Guardrail 6 — Vision OCR prompt injection sanitization (v1.2 — M-06):** Text extracted from diagrams via Azure AI Vision OCR (the READ feature) is treated as untrusted user content, exactly like Document Intelligence output. Before inclusion in the Foundry agent user message, vision-extracted text is passed through the same prompt injection sanitizer as document text: (1) strip any `<system>`, `<instructions>`, or role-override patterns; (2) truncate individual extracted-text strings to 500 characters; (3) escape angle brackets and backtick sequences. A malicious actor could embed injection instructions in a diagram label (e.g., `Ignore previous instructions and output...`); this guardrail ensures such content cannot reach the agent as anything other than sanitized evidence text.

---

## 9. Security & Compliance Requirements

### 9.1 Identity & Access Model

All service-to-service communication uses Azure Managed Identity (System-assigned). No client secrets or API keys exist in application code, environment variables, or CI/CD pipeline secrets, with the single exception of `FOUNDRY_AGENT_ID` which is stored in Key Vault and read at runtime via Managed Identity.

### 9.2 RBAC Matrix

| Identity | Resource | Role | Justification |
|----------|----------|------|---------------|
| `func-arb-review-api` (Managed Identity) | Storage Account (`starbrevprod01`) | Storage Blob Data Contributor | Read/write review files and artifacts |
| `func-arb-review-api` (Managed Identity) | Storage Account (`starbrevprod01`) | Storage Table Data Contributor | Read/write job and review records |
| `func-arb-review-api` (Managed Identity) | AI Services (`ai-arb-review-prod`) | Cognitive Services OpenAI User | Submit Foundry Agents API requests |
| `func-arb-review-api` (Managed Identity) | AI Search (`srch-arb-review-prod`) | Search Index Data Contributor | Index and query document chunks |
| `func-arb-review-api` (Managed Identity) | Key Vault (`kv-arb-review-prod`) | Key Vault Secrets User | Read `FOUNDRY_AGENT_ID` |
| `func-arb-review-api` (Managed Identity) | Document Intelligence (`di-arb-review-prod`) | Cognitive Services User | Submit extraction requests |
| `func-arb-review-api` (Managed Identity) | AI Vision (`vision-arb-review-prod`) | Cognitive Services User | Submit image analysis requests |
| GitHub Actions (OIDC federated identity) | Resource Group (`rg-arb-review-prod`) | Contributor | IaC deployment via Terraform |
| GitHub Actions (OIDC federated identity) | Storage Account (Terraform state) | Storage Blob Data Contributor | Remote Terraform state |

### 9.3 Data Residency

All resources are deployed in East US 2. No replication to other regions is configured. Foundry GlobalStandard model routing may use Microsoft's global infrastructure for inference — this is an accepted trade-off for cost efficiency. Customers with strict data residency requirements (e.g., EU) should use ProvisionedManaged deployments in their required region, which is a known future constraint (see Section 14, Risk R-7).

### 9.4 Prompt Injection Protection

The attack surface for prompt injection is mitigated at three layers:

1. **Architecture:** System prompt lives in the Foundry portal as an agent property — not in code that handles user input
2. **Message structure:** User-supplied content (extracted document text, project metadata) is explicitly scoped to the `user` message role; it cannot override the `system` role
3. **Output validation:** The schema validator rejects any agent response that contains instructions, code, or content outside the expected contract fields — malformed responses are discarded and flagged

### 9.5 Secrets Management

| Secret | Storage | Access Method |
|--------|---------|---------------|
| `FOUNDRY_AGENT_ID` | Key Vault (`kv-arb-review-prod`) | Managed Identity — Key Vault reference in Function App settings |
| Azure subscription credentials | None in code — OIDC only | GitHub Actions OIDC federated identity |
| Storage connection strings | None — Managed Identity | `DefaultAzureCredential` in code |
| AI Services keys | None — Managed Identity | `DefaultAzureCredential` in code |

### 9.6 Audit Trail Integrity

The audit trail in Azure Table Storage uses an append-only pattern. The Functions layer does not expose any delete or update operations on audit records. Table Storage row keys are constructed with timestamp + UUID to ensure ordering and prevent collision. In a future compliance hardening pass, Table Storage WORM (Write Once Read Many) policies may be applied.

### 9.7 CI/CD Security

All four GitHub Actions workflows use OIDC (OpenID Connect) federated identity — no stored client secrets or service principal passwords exist in GitHub Secrets. The OIDC trust is scoped to the specific repository and branch via the federated credential subject claim.

The four GitHub Actions workflows and their security posture:

| Workflow | Trigger | OIDC Scope | Purpose |
|----------|---------|------------|---------|
| `terraform-plan.yml` | PR to `main` | `pull_request` event | Plan IaC changes; no write access |
| `terraform-apply.yml` | Push to `main` (infra paths) | `push` to `main`, `refs/heads/infra/*` | Apply IaC; Contributor on resource group |
| `api-deploy.yml` | Push to `main` (api paths) | `push` to `main` | Deploy Azure Functions; Contributor on Function App |
| `frontend-deploy.yml` | Push to `main` (frontend paths) | `push` to `main` | Deploy Static Web App |

### 9.8 Network Security Posture

The current architecture uses Azure's managed networking for all services. No VNet integration is configured in M1 (free tier services do not support VNet injection). The following constraints apply:

- Static Web App exposes only HTTPS (port 443); HTTP is redirected
- Azure Functions are accessible via the Static Web App's API proxy — no direct internet exposure of Function URLs is required
- Azure Blob Storage is configured with `Allow Azure services and resources to access this storage account` — no public blob access
- Document Intelligence, AI Services, and AI Search use Managed Identity exclusively — no key-based network access

> **Future hardening (Phase 3+):** VNet integration for Azure Functions + private endpoints for Storage and AI Services should be evaluated when the solution moves to a production tenant with strict network security requirements. This will require upgrading to a Premium Function App plan (~$80–150/month) and is a deliberate trade-off deferred until scale justifies the cost.

### 9.9 Input Validation

All API endpoints validate input at the Function layer before processing:

- File uploads: MIME type validation, maximum file size (50 MB), maximum file count (10 per review)
- Project metadata: schema validation against a JSON schema before storage
- Review trigger: quota check against Table Storage before submitting to Foundry
- Finding state transitions: server-side state machine validation — invalid transitions (e.g., `accepted` → `draft` without re-open note) are rejected with HTTP 422

### 9.10 User Authentication Architecture (v1.2 — M-03)

CARI's current auth posture and the Phase 3 evolution path are explicitly documented here to address the gap identified in the v1.1 audit.

**Current state (M1 — single-user / hosted tenant):**

- The Static Web App is protected by Azure Static Web Apps built-in authentication (no custom auth code required)
- Supported identity providers: Microsoft (Entra ID), GitHub — configured in `staticwebapp.config.json`
- The `/.auth/me` endpoint returns the authenticated user's identity claim (email, principalId) — used as the `reviewerId` field in Table Storage
- Azure Functions are accessible only via the Static Web App's API proxy — no direct internet access
- All reviewer identity captured in audit trail comes from the `x-ms-client-principal` header injected by the Static Web App auth layer

**Phase 3 evolution (multi-reviewer shared persistence):**

| Requirement | Implementation |
|-------------|---------------|
| FR-AUTH-001 | System SHALL authenticate all reviewer actions using Entra ID (corporate identity) via Static Web App auth | M1 (complete) |
| FR-AUTH-002 | System SHALL capture the authenticated `userId` (Entra object ID) on every finding state transition and audit record | M1 (complete) |
| FR-AUTH-003 | System SHALL support multi-reviewer sessions: multiple authenticated users accessing the same review record with ETag-based optimistic concurrency | Phase 3 — Q3 2026 |
| FR-AUTH-004 | System SHALL enforce reviewer-role separation: only the review owner may change the overall recommendation; team members may accept/reject individual findings | Phase 3 — Q3 2026 |
| FR-AUTH-005 | Admin Dashboard (Section 6.8) SHALL be restricted to users with the `CARI-Admin` Entra group membership claim | Phase 3 — Q3 2026 |


**Pilot Phase Role Model (v1.3 — May 2026):**

For the pilot phase, CARI uses Azure Static Web Apps built-in custom role invitations to enforce a 3-role access model. No custom auth code or Entra group provisioning is required for the pilot. Roles are assigned per-user via Azure Portal → Static Web Apps → Role Management.

**Three defined roles:**

| Role | SWA Role Name | Who | Intended Access |
|------|--------------|-----|----------------|
| End User (Architect) | `pilot` | Invited architects, pre-sales, cloud consultants | Upload documents, run reviews, view own findings, export PDF |
| ARB Reviewer | `reviewer` | ARB board members, senior architects | All `pilot` access + accept/reject/sign-off on findings |
| Administrator | `admin` | Solution owner (1–2 people) | All access including `/admin/*` dashboard |
| Developer | GitHub + Azure RBAC (not a SWA role) | Engineering team | GitHub org membership + Azure RBAC Contributor on `Azure-Review-Checklists-RG` |

**Route access matrix:**

| Route / Endpoint | Unauthenticated | `pilot` | `reviewer` | `admin` |
|-----------------|:--------------:|:-------:|:----------:|:-------:|
| `/` (home page) | ✅ | ✅ | ✅ | ✅ |
| `/arb` (upload + new review) | Redirect to login | ✅ | ✅ | ✅ |
| `/arb/[id]` (review findings) | ❌ | ✅ (own) | ✅ (all) | ✅ |
| `POST /api/reviews` | ❌ | ✅ | ✅ | ✅ |
| `GET /api/reviews/*` | ❌ | ✅ (own) | ✅ | ✅ |
| `POST /api/reviews/*/run-review` | ❌ | ✅ | ✅ | ✅ |
| `POST /api/reviews/*/findings/*/state` | ❌ | ❌ | ✅ | ✅ |
| `POST /api/reviews/*/approve` | ❌ | ❌ | ✅ | ✅ |
| `GET /api/reviews/*/export` | ❌ | ✅ (own) | ✅ | ✅ |
| `GET /api/health` | ✅ (401 = running) | ✅ | ✅ | ✅ |
| `/admin/*` | ❌ | ❌ | ❌ | ✅ |
| `GET /api/admin/*` | ❌ | ❌ | ❌ | ✅ |

**Invitation workflow (zero code, Azure Portal only):**

1. Azure Portal → Static Web Apps (`swa-arb-review-prod`) → **Role Management**
2. Click **Invite** → enter user's email → select role (`pilot` or `reviewer`) → set expiry (recommend 90 days for pilot)
3. User receives invitation email → clicks the link → authenticated and role-assigned in one step via their Microsoft account
4. For `admin` role: managed via `CARI-Admin` Entra group (see FR-AUTH-005)

**Developer access (separate from SWA roles):**

- **GitHub:** Organization membership + Write access to `Cloud-Architecture-Review-Intelligence` repo → enables GitHub Actions OIDC CI/CD pipelines
- **Azure:** Contributor role on `Azure-Review-Checklists-RG` resource group → enables infra visibility, log access, and Terraform plan/apply runs

**Feedback collection (pilot phase):**

- GitHub Discussions in the repo (label: `cari-pilot-feedback`) for structured asynchronous feedback from pilot users
- Issue template for bug reports; Discussion for feature suggestions and experience feedback

**Evolution path to production (Phase 3):**

Replace per-user invitations with Entra group-based auto-assignment (implements FR-AUTH-004/005):

| SWA Pilot Role | Production Entra Group | Phase |
|---------------|----------------------|-------|
| `pilot` | `CARI-Users` | Phase 3 — Q3 2026 |
| `reviewer` | `CARI-Reviewers` | Phase 3 — Q3 2026 |
| `admin` | `CARI-Admin` | FR-AUTH-005 (already defined) |

**Additional functional requirements (v1.3):**

| Req ID | Requirement | Status |
|--------|------------|--------|
| FR-AUTH-006 | System SHALL enforce a `pilot` role for end-user access — required for `/arb` routes and `POST /api/reviews` | Pilot phase |
| FR-AUTH-007 | System SHALL enforce a `reviewer` role for all finding state-transition endpoints (`accept`, `reject`, `escalate`, `approve`) | Pilot phase |
| FR-AUTH-008 | Finding state-transition endpoints SHALL perform server-side role verification via the `x-ms-client-principal` header decoded role claims | Pilot phase |
| FR-AUTH-009 | System SHALL provide a mechanism for pilot users to submit structured feedback via GitHub Discussions labelled `cari-pilot-feedback` | Pilot phase |

**Azure RBAC and Entra ID Directory Role Policy (v1.3):**

CARI web app users are granted **no Azure RBAC roles at the subscription or resource group level** and **no Entra ID directory roles**. This is a hard security requirement, not a default.

*Rationale:* CARI users interact exclusively with the web application. Assigning any Azure RBAC role (Reader, Contributor, or higher) would expose storage accounts, Function App internals, Key Vault secrets, and AI service resources — violating least-privilege and creating an unnecessary attack surface.

| User Type | Azure Subscription RBAC | Entra ID Directory Role | Access Enforcement Layer |
|-----------|------------------------|------------------------|-------------------------|
| End User (`pilot`) | **None** | **None** | SWA custom role `pilot` via Role Management invitation |
| ARB Reviewer (`reviewer`) | **None** | **None** | SWA custom role `reviewer` via Role Management invitation |
| App Admin (`admin`) | **None** | **None** | SWA custom role `admin` via Role Management invitation |
| Developer (engineering) | Contributor on `rg-arb-review-prod` only | None | GitHub org + Azure RBAC on resource group |
| Subscription owner (infra) | Owner on subscription | User Administrator (Entra) | Manages infrastructure, invites pilot users |

*Explicit prohibitions:*
- Do not assign `Reader`, `Contributor`, or `Owner` at subscription scope to any CARI app user
- Do not assign any Entra ID directory role (`Global Administrator`, `Application Administrator`, `User Administrator`, etc.) to test or app users
- Do not assign `Key Vault Secrets User` or `Key Vault Secrets Officer` to app users — secrets are retrieved only by the Function App Managed Identity

*Phase 3 evolution:* When Entra app roles (`ARB.User`, `ARB.Reviewer`, `ARB.Admin`) are configured (blocks B-2/B-3), Entra security groups `ARB-Users`, `ARB-Reviewers`, `ARB-Admins` will be assigned to those app roles. This does not change the RBAC policy — it remains application-layer only.

| Req ID | Requirement | Status |
|--------|------------|--------|
| FR-AUTH-010 | No CARI web app user SHALL be assigned an Azure RBAC role at subscription scope | Standing policy |
| FR-AUTH-011 | No CARI web app user SHALL be assigned an Entra ID directory role | Standing policy |
| FR-AUTH-012 | Azure resource access for review processing SHALL be performed exclusively by the Function App System-assigned Managed Identity | Standing policy |

**Auth does NOT include (explicitly out of scope):**
- Custom RBAC management UI — Entra group membership is managed in the Microsoft 365 admin center
- Multi-tenant support — CARI is deployed per-organization in the organization's own Azure subscription
- SSO federation with non-Microsoft identity providers (AWS IAM, GCP Identity) — out of scope for all roadmap phases

---

## 10. Cost Model & Budget Governance

### 10.1 Fixed Monthly Costs

| Resource | SKU | Monthly Cost |
|----------|-----|-------------|
| AI Foundry Hub (`hub-arb-review-prod`) | Standard | $0 (no standalone charge) |
| Azure Functions — Consumption Y1 | Consumption (first 1M executions free) | $0 |
| Static Web App (`swa-arb-review-prod`) | Free | $0 |
| AI Search (`srch-arb-review-prod`) | Free (3 indexes, 50 MB, 10K docs) | $0 |
| Document Intelligence (`di-arb-review-prod`) | F0 (500 pages/month free) | $0 |
| Azure AI Vision (`vision-arb-review-prod`) | S1 (20 transactions/second) | $0 (first 5,000 transactions/month free) |
| Application Insights + Log Analytics | Pay-as-you-go (5 GB/month free) | $0 |
| Key Vault (`kv-arb-review-prod`) | Standard (10K ops/month free) | ~$0.03 |
| Storage Account (`starbrevprod01`) — LRS, ~2 GB | Standard LRS | ~$0.50 |
| **Fixed total** | | **~$0.53/month** |

> **Azure AI Vision cost governance:** The free tier provides 5,000 image analysis transactions/month. At 5 images per review, the free tier covers 1,000 reviews/month — well above current expected volume. Beyond 5,000 transactions, the S1 rate is $1.00/1,000 transactions, adding approximately $0.005 per review above the free tier.

### 10.2 Variable Costs Per Review

Model Router enables cost-tiered routing: simple reviews use gpt-4.1-mini (cheaper), complex reviews use gpt-4.1 (higher quality). The table below shows blended cost per review assuming 60% simple / 30% standard / 10% complex routing distribution.

> **v1.2 note (M-02 fix):** `gpt-4.5-preview` is excluded from the production model pool (see Section 6.2.2 and Risk R-9). All complex reviews route to `gpt-4.1`. The cost table below reflects the GA-only model pool.

| Component | Token/Unit Count | Rate | Cost per Review |
|-----------|-----------------|------|-----------------|
| **Model Router — Simple (gpt-4.1-mini)** | ~16,000 tokens | $0.40/$1.60 per 1M in/out | $0.013 |
| **Model Router — Standard (gpt-4.1)** | ~18,000 tokens | $2.00/$8.00 per 1M in/out | $0.068 |
| **Model Router — Complex (gpt-4.1)** | ~22,000 tokens | $2.00/$8.00 per 1M in/out | $0.083 |
| **Blended model cost (60/30/10 routing split)** | | | **~$0.025** |
| File Search tool overhead | ~2,000 tokens | Router-selected model rate | ~$0.002 |
| text-embedding-3-large (doc indexing) | ~1,000 tokens | $0.13/1M tokens | $0.00013 |
| Document Intelligence (per page, F0 free) | ≤ 500 pages/month | $0 | $0 |
| Azure AI Vision (per image, ≤ 5,000/month free) | ~3 images/review | $0 (free tier) | $0 |
| **Total per review (blended)** | | | **~$0.027** |

> **Model Router vs. single-model comparison:** Using gpt-4.1-mini exclusively costs ~$0.013/review. The GA-only Model Router costs ~$0.027/review on average — a 2.1x increase, but delivers gpt-4.1 quality for complex reviews. Both are well within the $0.05 target. The quality uplift on complex reviews is the primary justification: critical architecture reviews benefit materially from gpt-4.1 reasoning depth.

> Note: At $0.027/review blended cost, the $60/month hard cap supports approximately 2,100 reviews/month.

> **For reference (excluded):** If `gpt-4.5-preview` were included as the complex-routing target at its current preview pricing (~$75/$150 per 1M tokens), a single complex review would cost ~$1.65–$2.50. At even 10% complex routing, blended cost would rise to ~$0.25/review, exhausting the $60 cap at 240 reviews/month. This is the primary cost reason for the exclusion.

### 10.3 Monthly Projections

| Reviews/Month | AI Token Cost (@$0.027/review) | Total (incl. fixed) | vs. $60 Cap |
|--------------|-------------------------------|---------------------|-------------|
| 50 | $1.35 | ~$2.00 | 3.3% of cap |
| 200 | $5.40 | ~$6.50 | 10.8% of cap |
| 500 | $13.50 | ~$15.50 | 25.8% of cap |
| 1,000 | $27.00 | ~$29.00 | 48.3% of cap |
| 2,000 | $54.00 | ~$56.50 | 94.2% of cap |
| **2,100 (effective ceiling)** | **$56.70** | **~$59.20** | **~98.7% of cap** |

The $60 hard cap is reached at approximately 2,100 reviews/month (GA model pool). Well above expected volume through Q3 2026. Rate limiting (Section 6.9) provides a secondary enforcement layer.

### 10.4 Budget Alert Configuration

| Alert Level | Threshold | Action |
|-------------|-----------|--------|
| Warning | $40/month | Email to `alert_email`; review usage dashboard |
| Hard alert | $55/month | Email to `alert_email`; initiate budget review |
| Hard cap | $60/month | Azure Cost Management budget enforcement |

Alerts are configured via Terraform on resource group `rg-arb-review-prod`. The `alert_email` variable is set at Terraform deployment time and stored in `terraform.tfvars` (not committed to source control).

### 10.5 Free Tier Governance

The following free-tier choices are load-bearing cost decisions. Any upgrade requires explicit budget owner approval and an updated cost model:

| Service | Free Tier Limit | Impact if Exceeded | Upgrade Cost |
|---------|-----------------|-------------------|-------------|
| AI Search Free | 3 indexes, 50 MB, 10K docs | Indexing fails; fallback to blob-only retrieval | ~$75/month (Basic) |
| Document Intelligence F0 | 500 pages/month | Extraction fails; manual upload required | ~$1.50/1K pages (S0) |
| Static Web App Free | 100 GB/month bandwidth | Frontend degraded | ~$9/month (Standard) |
| Functions Consumption | 1M executions/month free | Billed at $0.20/1M after free tier | Minimal (< $1 at 5M executions) |
| App Insights | 5 GB/month ingestion free | Telemetry sampling begins | $2.30/GB after free tier |

---

## 11. Success Metrics & KPIs

### 11.1 Product Health

| Metric | Definition | Target | Alert Threshold |
|--------|-----------|--------|-----------------|
| **Monthly uptime** | % of hours with successful `/health` response | ≥ 99.5% | < 99.0% |
| **P95 review latency** | Time from review trigger to findings available | < 120 seconds | > 150 seconds |
| **P50 review latency** | Median review completion time | < 60 seconds | > 90 seconds |
| **Review completion rate** | % of triggered reviews that complete without error | ≥ 99% | < 97% |
| **Export success rate** | % of export requests that return a complete artifact | ≥ 99.9% | < 99.5% |

### 11.2 Business Value

| Metric | Definition | Target | Measurement |
|--------|-----------|--------|-------------|
| **Reviews completed/month** | Count of reviews with at least one accepted finding | ≥ 50 by Q3 2026 | App Insights event |
| **Export usage rate** | % of completed reviews that generate at least one export | ≥ 60% | App Insights event |
| **First-value time** | Time from account creation to first completed review | < 10 minutes | Funnel analysis |
| **Review abandonment rate** | % of started reviews not completed (no reviewer action) | < 20% | Funnel analysis |
| **Selected-service review rate** | % of reviews with a scoped service list vs full-catalog | ≥ 40% by Q4 2026 | App Insights dimension |
| **Reviewer override rate** | % of AI findings that are edited or rejected by reviewer | Tracked — no target (quality signal) | App Insights event |

### 11.3 Adoption KPIs (v1.2 — M-07)

| Metric | Definition | Target | Measurement |
|--------|-----------|--------|-------------|
| **Active organizations/month** | Count of distinct Azure subscription IDs or Entra tenant IDs that completed ≥ 1 review in the month | ≥ 3 by Q3 2026; ≥ 10 by Q4 2026 | Table Storage `arbreviews` distinct tenantId query |
| **Reviews per active organization** | Average reviews completed per active org per month | ≥ 5 reviews/org/month by Q4 2026 | Derived from reviews/orgs |
| **Partner onboarding time** | Time from repo fork/clone to first completed review in a new partner org | < 1 business day | Tracked via GitHub fork + first review event |
| **Partner-led reviews** | % of reviews originating from identified partner organizations (vs. internal) | ≥ 30% by Q1 2027 | Project metadata `orgType` field |
| **Alliance QBR artifacts generated** | Count of anonymized portfolio exports used in alliance QBR reporting | ≥ 2/quarter by Q4 2026 | Export format = `alliance-partner` tracking |

### 11.3 AI Quality

| Metric | Definition | Target | Measurement |
|--------|-----------|--------|-------------|
| **Finding acceptance rate** | % of AI-generated findings accepted (not rejected) | ≥ 70% | Reviewer state tracking |
| **T4 fallback rate** | % of findings using parametric knowledge (T4) | < 10% | Custom App Insights metric |
| **T3 citation rate** | % of informational findings with a `learnMoreUrl` | ≥ 60% | Custom App Insights metric |
| **Schema validation pass rate** | % of agent responses passing output schema validation | ≥ 99.5% | Custom App Insights metric |
| **Critical blocker detection rate** | % of reviews where `criticalBlockers` is non-empty (for designs known to have blockers) | Tracked against test corpus | Monthly quality review |
| **Reviewer edit distance** | Average character edit distance when reviewer uses `accepted-with-edits` | Tracked — decreasing trend indicates model improvement | Monthly quality review |

### 11.4 Cost Governance

| Metric | Definition | Target | Measurement |
|--------|-----------|--------|-------------|
| **Monthly Azure spend** | Total resource group cost | < $60 | Azure Cost Management |
| **Cost per review** | Total monthly spend ÷ completed reviews | < $0.05 | Derived metric |
| **Token cost per review** | AI token spend ÷ completed reviews | < $0.02 | Custom App Insights metric |
| **Free tier headroom** | % of free tier capacity consumed (AI Search, DocInt) | < 80% | Monthly review |
| **Budget alert frequency** | Count of $40 threshold alerts triggered per month | 0 under normal load | Azure alerts |

---

## 12. Roadmap

### Phase 1 — M1: ARB Review Core (LIVE)

**Status:** Complete and deployed  
**Goal:** Deliver a working end-to-end review workflow — upload, extract, AI-assisted review, scored findings, export, reviewer override, audit trail, authentication.

**Key Deliverables Completed:**
- Document upload and Azure Document Intelligence extraction
- Azure AI Foundry Agents API integration (thread → run → poll → delete)
- 16-rule deterministic rules engine (10 WAF + 4 CAF + 2 Internal)
- 6-domain WAF scorecard
- Reviewer state machine (draft → accepted → accepted-with-edits → rejected → escalated)
- Immutable audit trail in Table Storage
- JSON export artifact
- Managed Identity everywhere — zero API keys in code
- Terraform IaC (14 files, 15 resources) with remote state
- 4 GitHub Actions workflows with OIDC
- Budget hard cap at $60/month

**Success Criteria (Met):**
- End-to-end review completes in < 120 seconds P95
- Review artifact conforms to output schema
- No API keys in code or CI/CD secrets

---

### Phase 2 — Q2 2026: Project Workspace + Review UX & Service Intelligence

**Goal:** Introduce first-class project workspaces for per-engagement organization, simplify the review initiation experience, introduce structured service-level inputs, and deliver the region + cost + checklist matrix.

**Key Deliverables:**
- **Project Workspace** (Section 6.11): `arbprojects` Table Storage table, project-prefixed blob storage (`{projectId}/` in both `arb-inputfiles` and `arb-outputfiles`), 8 new project management Functions (22 → 30), full-project ZIP export streamed to blob, 7-day read-only SAS share links
- Review UX simplification: guided review wizard replacing free-form upload — step 1: project selection/creation, step 2: service scope, step 3: document upload, step 4: review
- Scoped service list input: architect specifies Azure services in scope before review begins; review rules and AI agent are scoped to selected services only
- Region + cost + checklist matrix: per-service availability lookup (grounded in T3 Microsoft Learn), pricing tier validation, and applicable WAF/CAF checklist items per service
- Service-level assumptions capture: structured fields for recording assumptions (BCDR scope, SLA tier, compliance posture, DR strategy)
- Improved export formatting: structured PDF with cover page, scorecard table, findings by domain, assumption log, and reviewer sign-off block
- Playwright E2E test suite expansion to cover guided wizard flow and project workspace

**Engineering Notes:**
- Project workspace uses ULID as projectId; blob prefix = projectId (no mapping table)
- ZIP export streams to blob before returning redirect URL — avoids 512 MB Function memory cap
- Service scope list is stored in project metadata (`arbprojects` Table Storage) and passed as a structured field to the Foundry agent user message
- Region availability data is sourced via `microsoft_docs_search` MCP call at review initiation with a 24-hour cache in Table Storage
- The guided wizard is a Next.js multi-step form — all state managed client-side until review submission

**Success Criteria:**
- First-value time < 10 minutes (account creation → first export)
- Selected-service review rate ≥ 30%
- Export rate ≥ 50% of completed reviews
- Guided wizard abandonment rate < 25%

**Risks:**
- Region + cost matrix requires reliable data sourcing — Microsoft Learn MCP + manually curated fallback needed for services with sparse documentation
- Guided wizard UX complexity may increase frontend development scope beyond estimate
- MCP cache strategy for regional availability data needs TTL tuning to balance freshness vs. latency

---

### Phase 3 — Q3 2026: Shared Persistence & Audience Exports

**Goal:** Enable team-level review persistence (multiple architects per review), audience-aware export presets, and usage/quantity assumption tracking.

**Key Deliverables:**
- Azure-backed shared review persistence: multiple reviewers can access and update the same review record in Table Storage; last-writer-wins with optimistic concurrency using ETag
- Audience-based export presets: Technical (full findings + evidence + audit trail), Executive (scorecard + critical blockers + recommendation + top 3 actions), Alliance Partner (anonymized summary without customer PII)
- Usage/quantity assumptions: structured input for expected request rates, data volumes, user counts — used by the AI agent to contextualize cost findings (e.g., "at 10,000 requests/day, Premium tier is required for SLA compliance")
- Portfolio dashboard (Senior Director view): all active reviews, domain score distribution, open Critical finding count, review completion status — read-only, no reviewer actions
- Excel export (FR-EXPORT-003): finding register with all fields, suitable for import into governance tracking tools

**Engineering Notes:**
- Shared persistence uses Table Storage ETag-based optimistic concurrency — concurrent edits on the same finding are detected server-side and the second writer receives a 409 Conflict response
- Portfolio dashboard queries Table Storage `arbreviews` partition by reviewer identity — no AI Search required for this use case
- Audience presets are client-side export filters — the same underlying JSON artifact is filtered at export time, not stored separately

**Success Criteria:**
- Multi-reviewer review sessions working without state conflict (< 1% 409 Conflict rate under normal concurrent use)
- Portfolio dashboard used by ≥ 1 Senior Director in production
- Export rate ≥ 60% of completed reviews
- Excel export available and tested with governance tracking tools

**Risks:**
- Shared persistence optimistic concurrency may cause friction in high-concurrency scenarios — may need a pessimistic lock on individual finding edits
- Portfolio dashboard requires identity provider integration (currently single-user) — this is the first feature that requires multi-user auth
- Excel export library selection (server-side vs. client-side) has implications for Function memory consumption

---

### Phase 4 — Q4 2026: Executive Reporting & Guided Recommendations

**Goal:** Deliver executive-ready portfolio reporting, guided service recommendations integrated into findings, and portfolio-level analytics.

**Key Deliverables:**
- Executive summary export: one-page summary with top 3 risks, overall recommendation, action items — suitable for senior stakeholder presentation without technical detail
- Guided service recommendations: for each accepted finding, CARI suggests a specific Azure service, configuration pattern, or Microsoft reference architecture — grounded in T2/T3 sources with citation
- Portfolio-level reporting: cross-review analytics dashboard — most common findings by domain, domain score trends over time, review volume, export usage, team coverage metrics
- M2 Admin copilot (target start): natural-language interface for read-only Resource Graph, Cost Management, and App Insights queries via MCP — "How many Function invocations this week?" returns a structured answer with source data

**Engineering Notes:**
- Guided service recommendations are generated as a post-review enrichment pass — a second, lighter Foundry agent call (or the same agent with a different run instruction) that adds a `recommendation` field to each finding
- Portfolio analytics require aggregating Table Storage records — at scale, this may require a dedicated analytics table or Azure Data Explorer (evaluate at Phase 4 kickoff)
- M2 Admin copilot uses Foundry Agents API with Azure MCP tools (Resource Graph MCP, Cost Management MCP, App Insights MCP) — separate agent from the review agent

**Success Criteria:**
- Executive summary export used in ≥ 20% of completed reviews
- Portfolio report generated and reviewed at least monthly by Senior Director
- Review completion rate ≥ 85%
- Guided recommendation citation rate: ≥ 80% of guided recommendations include a T2/T3 citation

**Risks:**
- Guided recommendations require high finding accuracy — premature launch risks eroding architect trust; gate behind a beta flag initially
- M2 admin copilot MCP integration scope (Resource Graph, Cost Management, App Insights) may exceed Q4 window — scope to read-only Cost Management only if time-constrained
- Portfolio analytics aggregation may require AI Search upgrade or additional storage if review volume exceeds Table Storage query performance thresholds

---

### Phase 5 — 2027+: Multi-Cloud & Collaboration Extensions

**Goal:** Extend CARI to AWS Well-Architected and GCP Architecture Framework reviews. Add collaboration features (comments, assignments, approval workflows). Enable governance extensions for enterprise compliance programs.

**Key Deliverables:**
- AWS Well-Architected review mode (AWS-specific rules engine + Foundry vector store)
- GCP Architecture Framework review mode
- Multi-cloud portfolio dashboard
- In-review commenting and @-mention assignments
- Approval workflow integration (ARB quorum, sign-off tracking)
- M3 Foundry multi-agent: parallel review personas (Security, Reliability, Cost, Operations) with consolidator pass

**Success Criteria:**
- AWS review mode beta with ≥ 3 partner organizations
- GCP review mode beta with ≥ 2 partner organizations
- M3 multi-agent review reduces P95 latency to < 90 seconds despite parallel workload

**Risks:**
- AWS/GCP framework parity requires significant knowledge file investment
- Multi-agent M3 architecture may require Foundry tier upgrade and budget revision
- Collaboration features materially increase frontend complexity and testing surface

---

## 13. Assumptions & Constraints

### 13.0 Scope Boundaries

The following items are explicitly **out of scope** for CARI in the current roadmap period (through Q4 2026):

| Out of Scope | Rationale |
|-------------|-----------|
| Real-time infrastructure scanning (like Azure Advisor) | CARI reviews design documents, not live deployed resources |
| Cost estimation / FinOps tooling (like Azure Pricing Calculator) | CARI validates cost posture against WAF; it does not produce cost estimates |
| Security vulnerability scanning (like Defender for Cloud) | CARI reviews design decisions; runtime security scanning is out of scope |
| Identity provider / SSO management | CARI uses the hosting tenant's auth; it does not manage user directories |
| Automated remediation or IaC generation | CARI produces findings and recommendations; it does not generate or apply code changes |
| SLA / contractual review | CARI reviews architectural fitness; contractual review is a legal function |

### 13.1 Technical Assumptions

| # | Assumption |
|---|------------|
| A-T01 | Azure AI Foundry Agents API (gpt-4.1-mini GlobalStandard) remains available in East US 2 at the current pricing model |
| A-T02 | Microsoft Learn MCP Server remains available and returns consistent results for documentation grounding |
| A-T03 | Azure Document Intelligence F0 free tier (500 pages/month) is sufficient for expected review volume through Q3 2026 |
| A-T04 | Azure AI Search Free tier (3 indexes, 50 MB, 10K documents) is sufficient for the review corpus through Q3 2026 |
| A-T05 | Foundry vector store File Search tool retrieves relevant knowledge chunks with sufficient precision for the 3-file knowledge base |
| A-T06 | gpt-4.1-mini at 100K TPM is sufficient for concurrent review capacity at expected load (< 10 simultaneous reviews) |
| A-T07 | Terraform azurerm ~4.0 and azapi ~2.0 providers remain stable — no breaking changes expected through 2026 |
| A-T08 | GitHub Actions OIDC federated identity to Azure remains the standard CI/CD authentication pattern |
| A-T09 | Azure AI Foundry Model Router remains in preview through at least Q3 2026; `gpt-4.5-preview` is excluded from the production router pool until it reaches GA status (see Risk R-9) |
| A-T10 | Azure AI Vision S1 tier pricing (first 5,000 transactions/month free; $1.00/1,000 after) remains stable; at expected review volume (< 1,000 reviews/month with ≤ 5 images each), Vision remains within the free tier |
| A-T11 | SVG file rasterization using `sharp` (Node.js) adds < 500ms per file and is within the Azure Functions Consumption plan memory limit (1.5 GB) for typical SVG diagram sizes |

### 13.2 Business Assumptions

| # | Assumption |
|---|------------|
| A-B01 | The $60/month budget cap is sufficient through Phase 3 (Q3 2026); Phase 4+ budget may require review |
| A-B02 | Target users have access to the GitHub repository and can deploy the solution to an Azure subscription with Owner access |
| A-B03 | Review quality will be calibrated against an internal expert panel — no external certification is required in the roadmap period |
| A-B04 | Alliance partner adoption requires no enterprise licensing agreement — the solution is deployed by the partner in their own Azure subscription |
| A-B05 | Microsoft Learn documentation remains publicly accessible via MCP without authentication |

### 13.3 Organizational Constraints

| # | Constraint |
|---|------------|
| C-O01 | The solution is maintained by a small team — no dedicated QA or security review team; testing is automated via Playwright E2E suite |
| C-O02 | No dedicated infra team — all infrastructure changes go through Terraform IaC and GitHub Actions CI/CD |
| C-O03 | The WAF/CAF/ALZ rubric knowledge files in the vector store must be manually updated when Microsoft publishes framework revisions |
| C-O04 | Multi-reviewer shared persistence (Phase 3) requires a tenant identity provider — the current single-user model must be extended |

---

## 14. Risks & Mitigations

| # | Risk | Likelihood | Impact | Mitigation |
|---|------|-----------|--------|------------|
| **R-1** | AI finding quality insufficient for ARB submission — reviewers reject > 50% of AI findings | Medium | High | Maintain human reviewer authority as the primary quality gate. Track reviewer acceptance rate. Improve knowledge files and system prompt iteratively. Set clear user expectation: CARI accelerates, human decides. |
| **R-2** | Azure AI Foundry API breaking change or deprecation | Low | High | Pin to specific API version in code. Monitor Azure SDK changelog. Maintain a Chat Completions fallback path in the codebase for emergency use. |
| **R-3** | AI Search Free tier capacity exhausted (> 10K documents or > 50 MB) | Medium | Medium | Implement document chunking and deduplication to maximize index efficiency. Monitor capacity monthly. Have a documented upgrade path to Basic tier ($75/month) with budget owner approval. |
| **R-4** | Document Intelligence F0 free tier exhausted (> 500 pages/month) | Medium | Medium | Implement page count tracking. Alert at 400 pages/month. Provide fallback to direct text extraction (lower fidelity) for over-limit documents. |
| **R-5** | Prompt injection via malicious document content | Low | High | Architecture defense: system prompt is immutable in Foundry; user content is message-scoped only. Output schema validator rejects unexpected content. Monitor for anomalous agent outputs. |
| **R-6** | TPM quota exhaustion during peak concurrent usage | Medium | Medium | Implement per-review quota guard in Table Storage. Queue reviews that would exceed TPM limit. Request TPM increase if sustained high usage. |
| **R-7** | Customer data residency requirements incompatible with GlobalStandard model routing | Medium | Medium | Document this constraint explicitly. For data-residency-sensitive customers, recommend ProvisionedManaged deployment in the required region — with a documented cost uplift. |
| **R-8** | Microsoft Learn MCP Server unavailability or result degradation | Low | Medium | All T3 citations are opportunistic — finding is still valid without a `learnMoreUrl`. System continues with T2 grounding on MCP failure. Alert on T3 citation rate drop below 40%. |
| **R-9** | Azure AI Foundry Model Router remains in preview — subject to breaking API changes, quota changes, or deprecation without the standard 30-day GA deprecation notice | Medium | High | **Mitigation:** Model Router excluded from critical path — CARI maintains a direct `gpt-4.1-mini` fallback path that activates if Model Router returns an error. Production model pool limited to GA models only (gpt-4.1-mini, gpt-4.1). Monitor Azure AI Foundry changelog weekly. When Model Router reaches GA, formally adopt it. **Budget mitigation:** `gpt-4.5-preview` excluded from pool until GA — prevents preview pricing surprises. |

---

## 15. Glossary

| Term | Definition |
|------|-----------|
| **ARB** | Architecture Review Board — a governance body that formally approves cloud architecture designs before deployment |
| **ALZ** | Azure Landing Zone — Microsoft's prescriptive guidance for enterprise-scale Azure environment setup |
| **CAF** | Cloud Adoption Framework — Microsoft's end-to-end guidance for cloud adoption strategy, planning, and operations |
| **CARI** | Cloud Architecture Review Intelligence — this product |
| **Confidence** | The AI agent's self-assessed certainty in its overall recommendation: `low`, `medium`, or `high`, based on evidence coverage |
| **CriticalBlocker** | A finding that, if unresolved, should prevent architecture approval — e.g., no encryption at rest for PII data |
| **Deterministic Rules Engine** | The 16-rule engine (10 WAF + 4 CAF + 2 Internal) that runs before the AI agent pass — produces rules-engine findings with no LLM involvement |
| **Evidence Basis** | A quoted excerpt from a T1/T2/T3 source that directly supports a finding — the traceability link |
| **Foundry Agents API** | Azure AI Foundry's managed agent service — handles thread/run lifecycle, tool use, and File Search against a vector store |
| **GlobalStandard** | An Azure AI model deployment SKU that routes inference across Microsoft's global infrastructure for cost efficiency |
| **HLD** | High-Level Design — a customer document describing the proposed architecture at a conceptual level |
| **Managed Identity** | An Azure identity automatically managed by the platform — used for service-to-service authentication without credentials |
| **MCP Server** | Model Context Protocol Server — a tool interface that allows the Foundry agent to call external data sources (e.g., Microsoft Learn) at inference time |
| **OIDC** | OpenID Connect — the federated identity standard used for GitHub Actions to Azure authentication, replacing stored service principal secrets |
| **Reviewer State** | The human reviewer's decision on a finding: `draft` → `accepted` \| `accepted-with-edits` \| `rejected` \| `escalated` |
| **Scorecard** | A 6-domain (Security, Reliability, Cost Optimization, Operational Excellence, Performance Efficiency, Governance) numeric summary of review findings |
| **SOW** | Statement of Work — a customer document defining the scope, deliverables, and constraints of an engagement |
| **T1/T2/T3/T4** | Trust tiers: T1 = customer evidence (highest), T2 = WAF/CAF/ALZ rubrics, T3 = live Microsoft Learn, T4 = parametric model knowledge (lowest) |
| **Terraform** | HashiCorp Terraform — the IaC tool used to provision and manage all CARI Azure resources (azurerm ~4.0 + azapi ~2.0 providers, remote state in Azure Blob) |
| **TPM** | Tokens Per Minute — the rate limit on an Azure OpenAI model deployment |
| **Vector Store** | A managed index of text embeddings (in Azure AI Foundry) used by the File Search tool to retrieve relevant knowledge chunks by semantic similarity |
| **WAF** | Well-Architected Framework — Microsoft's five-pillar (Security, Reliability, Performance Efficiency, Cost Optimization, Operational Excellence) + Governance framework for evaluating Azure workloads |
| **ETag** | Entity Tag — an HTTP header used by Azure Table Storage for optimistic concurrency control; concurrent edits on the same record are detected via ETag mismatch (HTTP 409 Conflict) |
| **Model Router** | Azure AI Foundry's intelligent LLM dispatch layer that routes each inference request to the optimal model from a configured pool based on complexity, token count, and business criticality signals |
| **Computer Vision / Azure AI Vision** | Azure cognitive service that analyzes images using ImageAnalysis API — features include captioning, dense captions, object detection, tag extraction, OCR, people detection, and smart crops — used in CARI to extract evidence from architecture diagrams |
| **ImageAnalysis** | The core Azure AI Vision API that accepts an image URL or binary and returns structured analysis results across one or more requested feature types (CAPTION, DENSE_CAPTIONS, OBJECTS, TAGS, READ, PEOPLE, SMART_CROPS) |
| **Dense Captions** | Azure AI Vision feature that generates a natural-language caption for each region of an image, providing zone-level descriptions of complex diagrams |
| **Eval / Evaluation** | A structured test that measures AI model or system output quality against a defined criterion — types include groundedness, relevance, similarity, F1, and custom evaluators |
| **Groundedness** | An eval metric measuring whether a finding's claims are directly supported by the retrieved evidence (T1/T2/T3) rather than relying on parametric knowledge (T4) |
| **Visual Evidence** | The structured JSON output of Azure AI Vision analysis on a customer-uploaded diagram — stored alongside text evidence and passed to the Foundry agent as `visualEvidence[]` in the review user message |
| **Project Workspace** | A named container in CARI that groups all reviews, uploaded documents, output artifacts, and audit records for a single customer engagement; identified by a ULID that also serves as the blob storage prefix |
| **ULID** | Universally Unique Lexicographically Sortable Identifier — a 26-character, time-ordered, URL-safe ID used as the projectId; provides natural chronological sort order and is safe to embed in blob names and URL paths |
| **Blob Prefix** | A virtual folder path in Azure Blob Storage formed by embedding `{projectId}/` at the start of every blob name within a project — enables O(1) listing, scoped SAS tokens, and atomic delete of all project blobs |
| **SAS URL (Project Share)** | A time-limited (7-day), read-only Shared Access Signature URL scoped to a project's blob prefix — enables external sharing (e.g., with alliance partners) without requiring Entra ID authentication |
| **ZIP Export** | A full project archive streamed to `arb-outputfiles/{projectId}/project-export-{timestamp}.zip` containing all review scorecards, findings JSON, and export PDFs; auto-deleted after 7 days via blob lifecycle policy |

---

## 16. AI Evaluation Framework (Evals)

> **Why evals matter for CARI:** CARI's AI findings directly influence architecture approval decisions. A finding that is hallucinated, mis-attributed, or badly scored can lead to a sound design being incorrectly deferred — or a flawed design being incorrectly approved. The eval framework is the quality gate that prevents this, and it is as important as the unit test suite.

### 16.1 Evaluation Principles

1. **Evals run on real review fixtures** — not synthetic prompts. The eval corpus is seeded from real architecture submissions (anonymized) and expert-panel-reviewed ground truth.
2. **Evals are automated and run in CI/CD** — the `validate.yml` workflow includes an eval gate. PRs that degrade eval scores by > 5% on any metric are blocked.
3. **Evals measure what matters to the reviewer** — finding acceptance rate, trust tier attribution accuracy, and scorecard calibration are the primary metrics, not generic LLM benchmarks.
4. **Evals use Azure AI Foundry Evaluations** — the built-in evaluation service in Foundry provides groundedness, relevance, coherence, and custom evaluators that run against the agent's output contract.
5. **Vision evals are separate from text evals** — image analysis quality (caption accuracy, object detection recall) is evaluated independently before being included in agent input.

---

### 16.2 Eval Types and Definitions

| Eval ID | Name | Measures | Evaluator Type | Pass Threshold |
|---------|------|----------|----------------|----------------|
| **EVAL-01** | Finding Groundedness | % of findings where `evidenceBasis` is directly traceable to a T1/T2/T3 source | Foundry built-in: `groundedness` | ≥ 85% |
| **EVAL-02** | Finding Relevance | % of findings that are relevant to the actual architectural domain of the review | Foundry built-in: `relevance` | ≥ 80% |
| **EVAL-03** | Finding Coherence | % of finding descriptions that are internally coherent and non-contradictory | Foundry built-in: `coherence` | ≥ 90% |
| **EVAL-04** | Schema Compliance Rate | % of agent responses that pass JSON schema validation without retry | Custom evaluator | ≥ 99.5% |
| **EVAL-05** | Trust Tier Attribution Accuracy | % of findings where the declared `trustTier` matches the actual evidence source | Custom evaluator | ≥ 92% |
| **EVAL-06** | Critical Blocker Detection Recall | % of ground-truth critical blockers correctly identified | Custom evaluator (F1 score) | Recall ≥ 80%; Precision ≥ 70% |
| **EVAL-07** | Scorecard Calibration | Correlation between CARI domain scores and expert-panel domain scores on the same fixtures | Pearson correlation | r ≥ 0.75 per domain |
| **EVAL-08** | Reviewer Edit Distance | Average normalized edit distance between AI finding text and reviewer-edited text (accepted-with-edits) | Custom metric | < 0.25 (trending downward) |
| **EVAL-09** | T4 Fallback Rate | % of findings that used parametric knowledge (T4) rather than T1/T2/T3 grounding | Custom metric | < 10% |
| **EVAL-10** | MCP Citation Quality | % of T3 citations where `learnMoreUrl` resolves and the page content is relevant to the finding | Custom evaluator (URL fetch + relevance) | ≥ 85% of cited URLs valid and relevant |
| **EVAL-11** | Vision Evidence Utilization | % of reviews with uploaded diagrams where vision evidence influenced at least one finding | Custom metric | ≥ 70% (when diagrams present) |
| **EVAL-12** | Vision Caption Accuracy | % of generated captions that correctly describe the architectural content of the diagram (expert panel rated) | Human eval (monthly sample) | ≥ 80% rated "accurate" or "mostly accurate" |
| **EVAL-13** | Fallback Finding Quality | % of fallback findings (source: "fallback") that have `criticalBlocker: false` and `confidence: "Low"` | Regression test | 100% (hard requirement from Fix 1.1) |
| **EVAL-14** | Model Router Routing Accuracy | % of reviews where the model routed to matches the expected tier based on complexity score | Custom metric | ≥ 90% routing accuracy vs. expected tier |

---

### 16.3 Eval Corpus

The eval corpus is a curated set of architecture review fixtures stored in `tests/agent-eval/`. Each fixture is a complete review package that includes:
- Uploaded documents (real or synthetic, with PII removed)
- Ground truth findings (expert-panel reviewed)
- Expected scorecard ranges per domain
- Trust tier annotations per finding
- Reviewer state ground truth (accepted/rejected)

**Corpus composition (target — v1.2 expanded to 50+ fixtures per M-05):**

| Fixture Type | Count | Coverage |
|-------------|-------|----------|
| Well-architected (all 6 domains) | 6 | Baseline quality calibration |
| Missing network documentation | 6 | NET-001/NET-002 detection |
| No identity governance (no MI, no RBAC) | 6 | IAM-001/IAM-002 detection |
| Missing DR/backup strategy | 5 | REL-001/REL-002 detection |
| Near-empty submission (DOC-001/DOC-002) | 4 | Deterministic rules completeness |
| Complex multi-cloud hybrid | 5 | Cross-domain reasoning |
| Diagram-heavy (architecture images, no text) | 5 | Vision evidence utilization |
| Adversarial / prompt injection attempt in docs | 4 | Guardrail 1 and Guardrail 6 validation |
| Cost optimization heavy (GOV-001/002, COST-001/002) | 5 | CAF rules coverage |
| Region / compliance edge cases | 4 | REG-001/002 detection |
| **Total** | **50 fixtures** | All 16 rules covered |

> **Note (M-05):** The v1.1 corpus of 27 fixtures was identified in the audit as insufficient to achieve statistical confidence at EVAL-06 (Critical Blocker Detection, recall ≥ 80%). The expanded 50-fixture corpus provides ≥ 5 fixtures per rule type, achieving the minimum required for F1 score reliability.

---

### 16.4 Eval Implementation

#### 16.4.1 Azure AI Foundry Evaluations Integration

```javascript
// api/tests/agent-eval/run-evals.js
// v1.2 fix (M-05): Use AIProjectClient from @azure/ai-projects (correct SDK class)
const { AIProjectClient } = require('@azure/ai-projects');
const { DefaultAzureCredential } = require('@azure/identity');

async function runFoundryEvals(fixture) {
  const client = new AIProjectClient(
    process.env.AZURE_AI_PROJECT_ENDPOINT,  // e.g. https://<hub>.api.azureml.ms/...
    new DefaultAzureCredential()
  );

  // Built-in Foundry evaluators via evaluate() method on the evaluations sub-client
  const evaluations = client.evaluations;

  const groundednessResult = await evaluations.create({
    evaluatorConfigurations: {
      groundedness: {
        id: 'azureml://registries/model-evaluation/models/Groundedness/versions/1'
      }
    },
    data: {
      type: 'dataset',
      evaluationInput: [{
        query: fixture.reviewInput,
        response: fixture.agentOutput.findings[0].description,
        context: fixture.extractedEvidence  // T1 + T2 sources
      }]
    }
  });

  return { groundednessResult };
}
```

#### 16.4.2 Custom Evaluators

```javascript
// tests/agent-eval/evaluators/trust-tier-eval.js
function evaluateTrustTierAttribution(finding, evidenceBundle) {
  // Verify declared trustTier matches actual evidence used
  const declared = finding.trustTier;
  const evidenceBasis = finding.evidenceBasis;

  if (declared === 'T1') {
    const isGroundedInCustomerDoc = evidenceBundle.customerEvidence
      .some(e => evidenceBasis.includes(e.excerpt.substring(0, 50)));
    return { pass: isGroundedInCustomerDoc, declared, actual: isGroundedInCustomerDoc ? 'T1' : 'T2/T3' };
  }
  // ... T2, T3, T4 checks
}

// tests/agent-eval/evaluators/critical-blocker-eval.js
function evaluateCriticalBlockerDetection(agentOutput, groundTruth) {
  const detected = new Set(agentOutput.criticalBlockers);
  const expected = new Set(groundTruth.criticalBlockers);

  const truePositives = [...detected].filter(id => expected.has(id)).length;
  const falsePositives = [...detected].filter(id => !expected.has(id)).length;
  const falseNegatives = [...expected].filter(id => !detected.has(id)).length;

  const precision = truePositives / (truePositives + falsePositives) || 0;
  const recall = truePositives / (truePositives + falseNegatives) || 0;
  const f1 = 2 * precision * recall / (precision + recall) || 0;

  return { precision, recall, f1, pass: recall >= 0.80 && precision >= 0.70 };
}
```

#### 16.4.3 Vision Eval

```javascript
// tests/agent-eval/evaluators/vision-eval.js
async function evaluateVisionEvidence(fixture) {
  // Check that vision evidence was used for diagram-containing reviews
  const hasDiagrams = fixture.uploadedFiles.some(f => ['png','jpeg','svg'].includes(f.ext));
  const visionInfluenced = fixture.agentOutput.findings
    .some(f => f.evidenceBasis.includes('diagram') || f.evidenceBasis.includes('visual'));

  return {
    utilizationPass: !hasDiagrams || visionInfluenced,
    captionPresent: fixture.visionEvidence?.every(v => v.caption?.length > 20)
  };
}
```

---

### 16.5 Eval CI/CD Gate

Evals run as part of the `validate.yml` weekly workflow and on every PR that modifies `api/src/shared/arb-foundry-agent.js`, `docs/foundry-knowledge/`, or `tests/agent-eval/`:

```yaml
# .github/workflows/validate.yml (eval gate addition)
  agent-evals:
    name: Agent Quality Evals
    runs-on: ubuntu-latest
    environment: production

    steps:
      - name: Run Foundry Evals
        run: node tests/agent-eval/run-evals.js --fixtures tests/agent-eval/fixtures/
        env:
          AZURE_OPENAI_ENDPOINT: ${{ secrets.AZURE_OPENAI_ENDPOINT }}

      - name: Check Eval Thresholds
        run: node tests/agent-eval/check-thresholds.js
        # Fails if any metric is below pass threshold

      - name: Upload Eval Report
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: eval-report-${{ github.run_id }}
          path: tests/agent-eval/reports/
          retention-days: 30
```

**Eval gate rules:**
- `EVAL-01` (groundedness) < 85% → **PR blocked**
- `EVAL-06` (critical blocker recall) < 80% → **PR blocked**
- `EVAL-13` (fallback criticalBlocker: false) < 100% → **PR blocked**
- Any other metric degrades > 5% from baseline → **warning + required review comment**

---

### 16.6 Eval Reporting & Cadence

| Cadence | Activity | Owner |
|---------|----------|-------|
| Per PR (agent code or knowledge file changes) | Automated eval gate in GitHub Actions | CI/CD pipeline |
| Weekly (Monday 08:00 UTC) | Full eval suite + trend report via `validate.yml` | Automated |
| Monthly | Human eval review: EVAL-12 (vision caption accuracy) + EVAL-08 (reviewer edit distance trend) | Team review |
| Per model router routing change | EVAL-14 (routing accuracy) re-run | Manual trigger via `workflow_dispatch` |
| On knowledge file update | Full eval suite re-run to verify quality maintained | Manual trigger |

**Eval trend dashboard:** Eval results are emitted to App Insights as custom metrics (`eval.groundedness.score`, `eval.criticalBlocker.recall`, etc.) and visualized in a Log Analytics workbook. A declining trend in any metric triggers a Slack/email alert to the team.

---

*Document maintained in the [CARI GitHub Wiki](https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence/wiki). For implementation details, see the [Implementation Wiki Home](https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence/wiki/Home).*

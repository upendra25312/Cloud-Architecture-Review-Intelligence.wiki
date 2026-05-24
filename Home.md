# Cloud Architecture Review Intelligence (CARI)

> Enterprise-grade AI-powered architecture review platform for Azure and hybrid cloud environments.

**Live Platform:** [https://thankful-pond-04383960f.7.azurestaticapps.net/arb](https://thankful-pond-04383960f.7.azurestaticapps.net/arb)

---

## What is CARI?

**CARI is an enterprise-grade, AI-powered Architecture Review Board (ARB) platform built natively on Azure.** It digitises, automates, and governs the process that large organisations use to evaluate whether proposed cloud architectures meet technical, security, and business standards before they are approved and built.

In plain English: when a team at an enterprise wants to build something on Azure, they normally submit architecture documents to a review board — a slow, manual, and inconsistent process. CARI replaces much of that manual work with an intelligent, structured digital workflow backed by AI reasoning, deterministic governance rules, and full evidence traceability.

---

## The Business Problem CARI Solves

| Pain Point | CARI's Answer |
|---|---|
| Architecture reviews take **weeks** of manual back-and-forth | AI-assisted review reduces cycle time to **days** |
| Different reviewers reach **inconsistent** conclusions | Deterministic rules + scoring produce **consistent** decisions |
| Evidence is **fragmented** across emails, docs, and diagrams | Structured evidence extraction with full **traceability** |
| Review standards are **undocumented** or tribal knowledge | Reusable **governance rubrics** (WAF, CAF, custom rules) |
| No audit trail for **why** a decision was made | Structured findings, scorecards, and decision records |

---

## End-to-End Review Workflow

```
1. SUBMIT    →  Architect uploads evidence (DOCX, PPTX, PDF, XLSX, diagrams)
2. EXTRACT   →  Azure Document Intelligence + Computer Vision extract content at scale
3. AI REVIEW →  Azure AI Foundry Agents analyse evidence against governance rubrics
4. FINDINGS  →  Structured findings generated (severity, domain, owner, recommended action)
5. SCORECARD →  Domain-level scoring with WAF/CAF alignment
6. DECISION  →  ARB records Approved / Conditional / Rejected with rationale
7. EXPORT    →  PowerPoint report pack generated for leadership and audit trail
8. TRACK     →  Actions tracked to closure; findings sync to remediation items
```

```mermaid
flowchart LR
    A[Upload Evidence] --> B[Extract & Analyse]
    B --> C[AI-Assisted Review]
    C --> D[Generate Findings]
    D --> E[Scorecard & Decision]
    E --> F[Export & Track]
```

---

## Who Uses CARI

| Role | What They Do in CARI |
|---|---|
| **Solution Architects** | Submit architecture designs and evidence packages for review |
| **ARB Reviewers** | Work through AI-generated findings, adjust, and record decisions |
| **Project Managers** | Track remediation actions and review progress across projects |
| **Leadership / Directors** | Receive the generated PowerPoint report pack with scorecard and decision |
| **Cloud CoE / Governance Teams** | Maintain review rules, rubrics, and governance standards |

---

## Platform Capabilities

| Capability | Description |
|------------|-------------|
| **AI-Assisted Review** | Azure AI Foundry Agents API for contextual architecture assessment |
| **Document Intelligence** | Automated extraction from PDF, DOCX, PPTX, XLSX with visual evidence analysis |
| **Durable Workflows** | Azure Durable Functions for reliable, scalable workflow orchestration |
| **Governance Validation** | Deterministic rules aligned with WAF, CAF, and custom rubrics |
| **Evidence Traceability** | Citation-based findings with `evidenceId` and `visualEvidenceId` tracking |
| **Finding-Action Sync** | Automatic status, owner, and due-date propagation to linked actions |
| **PowerPoint Export** | Branded report pack generated for leadership review and audit |
| **Projects View** | Cross-review governance dashboard for portfolio-level oversight |

---

## What's New — May 2026

### Azure Durable Functions Migration ✅

The platform now leverages **Azure Durable Functions** for enterprise-grade workflow orchestration:

| Feature | Description | Status |
|---------|-------------|--------|
| **Agent Review Orchestrator** | Reliable AI review execution with automatic retry and state persistence | ✅ Deployed |
| **Extraction Fan-Out Orchestrator** | Parallel document processing with configurable concurrency | ✅ Deployed |
| **Feature Flag Control** | Gradual rollout with instant rollback via `DURABLE_FUNCTIONS_ENABLED` | ✅ Active |
| **Enhanced Observability** | Structured logging, custom metrics, Azure Monitor alerts | ✅ Active |
| **Rollback Runbook** | Documented procedures for operational incidents | ✅ Available |

**Orchestration Architecture:**

```mermaid
flowchart LR
    subgraph "Agent Review Workflow"
        A1[Load Review Data] --> A2[Check DI Quota]
        A2 --> A3[Run Search]
        A3 --> A4[Run Rules]
        A4 --> A5[Run Agent]
        A5 --> A6[Persist Results]
        A6 --> A7[Sync Outputs]
        A7 --> A8[Write Status]
    end
```

```mermaid
flowchart LR
    subgraph "Extraction Fan-Out Workflow"
        E1[Load Files] --> E2[Fan-Out Extract]
        E2 --> E3[File 1]
        E2 --> E4[File 2]
        E2 --> E5[File N]
        E3 --> E6[Persist Results]
        E4 --> E6
        E5 --> E6
    end
```

### Finding-Action Synchronization ✅

Automatic synchronisation between findings and remediation actions eliminates manual dual-updates:

| Sync Rule | Behaviour |
|-----------|----------|
| **Status** | Always syncs (Open→Open, Closed→Closed) |
| **Owner** | Syncs if action owner is null, matches finding owner, or was inherited from suggestedOwner |
| **Due Date** | Syncs if action dueDate is null, matches finding dueDate, or was inherited from suggestedDueDate |
| **Critical Blocker** | `criticalBlocker: true` → `reviewerVerificationRequired: true` |
| **Reviewer Note** | Appends to action `closureNotes` when status is set to Closed |

### Enhanced Error Handling ✅

- Graceful 401 authentication handling with user-friendly login prompts
- Improved error messages throughout the review workflow
- Better edge case handling in the review library

---

## Architecture Overview

### Deployed Azure Services

| Category | Services |
|----------|----------|
| **Frontend** | `swa-arb-review-prod` (Azure Static Web Apps) |
| **API & Compute** | `func-arb-review-api-flex` (Azure Functions Flex Consumption + Durable Functions) |
| **AI Platform** | Azure AI Foundry, Azure AI Hub, Azure AI Projects |
| **Document Processing** | Azure Document Intelligence, Azure Computer Vision |
| **Office Rendering** | Azure Container Apps (Office-native diagram renderer) |
| **Search & Knowledge** | Azure AI Search (vector + keyword retrieval) |
| **Storage & State** | Azure Blob Storage, Azure Table Storage |
| **Security** | Azure Key Vault, Managed Identity (zero secrets in code) |
| **Observability** | Application Insights, Log Analytics, Azure Monitor Alerts |

### High-Level Architecture Diagram

```mermaid
flowchart TB
    subgraph Experience["Experience Layer"]
        User[Reviewer / Architect]
        SWA[Azure Static Web App\nNext.js Frontend]
    end

    subgraph Orchestration["Workflow Orchestration"]
        FUNC[Azure Functions API]
        DURABLE[Durable Functions\nAgent Review & Extraction]
    end

    subgraph AI["AI & Knowledge Layer"]
        FOUNDRY[Azure AI Foundry\nAgents API]
        SEARCH[Azure AI Search]
        DOCINT[Document Intelligence]
        VISION[Computer Vision]
    end

    subgraph Platform["Platform Layer"]
        STORAGE[Azure Storage]
        KV[Key Vault]
        APPI[Application Insights]
    end

    User --> SWA --> FUNC
    FUNC --> DURABLE
    DURABLE --> FOUNDRY
    DURABLE --> SEARCH
    FUNC --> DOCINT
    FUNC --> VISION
    FUNC --> STORAGE
    FUNC --> KV
    FUNC --> APPI
```

### Technology Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | Next.js 16, React 19, TypeScript |
| **Backend** | Azure Functions v4, Node.js 20+, Azure Durable Functions |
| **AI Services** | Azure AI Foundry, Azure AI Search, Document Intelligence, Computer Vision |
| **Infrastructure** | Terraform, Azure Container Apps, Azure Container Registry |
| **Testing** | Vitest, Playwright, Node.js native test runner |
| **CI/CD** | GitHub Actions with OIDC authentication |

### Cost Model

| Component | Monthly Cost |
|-----------|--------------|
| Azure Functions (Flex Consumption) | ~$0–5 |
| Azure AI Foundry (model-router) | ~$4–15 |
| Document Intelligence (F0) | Free (500 pages) |
| AI Search (Free tier) | Free |
| Storage (LRS) | ~$1–3 |
| Container Apps (scale-to-zero) | ~$0–2 |
| **Total** | **< $60/month** |

---

## Frontend Routes

| Route | Feature |
|---|---|
| `/arb` | Review dashboard — list all reviews |
| `/arb/[reviewId]` | Individual review workspace |
| `/arb/[reviewId]/evidence` | Upload and manage evidence files |
| `/arb/[reviewId]/findings` | View/manage AI-generated findings |
| `/arb/[reviewId]/scorecard` | Domain scoring breakdown |
| `/arb/[reviewId]/decision` | Record ARB decision with rationale |
| `/arb/[reviewId]/requirements` | Requirements traceability |
| `/arb/projects` | Project-level view across multiple reviews |
| `/decision-center` | Cross-review governance dashboard |
| `/explorer` | Architecture knowledge explorer |

---

## Implementation Guide

### Prerequisites

- [ ] Azure subscription with Owner access
- [ ] Azure CLI 2.60+ installed and authenticated
- [ ] Terraform 1.8.0+ installed
- [ ] GitHub CLI (`gh`) authenticated
- [ ] Node.js 20.x installed

### Implementation Steps

| Step | Title | Time Estimate |
|------|-------|---------------|
| [Step 1](Step-1-Infrastructure-Provisioning) | Provision Infrastructure (Terraform) | 2–3 hours |
| [Step 2](Step-2-GitHub-Actions-Setup) | Configure GitHub Actions OIDC | 30 minutes |
| [Step 3](Step-3-Code-Migration) | Code Migration (Agents API + Managed Identity) | 1–2 days |
| [Step 4](Step-4-Foundry-Agent-Setup) | Create Foundry Agent & Knowledge Files | 1 hour |
| [Step 5](Step-5-Deploy-and-Validate) | Deploy & Validate | 1 day |
| [AZD Plan](AZD-Up-Down-Deployment-Plan) | Target `azd up` / `azd down` deployment path | Implementation plan |

### Single-Command Deployment Target

CARI is being prepared for a cloud-engineer-friendly Azure Developer CLI deployment path:

```bash
azd up      # provision + deploy full environment
azd down --purge   # tear down non-production environment
```

See [CARI AZD Up / Down Deployment Plan](AZD-Up-Down-Deployment-Plan) for the full engineer runbook.

### Quick Start (Local Development)

```bash
# Clone repository
git clone https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence.git
cd Cloud-Architecture-Review-Intelligence

# Install dependencies
cd api && npm install
cd ../frontend && npm install

# Run tests
cd ../api && npm test

# Start development
cd ../frontend && npm run dev   # frontend on :3000
cd ../api && func start         # API on :7071
```

---

## Operational Documentation

### Durable Functions Operations

| Document | Purpose |
|----------|---------|
| [Rollback Runbook](https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence/blob/main/docs/durable-functions-rollback-runbook.md) | Emergency rollback procedures |
| [Feature Flag Guide](#feature-flag-control) | Enable/disable Durable Functions |
| [Monitoring Dashboard](#observability) | Azure Monitor alerts and metrics |

### Feature Flag Control

```bash
# Disable Durable Functions (instant rollback)
az functionapp config appsettings set \
  --name func-arb-review-api-flex \
  --resource-group rg-arb-review-prod \
  --settings DURABLE_FUNCTIONS_ENABLED=false

# Enable Durable Functions
az functionapp config appsettings set \
  --name func-arb-review-api-flex \
  --resource-group rg-arb-review-prod \
  --settings DURABLE_FUNCTIONS_ENABLED=true
```

### Observability

| Alert | Condition | Action |
|-------|-----------|--------|
| `alert-durable-orchestration-failures` | Orchestration failure rate > 5% | Email notification |
| `alert-agent-latency-prod` | Agent response time > threshold | Email notification |
| `alert-error-rate-prod` | Error rate > threshold | Email notification |

---

## Access Control

### User Roles

| Role | Access | Assignment |
|------|--------|------------|
| `pilot` | Basic review access | SWA Role Management invitation |
| `reviewer` | ARB board member access | SWA Role Management invitation |
| `admin` | Full administrative access | SWA Role Management invitation |

### Role Assignment

1. Azure Portal → Static Web Apps → `swa-arb-review-prod` → **Role Management**
2. Click **Invite** → Enter email → Select role → Set expiry
3. User clicks invitation link → Authenticated and role-assigned

---

## Repository Structure

```
Cloud-Architecture-Review-Intelligence/
├── api/
│   └── src/
│       ├── durable/              # Durable Functions orchestrators & activities
│       ├── functions/            # HTTP-triggered functions
│       └── shared/               # Shared services and utilities
├── docs/                         # Architecture and implementation docs
├── frontend/                     # Next.js application
│   └── app/
│       ├── arb/                  # Review workflow routes
│       ├── decision-center/      # Governance dashboard
│       └── explorer/             # Knowledge explorer
├── infrastructure/
│   └── terraform/
│       ├── functions.tf          # Durable Functions config
│       └── monitoring.tf         # Alerts and metrics
└── services/
    └── office-renderer/          # Office-native diagram rendering service
```

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [README](https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence/blob/main/README.md) | Repository overview |
| [Architecture](https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence/blob/main/ARCHITECTURE.md) | Detailed architecture |
| [Solution Plan](https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence/blob/main/docs/arb-foundry-agents-solution-plan.md) | Architecture decisions and cost model |
| [AZD Deployment Plan](AZD-Up-Down-Deployment-Plan) | Engineer runbook for single-command deployment |
| [PRD](PRD-Cloud-Architecture-Review-Intelligence) | Product requirements document |
| [Visual Evidence](Visual-Evidence-Preprocessor-and-Office-Renderer) | Visual extraction guide |
| [Durable Functions Operations](Durable-Functions-Operations) | Operational runbook |
| [Release Notes May 2026](Release-Notes-May-2026) | Latest release highlights |

---

## Support

- **Issues:** [GitHub Issues](https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence/issues)
- **Discussions:** [GitHub Discussions](https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence/discussions)
- **Pilot Feedback:** Use label `cari-pilot-feedback`

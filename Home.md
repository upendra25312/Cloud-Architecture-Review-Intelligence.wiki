# Cloud Architecture Review Intelligence (CARI) — Implementation Wiki

Welcome to the implementation guide for the **Cloud Architecture Review Intelligence** solution built on Azure AI Foundry Agents API.

---

## Architecture Overview

| Layer | Technology | Notes |
|-------|-----------|-------|
| Frontend | Next.js → Azure Static Web Apps (Free) | Same UI/UX as existing site |
| API | 22 Azure Functions on Consumption Y1 | Zero fixed cost |
| AI Review | Azure AI Foundry Agents API (gpt-4.1-mini) | ~$4–15/month at typical load |
| Document Extraction | Azure Document Intelligence F0 | Free 500 pages/month |
| Diagram Analysis | Azure AI Vision S1 + multimodal visual review | Free 5,000 Vision transactions/month; model usage varies by volume |
| Office Renderer | Azure Container Apps Consumption + ACR Basic | Scale-to-zero renderer for DOCX/PPTX/XLSX native shapes |
| Knowledge Search | Azure AI Search (Free) | Silent fallback semantic → simple |
| Storage | Azure Blob + Table Storage (LRS) | Job tracking, file storage |
| Auth | Managed Identity everywhere | Zero API keys in code |
| IaC | Terraform 1.8 (azurerm + azapi) | Remote state in Azure Blob |
| CI/CD | GitHub Actions with OIDC | No stored client secrets |

**Budget hard cap: $60 USD/month**
**Deployment region: East US 2**

---

## Implementation Steps

Follow these steps **in order**. Each step has a gate check before proceeding.

| Step | Title | Estimated Time |
|------|-------|----------------|
| [Step 1](Step-1-Infrastructure-Provisioning) | Provision Infrastructure (Terraform) | 2–3 hours |
| [Step 2](Step-2-GitHub-Actions-Setup) | Configure GitHub Actions OIDC | 30 minutes |
| [Step 3](Step-3-Code-Migration) | Code Migration (Agents API + Managed Identity) | 1–2 days |
| [Step 4](Step-4-Foundry-Agent-Setup) | Create Foundry Agent & Knowledge Files | 1 hour |
| [Step 5](Step-5-Deploy-and-Validate) | Deploy & Validate (38-item scorecard) | 1 day |
| [Visual Evidence](Visual-Evidence-Preprocessor-and-Office-Renderer) | Visual evidence pre-processor and Office renderer operations | Reference |

---

## Prerequisites

Before starting Step 1, confirm you have:

- [ ] Azure subscription with Owner access
- [ ] Azure CLI 2.60+ installed and logged in
- [ ] Terraform 1.8.0+ installed
- [ ] GitHub CLI (`gh`) authenticated
- [ ] Node.js 20.x installed
- [ ] `az account set --subscription <your-subscription-id>`

---

## Key Repository Structure

```
infrastructure/
  terraform/           ← IaC for all Azure resources (see Step 1)
api/
  src/
    functions/         ← 22 Azure Functions
    shared/
      arb-foundry-agent.js   ← AI review engine (modify in Step 3)
      arb-search.js          ← AI Search client (modify in Step 3)
      arb-review-store.js    ← Document extraction (modify in Step 3)
services/
  office-renderer/     ← LibreOffice/Poppler renderer for Office native-shape fallback
frontend/              ← Next.js app (deploy in Step 5)
docs/
  architecture/
    foundry agent tools and knowledge/  ← Knowledge files for Foundry Agent (Step 4)
.github/
  workflows/           ← CI/CD pipelines (configure in Step 2)
```

---

## Product Requirements Document

[**PRD — Cloud Architecture Review Intelligence v1.2**](PRD-Cloud-Architecture-Review-Intelligence) — Full product requirements: personas, functional requirements, AI agent architecture, Computer Vision, Foundry Model Router, AI Evaluation Framework (Evals), cost model, roadmap, risks. v1.2 incorporates all audit findings: C-01 Vision IaC, C-02 Model Router preview risk, C-03 rule count fix (16 rules), Admin Dashboard, Rate Limiting, auth architecture, PDF export spec, expanded eval corpus.

---

## Current Visual Evidence Implementation

CARI now runs a visual evidence pre-processor before `cari-arb-review-agent`.

Supported visual paths:

- PDF figures from Azure Document Intelligence layout figure extraction
- PDF page-render fallback for full-page or diagram-heavy architecture documents
- Office embedded media from DOCX, PPTX, and XLSX packages
- Office native-shape rendering fallback through the CARI Office Renderer
- Standalone image uploads such as PNG, JPG, JPEG, WEBP, GIF, BMP, TIFF, and SVG

The review model stores text/table evidence in `evidenceFacts[]` and diagram-derived facts in `visualEvidence[]`. Any ARB finding based on a diagram, screenshot, rendered slide, chart, or image must cite a `visualEvidenceId`.

See [Visual Evidence Pre-processor and Office Renderer](Visual-Evidence-Preprocessor-and-Office-Renderer).

---


---

## Pilot Access Model

CARI uses three roles enforced by Azure Static Web Apps custom role invitations — no custom auth code required.

| Role | Who | How to get access |
|------|-----|-------------------|
| `pilot` | Architects, pre-sales, cloud consultants | Invitation email from Azure Portal → SWA Role Management |
| `reviewer` | ARB board members, senior architects | Invitation email from Azure Portal → SWA Role Management |
| `admin` | Solution owner | `CARI-Admin` Entra group membership |
| Developer | Engineering team | GitHub org membership + Azure RBAC Contributor on `Azure-Review-Checklists-RG` |

**Invitation steps (admin only):**
1. Azure Portal → Static Web Apps (`swa-arb-review-prod`) → **Role Management**
2. Click **Invite** → enter email → select `pilot` or `reviewer` → set 90-day expiry
3. User clicks the emailed link → instantly authenticated and role-assigned

Full role matrix, route access, and evolution path to production Entra groups: [PRD Section 9.10](PRD-Cloud-Architecture-Review-Intelligence#910-user-authentication-architecture-v12--m-03)

**Pilot feedback:** Open a [GitHub Discussion](https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence/discussions) with label `cari-pilot-feedback`.


---

## User RBAC and Directory Role Policy

CARI web app users have **no Azure RBAC roles and no Entra ID directory roles**. Access is enforced entirely at the application layer.

**Azure RBAC (subscription level) — all app users:**

| User Type | Subscription RBAC | Reason |
|-----------|-------------------|--------|
| `pilot` (end users) | None | Web app consumers — no Azure resource access needed |
| `reviewer` (ARB board) | None | Sign off findings in UI — no Azure resource access needed |
| `admin` (app admin) | None | CARI app admin ≠ Azure infrastructure admin |
| Developer (engineering) | Contributor on `rg-arb-review-prod` only | Infra visibility, log access, Terraform runs |

**Entra ID directory roles — all app users:**

| User Type | Directory Role | Reason |
|-----------|---------------|--------|
| All app users | None | Cloud-only accounts; no directory management required |
| Subscription owner | User Administrator (existing) | Creates test users and assigns groups — not a test account |

**Where access is actually enforced:**

| User Type | Access Control Layer | Mechanism |
|-----------|---------------------|------------|
| `pilot` | SWA custom role `pilot` | Azure Portal → SWA → Role Management invitation |
| `reviewer` | SWA custom role `reviewer` | Azure Portal → SWA → Role Management invitation |
| `admin` | SWA custom role `admin` | Azure Portal → SWA → Role Management invitation |
| (future) | Entra app roles `ARB.User`, `ARB.Reviewer`, `ARB.Admin` | App registration app roles + group assignment (Phase 3) |

Assigning `Reader`, `Contributor`, or any subscription RBAC role to app users would grant access to storage accounts, Function Apps, Key Vault, and AI services — violating least-privilege. Do not do this.

**Infrastructure admin (subscription owner only):**

| Role | Scope |
|------|-------|
| Owner / Contributor | `rg-arb-review-prod` resource group |
| Key Vault Secrets Officer | `kv-arb-review-prod` |
| User Administrator (Entra) | Tenant (to invite pilot users and manage groups) |

## Related Documents

- [Solution Plan](https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence/blob/main/docs/arb-foundry-agents-solution-plan.md) — Architecture decisions and cost model
- [Implementation & Test Guide](https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence/blob/main/docs/arb-implementation-test-validation-guide.md) — Full 38-item test scorecard
- [Terraform Infrastructure](https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence/tree/main/infrastructure/terraform) — IaC source code
- [Visual Evidence Pre-processor and Office Renderer](Visual-Evidence-Preprocessor-and-Office-Renderer) — Current visual extraction, renderer, and deployment runbook
- [PRD Audit Report v1.1](PRD-Audit-Report) — Expert team audit: 3 Critical findings, 8 Major findings, Pass with Conditions verdict

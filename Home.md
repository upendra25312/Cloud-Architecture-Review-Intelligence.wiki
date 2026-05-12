# Cloud Architecture Review Intelligence (CARI)

> Enterprise-grade AI-powered architecture review platform for Azure and hybrid cloud environments.

**Live Platform:** [https://red-coast-0b2d8700f.7.azurestaticapps.net/arb](https://red-coast-0b2d8700f.7.azurestaticapps.net/arb)

---

## Platform Overview

Cloud Architecture Review Intelligence (CARI) is a professional solution accelerator that helps organizations assess cloud architectures with greater speed, consistency, and governance rigor. The platform combines Azure-native services, AI-assisted workflows, and deterministic validation patterns to support architecture review boards, cloud centers of excellence, and enterprise solution architects.

### Key Capabilities

| Capability | Description |
|------------|-------------|
| **AI-Assisted Review** | Azure AI Foundry Agents API for contextual architecture assessment |
| **Document Intelligence** | Automated extraction from PDF, DOCX, PPTX, XLSX with visual evidence analysis |
| **Durable Workflows** | Azure Durable Functions for reliable, scalable workflow orchestration |
| **Governance Validation** | Deterministic rules aligned with WAF, CAF, and custom rubrics |
| **Evidence Traceability** | Citation-based findings with `evidenceId` and `visualEvidenceId` tracking |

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

**Architecture:**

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

Automatic synchronization between findings and remediation actions eliminates manual dual-updates:

| Sync Rule | Behavior |
|-----------|----------|
| **Status** | Always syncs (Open→Open, Closed→Closed) |
| **Owner** | Syncs if action owner is null, matches finding owner, or was inherited from suggestedOwner |
| **Due Date** | Syncs if action dueDate is null, matches finding dueDate, or was inherited from suggestedDueDate |
| **Critical Blocker** | `criticalBlocker: true` → `reviewerVerificationRequired: true` |
| **Reviewer Note** | Appends to action `closureNotes` when status is set to Closed |

**API Response Enhancement:**

```json
{
  "finding": { ... },
  "linkedAction": { ... },
  "actionSynced": true
}
```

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
| **API & Compute** | `func-arb-review-api` (Azure Functions + Durable Functions) |
| **AI Platform** | `ai-arb-review-prod`, `hub-arb-review-prod`, `proj-arb-review-prod` |
| **Document Processing** | `di-arb-review-prod`, `vision-arb-review-prod` |
| **Office Rendering** | `ca-cari-office-renderer-prod` (Azure Container Apps) |
| **Search** | `srch-arb-review-prod` (Azure AI Search) |
| **Storage** | `starbrevprod01` (Blob + Table Storage) |
| **Security** | `kv-arb-review-prod` (Key Vault + Managed Identity) |
| **Observability** | `appi-arb-review-prod`, `law-arb-review-prod`, Azure Monitor Alerts |

### Cost Model

| Component | Monthly Cost |
|-----------|--------------|
| Azure Functions (Consumption) | ~$0-5 |
| Azure AI Foundry (gpt-4.1-mini) | ~$4-15 |
| Document Intelligence (F0) | Free (500 pages) |
| AI Search (Free tier) | Free |
| Storage (LRS) | ~$1-3 |
| Container Apps (scale-to-zero) | ~$0-2 |
| **Total** | **< $60/month** |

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
| [Step 1](Step-1-Infrastructure-Provisioning) | Provision Infrastructure (Terraform) | 2-3 hours |
| [Step 2](Step-2-GitHub-Actions-Setup) | Configure GitHub Actions OIDC | 30 minutes |
| [Step 3](Step-3-Code-Migration) | Code Migration (Agents API + Managed Identity) | 1-2 days |
| [Step 4](Step-4-Foundry-Agent-Setup) | Create Foundry Agent & Knowledge Files | 1 hour |
| [Step 5](Step-5-Deploy-and-Validate) | Deploy & Validate | 1 day |
| [AZD Plan](AZD-Up-Down-Deployment-Plan) | Target `azd up` / `azd down` deployment path | Implementation plan |

### Single-Command Deployment Target

CARI is being prepared for a cloud-engineer-friendly Azure Developer CLI deployment path:

```bash
azd up
```

and non-production teardown path:

```bash
azd down --purge
```

The AZD plan covers prerequisites, Terraform changes, `azure.yaml`, deployment hooks, app setting synchronization, Foundry agent setup, validation gates, and teardown guidance.

See [CARI AZD Up / Down Deployment Plan](AZD-Up-Down-Deployment-Plan).

### Quick Start

```bash
# Clone repository
git clone https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence.git
cd Cloud-Architecture-Review-Intelligence

# Install dependencies
cd api && npm install
cd ../frontend && npm install

# Run tests
cd ../api && npm test  # 47 tests

# Start development
cd ../frontend && npm run dev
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
  --name func-arb-review-api \
  --resource-group rg-arb-review-prod \
  --settings DURABLE_FUNCTIONS_ENABLED=false

# Enable Durable Functions
az functionapp config appsettings set \
  --name func-arb-review-api \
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
│       ├── durable/              # Durable Functions
│       │   ├── activities/       # Activity functions
│       │   ├── orchestratorAgentReview.js
│       │   ├── orchestratorExtraction.js
│       │   └── shared/           # Feature flags, instance IDs
│       ├── functions/            # HTTP-triggered functions
│       └── shared/               # Shared services
├── docs/
│   ├── durable-functions-rollback-runbook.md
│   ├── FINDING-ACTION-SYNC-DESIGN.md
│   └── arb-foundry-agents-solution-plan.md
├── frontend/                     # Next.js application
├── infrastructure/
│   └── terraform/
│       ├── functions.tf          # Durable Functions config
│       └── monitoring.tf         # Alerts and metrics
└── services/
    └── office-renderer/          # Office document rendering
```

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [README](https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence/blob/main/README.md) | Repository overview |
| [Architecture](https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence/blob/main/ARCHITECTURE.md) | Detailed architecture |
| [Solution Plan](https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence/blob/main/docs/arb-foundry-agents-solution-plan.md) | Architecture decisions |
| [AZD Up / Down Deployment Plan](AZD-Up-Down-Deployment-Plan) | Engineer runbook for target single-command deployment |
| [PRD](PRD-Cloud-Architecture-Review-Intelligence) | Product requirements |
| [Visual Evidence](Visual-Evidence-Preprocessor-and-Office-Renderer) | Visual extraction guide |

---

## Support

- **Issues:** [GitHub Issues](https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence/issues)
- **Discussions:** [GitHub Discussions](https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence/discussions)
- **Pilot Feedback:** Use label `cari-pilot-feedback`

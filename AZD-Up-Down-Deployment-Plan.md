# CARI AZD Up / Down Deployment Plan

This page describes the target plan for deploying Cloud Architecture Review Intelligence (CARI) with one Azure Developer CLI command:

```powershell
azd up
```

and destroying a non-production environment with:

```powershell
azd down --purge
```

The plan is written so a cloud engineer can follow the prerequisites, implementation tasks, validation gates, and teardown process.

## Current State

CARI currently uses Terraform and GitHub Actions:

| Area | Current State |
|---|---|
| Infrastructure | Terraform under `infrastructure/terraform` |
| API deployment | GitHub Actions deploys Azure Functions |
| Frontend deployment | GitHub Actions deploys Next.js output to Azure Static Web Apps |
| Office renderer deployment | GitHub Actions builds image, pushes to ACR, updates Azure Container Apps |
| `azd` deployment | Not yet implemented |

The repository does not yet have a root `azure.yaml`, and the Terraform backend is currently tied to an existing remote state account. That must be adjusted for a clean one-command `azd up` path.

## Recommended Deployment Strategy

Use both deployment paths during transition:

| Use Case | Deployment Path |
|---|---|
| Production/live site | GitHub Actions |
| Developer environment | `azd up` |
| Demo environment | `azd up` |
| Training/onboarding | `azd up` |
| Clean teardown testing | `azd down --purge` |

Do not run `azd down` against the production environment unless that environment was intentionally created for teardown testing.

## Target Azure Services

The `azd up` flow must provision and configure:

| Layer | Azure Services |
|---|---|
| Web | Azure Static Web Apps |
| API | Azure Functions, Azure Durable Functions |
| Rendering | Azure Container Apps, Azure Container Registry |
| Storage | Azure Blob Storage, Azure Table Storage, Azure Queue Storage |
| AI | Azure AI Services, model-router deployment, embedding deployment |
| Document processing | Azure Document Intelligence |
| Vision | Azure AI Vision / Computer Vision |
| Search | Azure AI Search |
| Agent platform | Azure AI Foundry hub and project |
| Secrets | Azure Key Vault |
| Monitoring | Log Analytics, Application Insights |
| Security | Managed identities and Azure RBAC |

## Engineer Prerequisites

Install:

```powershell
winget install Microsoft.AzureCLI
winget install Microsoft.Azd
winget install Hashicorp.Terraform
winget install OpenJS.NodeJS.LTS
winget install Docker.DockerDesktop
```

Required Azure roles:

| Scope | Role |
|---|---|
| Subscription or target resource group | Contributor |
| Subscription or target resource group | User Access Administrator |
| Azure AI resources | Cognitive Services Contributor if required by tenant policy |
| Azure AI Foundry / ML workspace | Azure AI Developer or equivalent if manual agent setup is needed |

## Target User Experience

```powershell
git clone https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence.git
cd Cloud-Architecture-Review-Intelligence

azd auth login
az login

azd env new cari-dev
azd env set AZURE_SUBSCRIPTION_ID "87cf2b93-5e52-4533-9e6b-7182cd7dbde6"
azd env set AZURE_LOCATION "eastus2"
azd env set CARI_ENV "dev"
azd env set CARI_PREFIX "cari-arb"
azd env set CARI_PREFIX_SHORT "cariarb"
azd env set CARI_ALERT_EMAIL "cloud-ops@example.com"
azd env set CARI_BUDGET_AMOUNT "60"
azd env set CARI_USE_DURABLE_ORCHESTRATION "ON"

azd up
```

Expected result:

- Resource group is created.
- Terraform provisions Azure resources.
- API is deployed to Azure Functions.
- Frontend is deployed to Azure Static Web Apps.
- Office renderer image is built, pushed, and deployed to Azure Container Apps.
- Function App settings are configured from provisioned outputs.
- Foundry agent configuration is validated.
- Final URLs are printed.
- Smoke tests pass.

## Required Repository Changes

### 1. Add `azure.yaml`

Create a root `azure.yaml`:

```yaml
name: cari-arb-review

metadata:
  template: cari-arb-review@0.1.0

infra:
  provider: terraform
  path: infrastructure/terraform

hooks:
  preprovision:
    shell: pwsh
    run: ./scripts/azd/preprovision.ps1

  postprovision:
    shell: pwsh
    run: ./scripts/azd/postprovision.ps1

  predeploy:
    shell: pwsh
    run: ./scripts/azd/predeploy.ps1

  postdeploy:
    shell: pwsh
    run: ./scripts/azd/postdeploy.ps1
```

### 2. Make Terraform AZD-Compatible

Current Terraform uses a fixed backend:

```hcl
backend "azurerm" {
  resource_group_name  = "rg-tf-state"
  storage_account_name = "starbrevtfstate"
  container_name       = "tfstate"
  key                  = "arb-review-prod.terraform.tfstate"
}
```

For simple `azd up` onboarding, use local/default Terraform state for dev/demo AZD environments. Keep the remote backend only for the GitHub Actions production path or make it configurable.

### 3. Map AZD Environment Values to Terraform Variables

| Terraform Variable | AZD Environment Value |
|---|---|
| `subscription_id` | `AZURE_SUBSCRIPTION_ID` |
| `location` | `AZURE_LOCATION` |
| `env` | `CARI_ENV` or `AZURE_ENV_NAME` |
| `prefix` | `CARI_PREFIX` |
| `prefix_short` | `CARI_PREFIX_SHORT` |
| `alert_email` | `CARI_ALERT_EMAIL` |
| `budget_amount` | `CARI_BUDGET_AMOUNT` |
| `use_durable_orchestration` | `CARI_USE_DURABLE_ORCHESTRATION` |

### 4. Use Terraform Outputs Instead of Hardcoded Names

Deployment scripts must use Terraform outputs for:

| Output | Usage |
|---|---|
| `resource_group_name` | CLI updates and smoke tests |
| `function_app_name` | API deployment and app settings |
| `function_app_url` | frontend API URL |
| `static_web_app_url` | frontend smoke test |
| `static_web_app_deploy_token` | SWA deployment |
| `office_renderer_container_registry_name` | Docker build/push |
| `office_renderer_container_registry_login_server` | Docker tag |
| `office_renderer_container_app_name` | Container App update |
| `office_renderer_endpoint` | API renderer setting |
| `key_vault_uri` | secret reference validation |

### 5. Add AZD Scripts

Add:

```text
scripts/azd/preprovision.ps1
scripts/azd/postprovision.ps1
scripts/azd/predeploy.ps1
scripts/azd/deploy-api.ps1
scripts/azd/deploy-frontend.ps1
scripts/azd/deploy-renderer.ps1
scripts/azd/postdeploy.ps1
```

Script responsibilities:

| Script | Responsibility |
|---|---|
| `preprovision.ps1` | Validate Azure login, tools, subscription, required AZD variables |
| `postprovision.ps1` | Read Terraform outputs, set AZD env values, configure app settings |
| `predeploy.ps1` | Verify Node, npm, Docker, frontend/API dependencies |
| `deploy-api.ps1` | Test and deploy Azure Functions API |
| `deploy-frontend.ps1` | Build frontend with API URL and deploy Static Web App |
| `deploy-renderer.ps1` | Build/push renderer image and update Container App |
| `postdeploy.ps1` | Run smoke tests and print final URLs |

### 6. Handle Azure AI Foundry Agent Setup

Terraform currently provisions Foundry hub/project and stores a placeholder `foundry-agent-id` secret.

To make `azd up` complete, the implementation must do one of:

| Option | Recommendation |
|---|---|
| Create/update Foundry agent through Terraform/azapi | Best long-term |
| Create/update Foundry agent through postprovision CLI/API script | Best near-term |
| Manual Foundry portal setup | Acceptable only for phase 1 |

The near-term script should:

1. Check Key Vault secret `foundry-agent-id`.
2. If it is placeholder, create or prompt for the `cari-arb-review-agent`.
3. Store the real agent ID in Key Vault.
4. Verify the Function App managed identity can read the secret.

## Validation Gates

`azd up` is successful only when:

| Gate | Expected Result |
|---|---|
| Terraform provision | Complete |
| Function App deployment | Complete |
| Static Web App deployment | Complete |
| Office renderer deployment | Complete |
| `/` route | HTTP 200 |
| `/arb` route | HTTP 200 |
| API health | HTTP 200 or expected auth-protected response |
| Renderer health | HTTP 200 |
| Storage containers/tables | Created |
| AI Search | Created |
| Document Intelligence endpoint | Configured |
| Vision endpoint | Configured |
| Key Vault secret reference | Resolved |
| Foundry agent ID | Not placeholder |

## Destroy Runbook

For non-production environments:

```powershell
azd down --purge
```

After teardown:

```powershell
az group show --name "<resource-group-name>"
```

Expected result: resource group not found.

Use unique environment names such as `cari-dev-upen` or `cari-test-001` to avoid soft-delete name collisions.

## Cost Controls

| Resource | Control |
|---|---|
| Azure Functions | Consumption plan |
| Container Apps renderer | Scale to zero, max one replica |
| ACR | Basic SKU |
| AI Search | Free tier where available |
| Document Intelligence | F0 where available |
| AI Vision | S1, limited transactions |
| Storage | Lifecycle management |
| Budget | Terraform budget default 60 USD |

## Implementation Phases

| Phase | Outcome |
|---|---|
| Phase 1 | Documentation, `azure.yaml`, preflight scripts |
| Phase 2 | AZD-compatible Terraform and output-driven naming |
| Phase 3 | API, frontend, and renderer deploy scripts |
| Phase 4 | Foundry agent automation or guarded manual setup |
| Phase 5 | Clean `azd up` validation |
| Phase 6 | `azd down --purge` validation |
| Phase 7 | Decide whether production stays GitHub Actions-only |

## Acceptance Criteria

- Root `azure.yaml` exists.
- `azd up` provisions all resources in a clean environment.
- `azd up` deploys API, frontend, and renderer.
- App settings are configured from provisioned outputs.
- Foundry agent ID is configured and not placeholder.
- Home, `/arb`, API health, and renderer health validate.
- User can sign in, upload documents, run extraction, run assessment, record a decision, and export a board pack.
- `azd down --purge` removes the non-production environment.


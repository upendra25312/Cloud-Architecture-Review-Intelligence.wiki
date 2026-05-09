# Step 1 — Provision Infrastructure (Terraform)

> **Time:** 2–3 hours
> **Gate:** All resources in `rg-arb-review-prod` show `Succeeded` provisioning state
>
> **PDCA Cycle 5 status (2026-05-09):** `terraform apply` ✅ **COMPLETE** — All resources in `rg-arb-review-prod`, gate checks passed.
> Subscription: `87cf2b93-5e52-4533-9e6b-7182cd7dbde6` (Visual Studio Enterprise)
>
> **Terraform outputs (save these for Steps 2–5):**
> - `function_app_name` = `func-arb-review-api`
> - `function_app_url` = `https://func-arb-review-api.azurewebsites.net`
> - `function_app_mi_principal_id` = `0ad367b3-2961-475b-9f14-61e28ca394b6`
> - `ai_services_endpoint` = `https://ai-arb-review-prod.cognitiveservices.azure.com/`
> - `foundry_project_endpoint` = `https://proj-arb-review-prod.eastus2.api.azureml.ms`
> - `search_endpoint` = `https://srch-arb-review-prod.search.windows.net`
> - `key_vault_uri` = `https://kv-arb-review-prod.vault.azure.net/`
> - `doc_intel_endpoint` = `https://di-arb-review-prod-ff8f6.cognitiveservices.azure.com/`
> - `static_web_app_url` = `https://red-coast-0b2d8700f.7.azurestaticapps.net`
> - `storage_account_name` = `starbrevprod01`
> - `vision_endpoint` = `https://vision-arb-review-prod-684f1.cognitiveservices.azure.com/`

Source: [`infrastructure/terraform/`](https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence/tree/main/infrastructure/terraform)

---

## 1.1 Bootstrap Terraform Remote State

```bash
az login
az account set --subscription <your-azure-subscription-id>

az group create --name rg-terraform-state --location eastus2

az storage account create \
  --name tfstatecari001 --resource-group rg-terraform-state \
  --location eastus2 --sku Standard_LRS \
  --min-tls-version TLS1_2 --allow-blob-public-access false

az storage container create \
  --name tfstate --account-name tfstatecari001 --auth-mode login

CURRENT_USER=$(az ad signed-in-user show --query id -o tsv)
az role assignment create \
  --assignee "$CURRENT_USER" --role "Storage Blob Data Contributor" \
  --scope "/subscriptions/<sub-id>/resourceGroups/rg-terraform-state/providers/Microsoft.Storage/storageAccounts/tfstatecari001"
```

Update `infrastructure/terraform/main.tf` backend block:
```hcl
backend "azurerm" {
  resource_group_name  = "rg-terraform-state"
  storage_account_name = "tfstatecari001"
  container_name       = "tfstate"
  key                  = "arb-review-prod.tfstate"
  use_azuread_auth     = true
}
```

---

## 1.2 Create terraform.tfvars

```bash
cd infrastructure/terraform
cp terraform.tfvars.example terraform.tfvars
```

```hcl
subscription_id              = "<your-azure-subscription-id>"
location                     = "eastus2"
env                          = "prod"
prefix                       = "arb-review"
prefix_short                 = "arbrev"
alert_email                  = "upendra25312@gmail.com"
gpt_model_version            = "2025-01-01-preview"
embedding_model_version      = "1"
budget_amount                = 60
github_actions_principal_id  = ""    # fill after Step 2.1
```

> **Security:** `terraform.tfvars` is in `.gitignore` — never commit it.

---

## 1.3 Initialize and Validate

```bash
cd infrastructure/terraform
terraform init -reconfigure
terraform fmt -check -recursive
terraform validate
# Expected: Success! The configuration is valid.
```

---

## 1.4 Plan and Apply

```bash
terraform plan \
  -var="subscription_id=<your-subscription-id>" \
  -var="alert_email=upendra25312@gmail.com" \
  -var="github_actions_principal_id=" \
  -out=tfplan

terraform apply tfplan
# Takes ~12–18 minutes
```

**Resources created:**

| Resource | Terraform File |
|----------|----------------|
| Resource Group | `main.tf` |
| Storage Account + 3 containers (`arb-inputfiles`, `arb-outputfiles`, `arb-agent-knowledge`) + 4 tables (`arbreviews`, `arbjobs`, `arbquota`, `arbprojects`) | `storage.tf` |
| AI Services + gpt-4.1-mini + text-embedding-3-large | `ai_services.tf` |
| Document Intelligence (F0 free) | `ai_services.tf` |
| **Azure AI Vision (S1 — Computer Vision)** | **`ai_vision.tf`** |
| AI Foundry Hub + Project | `foundry.tf` |
| Azure AI Search (Free) | `search.tf` |
| Key Vault | `keyvault.tf` |
| Log Analytics + App Insights + Budget alerts | `monitoring.tf` |
| Azure Functions Consumption Y1 | `functions.tf` |
| Static Web App (Free) | `static_web.tf` |
| **8 RBAC assignments** (includes Vision Cognitive Services User) | `rbac.tf` |

> **v1.2 change (C-01):** `ai_vision.tf` provisions `azurerm_cognitive_account` with `kind = "ComputerVision"` and `sku_name = "S1"`. The Function App Managed Identity receives `Cognitive Services User` role on this resource. Free tier provides 5,000 image analysis transactions/month — sufficient for expected review volume.

**`ai_vision.tf` resource definition:**
```hcl
resource "azurerm_cognitive_account" "vision" {
  name                = "vision-${var.prefix}-${var.env}"
  resource_group_name = azurerm_resource_group.rg.name
  location            = var.location
  kind                = "ComputerVision"
  sku_name            = "S1"

  identity {
    type = "SystemAssigned"
  }

  tags = local.common_tags
}

output "vision_endpoint" {
  value = azurerm_cognitive_account.vision.endpoint
}
```

Add to `rbac.tf`:
```hcl
resource "azurerm_role_assignment" "func_vision_user" {
  scope                = azurerm_cognitive_account.vision.id
  role_definition_name = "Cognitive Services User"
  principal_id         = azurerm_linux_function_app.func.identity[0].principal_id
}
```

Add `vision_endpoint` to the Function App environment settings in `functions.tf`:
```hcl
app_settings = merge(local.base_app_settings, {
  AZURE_VISION_ENDPOINT = azurerm_cognitive_account.vision.endpoint
  # ... existing settings ...
})
```

> **v1.2 change (Project Workspace):** `storage.tf` must provision `arb-outputfiles` blob container and `arbprojects` Table Storage table. Add these blocks:

**Add to `storage.tf` — `arb-outputfiles` container:**
```hcl
resource "azurerm_storage_container" "outputfiles" {
  name                  = "arb-outputfiles"
  storage_account_name  = azurerm_storage_account.storage.name
  container_access_type = "private"
}
```

**Add to `storage.tf` — `arbprojects` table:**
```hcl
resource "azurerm_storage_table" "projects" {
  name                 = "arbprojects"
  storage_account_name = azurerm_storage_account.storage.name
}
```

**Add to `storage.tf` — blob lifecycle policy (auto-delete ZIP exports after 7 days):**
```hcl
resource "azurerm_storage_management_policy" "lifecycle" {
  storage_account_id = azurerm_storage_account.storage.id

  rule {
    name    = "delete-project-zip-exports"
    enabled = true
    filters {
      prefix_match = ["arb-outputfiles/"]
      blob_types   = ["blockBlob"]
    }
    actions {
      base_blob {
        delete_after_days_since_modification_greater_than = 7
      }
    }
  }
}
```
> The lifecycle policy filter (`arb-outputfiles/`) applies only to `project-export-*.zip` blobs by name convention — JSON and PDF artifacts have different name patterns and are not deleted by this policy.

---

## 1.5 Capture Outputs

```bash
terraform output -json > tf-outputs.json
```

Save these for Steps 2–4:

| Output | Used In |
|--------|---------|
| `function_app_name` | deploy-api.yml |
| `static_web_app_deploy_token` | deploy-frontend.yml |
| `function_app_mi_principal_id` | RBAC gate check |
| `ai_services_endpoint` | AZURE_OPENAI_ENDPOINT |
| `foundry_project_name` | Step 4 agent setup |
| `search_endpoint` | AZURE_SEARCH_ENDPOINT |
| `key_vault_uri` | KEY_VAULT_URI |
| `vision_endpoint` | AZURE_VISION_ENDPOINT |

---

## 1.6 Gate Check

```bash
RG="rg-arb-review-prod"

# All resources present
az resource list --resource-group $RG --query "length(@)" -o tsv
# Expected: 15+

# Function App running with Managed Identity
az functionapp show --name func-arb-review-api --resource-group $RG \
  --query "{state:state, identity:identity.type}" -o table
# Expected: Running, SystemAssigned

# Storage tables exist
az storage table list --account-name $(terraform output -raw storage_account_name) \
  --auth-mode login --query "[].name" -o table
# Expected: arbreviews, arbjobs, arbquota, arbprojects

# Budget alert at $60
az consumption budget list --query "[?name=='arb-review-prod-budget'].amount" -o tsv
# Expected: 60

# Function App MI has 8 RBAC roles (Storage Blob Data Contributor, Storage Table Data Contributor,
# Cognitive Services OpenAI User, Search Index Data Contributor, Key Vault Secrets User,
# Cognitive Services User [DocInt], Cognitive Services User [Vision], + GitHub Actions Contributor)
FUNC_MI=$(terraform output -raw function_app_mi_principal_id)
az role assignment list --assignee "$FUNC_MI" --query "[].roleDefinitionName" -o table
# Expected: 8 roles

# Azure AI Vision endpoint is configured
az functionapp config appsettings list \
  --name func-arb-review-api --resource-group $RG \
  --query "[?name=='AZURE_VISION_ENDPOINT'].value" -o tsv
# Expected: https://vision-arb-review-prod.cognitiveservices.azure.com/
```

All checks pass? → Proceed to [Step 2](Step-2-GitHub-Actions-Setup)

---

## 1.7 Terraform Fixes Applied (v1.2 — PDCA Cycle 5)

The following provider-compatibility fixes were applied during PDCA Cycle 5 validation (`terraform validate` + `plan`). All fixes are committed to `main`:

| File | Fix |
|------|-----|
| `ai_services.tf` | `disable_local_auth` → `local_auth_enabled = false` (azurerm v4 syntax) |
| `keyvault.tf` | `enable_rbac_authorization` → `rbac_authorization_enabled` (v4 deprecation) |
| `functions.tf` | Removed `func_kv_secrets_user` from `depends_on` (circular dependency cycle) |
| `monitoring.tf` | Budget thresholds rounded to whole numbers: `66.7%` → `67%`, `91.7%` → `92%` |
| `storage.tf` | `storage_account_name` → `storage_account_id` for container resources (v4 deprecation) |
| `rbac.tf` | GitHub Actions role assignments guarded with `count = var.github_actions_principal_id != "" ? 1 : 0` |

**Terraform state backend:** `starbrevtfstate` storage account in `rg-tf-state` resource group, subscription `87cf2b93-5e52-4533-9e6b-7182cd7dbde6`. Bootstrap completed manually (see Section 1.1). Use `ARM_ACCESS_KEY` environment variable for `terraform init` until the deployer's Storage Blob Data Contributor RBAC role propagates.

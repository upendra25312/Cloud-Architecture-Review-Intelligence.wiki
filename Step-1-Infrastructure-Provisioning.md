# Step 1 — Provision Infrastructure (Terraform)

> **Time:** 2–3 hours
> **Gate:** All resources in `rg-arb-review-prod` show `Succeeded` provisioning state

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
| Storage Account + 2 containers + 3 tables | `storage.tf` |
| AI Services + gpt-4.1-mini + text-embedding-3-large | `ai_services.tf` |
| Document Intelligence (F0 free) | `ai_services.tf` |
| AI Foundry Hub + Project | `foundry.tf` |
| Azure AI Search (Free) | `search.tf` |
| Key Vault | `keyvault.tf` |
| Log Analytics + App Insights + Budget alerts | `monitoring.tf` |
| Azure Functions Consumption Y1 | `functions.tf` |
| Static Web App (Free) | `static_web.tf` |
| 10 RBAC assignments | `rbac.tf` |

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
# Expected: arbreviews, arbjobs, arbquota

# Budget alert at $60
az consumption budget list --query "[?name=='arb-review-prod-budget'].amount" -o tsv
# Expected: 60

# Function App MI has 7 RBAC roles
FUNC_MI=$(terraform output -raw function_app_mi_principal_id)
az role assignment list --assignee "$FUNC_MI" --query "[].roleDefinitionName" -o table
# Expected: 7 roles
```

All checks pass? → Proceed to [Step 2](Step-2-GitHub-Actions-Setup)

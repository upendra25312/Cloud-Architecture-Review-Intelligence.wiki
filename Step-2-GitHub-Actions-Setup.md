# Step 2 — Configure GitHub Actions OIDC

> **Time:** 30 minutes
> **Gate:** Terraform plan workflow completes via OIDC (no client secrets in logs)

---

## 2.1 Create Service Principal (OIDC Only — No Secret)

```bash
SP=$(az ad sp create-for-rbac \
  --name "sp-cari-github-actions" --skip-assignment \
  --query "{clientId:appId, tenantId:tenant}" -o json)
echo "$SP"

CLIENT_ID=$(echo "$SP" | jq -r '.clientId')
SUBSCRIPTION="<your-azure-subscription-id>"
RG="rg-arb-review-prod"

# Terraform — Contributor on resource group
az role assignment create --assignee "$CLIENT_ID" --role "Contributor" \
  --scope "/subscriptions/$SUBSCRIPTION/resourceGroups/$RG"

# Terraform state — Storage Blob Data Contributor
az role assignment create --assignee "$CLIENT_ID" \
  --role "Storage Blob Data Contributor" \
  --scope "/subscriptions/$SUBSCRIPTION/resourceGroups/rg-terraform-state/providers/Microsoft.Storage/storageAccounts/tfstatecari001"

# Deploy — Website Contributor on Function App
FUNC_ID=$(az functionapp show --name func-arb-review-api --resource-group $RG --query id -o tsv)
az role assignment create --assignee "$CLIENT_ID" --role "Website Contributor" --scope "$FUNC_ID"
```

---

## 2.2 Add Federated Credentials

```bash
REPO="upendra25312/Cloud-Architecture-Review-Intelligence"

# Pushes to main
az ad app federated-credential create --id "$CLIENT_ID" --parameters "{
  \"name\": \"github-main\",
  \"issuer\": \"https://token.actions.githubusercontent.com\",
  \"subject\": \"repo:${REPO}:ref:refs/heads/main\",
  \"audiences\": [\"api://AzureADTokenExchange\"]}"

# Pull requests
az ad app federated-credential create --id "$CLIENT_ID" --parameters "{
  \"name\": \"github-pr\",
  \"issuer\": \"https://token.actions.githubusercontent.com\",
  \"subject\": \"repo:${REPO}:pull_request\",
  \"audiences\": [\"api://AzureADTokenExchange\"]}"
```

---

## 2.3 Get SP Object ID for Terraform

```bash
OBJECT_ID=$(az ad sp show --id "$CLIENT_ID" --query id -o tsv)

# Update terraform.tfvars and re-apply
echo "github_actions_principal_id = \"$OBJECT_ID\""
```

---

## 2.4 Add Repository Secrets (8 required)

```bash
REPO="upendra25312/Cloud-Architecture-Review-Intelligence"

gh secret set AZURE_CLIENT_ID --body "$CLIENT_ID" --repo $REPO
gh secret set AZURE_TENANT_ID --body "<tenant-id>" --repo $REPO
gh secret set AZURE_SUBSCRIPTION_ID --body "<subscription-id>" --repo $REPO
gh secret set NEXT_PUBLIC_API_URL --body "https://func-arb-review-api.azurewebsites.net" --repo $REPO
gh secret set AZURE_STATIC_WEB_APPS_API_TOKEN \
  --body "$(cd infrastructure/terraform && terraform output -raw static_web_app_deploy_token)" --repo $REPO
gh secret set ALERT_EMAIL --body "upendra25312@gmail.com" --repo $REPO
gh secret set GITHUB_ACTIONS_PRINCIPAL_ID --body "$OBJECT_ID" --repo $REPO
```

| Secret | Value |
|--------|-------|
| `AZURE_CLIENT_ID` | SP app ID |
| `AZURE_TENANT_ID` | SP tenant ID |
| `AZURE_SUBSCRIPTION_ID` | Azure subscription ID |
| `NEXT_PUBLIC_API_URL` | `https://func-arb-review-api.azurewebsites.net` |
| `AZURE_STATIC_WEB_APPS_API_TOKEN` | From `terraform output -raw static_web_app_deploy_token` |
| `ALERT_EMAIL` | `upendra25312@gmail.com` |
| `GITHUB_ACTIONS_PRINCIPAL_ID` | SP object ID |
| `STAGING_URL` | Leave blank initially |

---

## 2.5 Create Production Environment

```bash
gh api repos/$REPO/environments/production --method PUT --field wait_timer=0
```

---

## 2.6 Gate Check

```bash
# Trigger test plan — verify OIDC auth works
gh workflow run terraform.yml --repo $REPO -f action=plan
gh run watch --repo $REPO

# In logs, verify:
# - Login uses federated token (az login --federated-token ...) NOT --password
# - ARM_CLIENT_SECRET does NOT appear anywhere
```

All checks pass? → Proceed to [Step 3](Step-3-Code-Migration)

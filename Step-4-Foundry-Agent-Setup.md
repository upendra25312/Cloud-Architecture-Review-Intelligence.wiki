# Step 4 — Create Foundry Agent & Knowledge Files

> **Time:** 1 hour
> **Gate:** Agent responds correctly to a test prompt; agent ID stored in Key Vault
>
> **PDCA Cycle 5 status (2026-05-09):** ✅ **COMPLETE** — Commit [6dd8c07](https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence/commit/6dd8c07)
>
> **What was done:**
> - Copied 3 knowledge files from `AzureCheckLists/docs/foundry-knowledge/` to `docs/architecture/foundry agent tools and knowledge/`
> - Uploaded all 3 files to `starbrevprod01/arb-agent-knowledge` blob container
> - Created agent `cari-arb-review-agent` on `ai-arb-review-prod.cognitiveservices.azure.com`
>   - Agent ID: `asst_h2CHcVWbXKrYH3uk3mX80y5z`
>   - Model: `arb-gpt41mini` (gpt-4.1-mini), Temperature: 0.2, response_format: json_object
>   - Full `ARB_SYSTEM_PROMPT` (9,199 chars) set as agent instructions
> - Stored agent ID in `kv-arb-review-prod` as secret `foundry-agent-id`
> - Gate checks: ✅ KV resolves agent ID, ✅ 3 blob files confirmed, ✅ chat completions respond

---

## Architecture: Agent Tools & Knowledge Sources

The CARI Foundry Agent uses two tool types:

### 1. Microsoft Learn MCP Server (`ms-learn`)
Called at review time to fetch current WAF/CAF documentation, Azure service limits, and best-practice guidance. The agent invokes `microsoft_docs_search` when it needs to validate an architectural claim against official documentation. Results are cited in the finding's `learnMoreUrl` field.

### 2. File Search (Vector Store)
Static knowledge files uploaded to a Foundry vector store for scoring rubrics, runtime instructions, and output schema enforcement.

---

## Knowledge Files

Files are located in `docs/architecture/foundry agent tools and knowledge/`:

| File | Purpose |
|------|---------|
| `azure_arb_review_rubrics_v1_1.md` | Scoring rubric + per-domain guidance aligned to WAF pillars |
| `azure_arb_runtime_tooling_guidance_v1_1.md` | When to call Learn MCP, how to interpret evidence, what "critical blocker" means operationally |
| `azure_arb_output_schema_v1_1.json` | Formal JSON Schema for the findings output (enforces output format) |

---

## 4.1 Upload Knowledge Files to Blob Storage

```bash
STORAGE="<storage-account-name>"   # terraform output -raw storage_account_name
CONTAINER="arb-agent-knowledge"
KNOWLEDGE_DIR="docs/architecture/foundry agent tools and knowledge"

for FILE in "azure_arb_review_rubrics_v1_1.md" \
            "azure_arb_runtime_tooling_guidance_v1_1.md" \
            "azure_arb_output_schema_v1_1.json"; do
  az storage blob upload \
    --account-name $STORAGE --container-name $CONTAINER \
    --name "$FILE" --file "$KNOWLEDGE_DIR/$FILE" --auth-mode login
done

# Verify
az storage blob list \
  --account-name $STORAGE --container-name $CONTAINER \
  --auth-mode login --query "[].name" -o table
# Expected: 3 files
```

---

## 4.2 Create Foundry Agent via Portal

1. Open [Azure AI Foundry](https://ai.azure.com)
2. Select your **Cloud Architecture Review Intelligence** project
3. Navigate: **Agents** → **+ New agent**

**Agent settings:**

| Field | Value |
|-------|-------|
| Name | `cari-arb-review-agent` |
| Description | `ARB review agent for Cloud Architecture Review Intelligence` |
| Model | `gpt-4.1-mini` (GlobalStandard) |
| Instructions | *(paste from `api/src/shared/arb-foundry-agent.js` lines 175–275)* |
| Temperature | 0.2 |
| Top-p | 0.95 |
| Max tokens | 4096 |

### Add File Search Tool
1. **+ Add tool** → **File Search**
2. **+ New vector store** → Name: `cari-knowledge-store`
3. Upload the 3 files from `docs/architecture/foundry agent tools and knowledge/`
4. Wait for indexing (~2 minutes, status shows "Ready")

### Configure Microsoft Learn MCP Guidance

In the agent's **Instructions** (after the main system prompt), add this tool usage directive from `azure_arb_runtime_tooling_guidance_v1_1.md`:

```
Tool usage — microsoft_docs_search:
- Call BEFORE making any Critical finding about a specific Azure service or pattern
- Search for: "WAF <pillar> <service-name>", "Azure <service> best practices", "<pattern> security recommendations"
- Include the returned documentation URL in the finding's learnMoreUrl field
- If search returns no results, note this in confidence: "Low" and proceed with built-in knowledge
```

**Save** the agent → copy the **Agent ID** (format: `asst_xxxxxxxxxx`)

---

## 4.3 Store Agent ID in Key Vault

```bash
KV_NAME="<key-vault-name>"   # terraform output -raw key_vault_name

az keyvault secret set \
  --vault-name $KV_NAME --name "foundry-agent-id" --value "<agent-id>"

# Verify
az keyvault secret show --vault-name $KV_NAME --name "foundry-agent-id" --query "value" -o tsv
```

The Function App setting `FOUNDRY_AGENT_ID` is already a Key Vault reference (set by Terraform):
`@Microsoft.KeyVault(VaultName=<kv-name>;SecretName=foundry-agent-id)`

Restart the Function App to pick up the new secret value:
```bash
az functionapp restart --name func-arb-review-api --resource-group rg-arb-review-prod
```

---

## 4.4 Test Agent via Portal

In Foundry portal → **Test** → paste this prompt:
```
Review this architecture submission:

Requirements: Customer-facing web application in Azure
Evidence:
- Azure App Service (Basic B1)
- Azure SQL Database (DTU, no geo-replication)
- No WAF, firewall, or NSG mentioned
- No backup or DR strategy documented

Provide findings in the specified JSON format.
```

**Expected:**
- Valid JSON with `findings` array
- At least one `"severity": "Critical"` finding (internet-facing without WAF)
- At least one `learnMoreUrl` pointing to Microsoft Learn (from ms-learn MCP call)
- `domainScores` with Security, Reliability, Cost Optimization entries

---

## 4.5 Gate Check

```bash
# Agent ID resolves
curl -s "https://func-arb-review-api.azurewebsites.net/api/arb/health" | jq '.agentConfigured'
# Expected: true

# No raw API keys in Function App settings
for KEY in AZURE_SEARCH_KEY AZURE_DOCINT_KEY FOUNDRY_API_KEY; do
  az functionapp config appsettings list \
    --name func-arb-review-api --resource-group rg-arb-review-prod \
    --query "[].name" -o tsv | grep -q "^${KEY}$" \
    && echo "FAIL: $KEY found" || echo "PASS: $KEY absent"
done
# Expected: all PASS

# Knowledge vector store: Foundry portal → Agents → cari-arb-review-agent → File Search
# Verify: cari-knowledge-store has 3 files, all "Ready"
```

All checks pass? → Proceed to [Step 5](Step-5-Deploy-and-Validate)

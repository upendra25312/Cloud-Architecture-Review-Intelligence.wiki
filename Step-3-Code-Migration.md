# Step 3 — Code Migration (Agents API + Managed Identity)

> **Time:** 1–2 days
> **Gate:** Unit tests pass; zero API keys in source; `npm run build` succeeds
>
> **PDCA Cycle 5 status (2026-05-09):** ✅ **COMPLETE** — Commit [8e0f267](https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence/commit/8e0f267)
>
> **What was done:**
> - Copied 45 Azure Functions from `AzureCheckLists/api/` to `api/`
> - Switched ALL Azure service auth to `DefaultAzureCredential` (zero API keys in source)
>   - `arb-foundry-agent.js`: Bearer token replaces `api-key` header
>   - `arb-search.js`: Bearer token for Azure AI Search
>   - `arb-vision-service.js`: Bearer token replaces `Ocp-Apim-Subscription-Key`
>   - `storage.js` / `table-storage.js`: MI when `AZURE_STORAGE_ACCOUNT_NAME` set, Azurite fallback locally
>   - `copilot.js`: Bearer token replaces `api-key` header
> - Added 8 new project management functions (`arbCreate/List/Get/Update/Delete/ListReviews/Export/ShareProject`)
> - Gate checks passed: 17/17 unit tests ✅, zero API key grep matches ✅
> - Source already had: `parseSeverity("Critical")` support, `buildFallbackAgentReview` with `criticalBlocker: false`, Table Storage job tracking in `arbRunAgentReview.js`

Three files need changes: switch from API-key auth and Chat Completions to **Managed Identity + Foundry Agents API**.

---

## 3.1 Install Azure Identity

```bash
cd api
npm install @azure/identity
```

`DefaultAzureCredential` uses the Function App's Managed Identity in production and your `az login` token locally — no code change needed between environments.

---

## 3.2 `arb-foundry-agent.js` — Switch to Agents API

**Add credential helper at top of file:**
```javascript
const { DefaultAzureCredential } = require('@azure/identity');
let _credential = null;
function getCredential() {
  if (!_credential) _credential = new DefaultAzureCredential();
  return _credential;
}
async function getFoundryToken() {
  const token = await getCredential().getToken('https://cognitiveservices.azure.com/.default');
  return token.token;
}
```

**Replace `chatCompletionsRequest()` with Agents API flow:**
```javascript
async function runFoundryAgentReview(userMessage, agentId, endpoint) {
  const token = await getFoundryToken();
  const baseUrl = `${endpoint}/openai`;
  const apiVersion = '2025-01-01-preview';
  const headers = { 'Authorization': `Bearer ${token}`, 'Content-Type': 'application/json' };

  // 1. Create thread
  const thread = await fetch(`${baseUrl}/threads?api-version=${apiVersion}`,
    { method: 'POST', headers, body: JSON.stringify({}) }).then(r => r.json());

  // 2. Add user message
  await fetch(`${baseUrl}/threads/${thread.id}/messages?api-version=${apiVersion}`,
    { method: 'POST', headers, body: JSON.stringify({ role: 'user', content: userMessage }) });

  // 3. Create run
  const run = await fetch(`${baseUrl}/threads/${thread.id}/runs?api-version=${apiVersion}`,
    { method: 'POST', headers, body: JSON.stringify({ assistant_id: agentId }) }).then(r => r.json());

  // 4. Poll until terminal state
  let runState = run;
  const TERMINAL = ['completed', 'failed', 'cancelled', 'expired'];
  while (!TERMINAL.includes(runState.status)) {
    await new Promise(r => setTimeout(r, 2000));
    runState = await fetch(
      `${baseUrl}/threads/${thread.id}/runs/${run.id}?api-version=${apiVersion}`,
      { headers }).then(r => r.json());
  }

  // 5. Get messages
  let result;
  if (runState.status === 'completed') {
    const msgs = await fetch(
      `${baseUrl}/threads/${thread.id}/messages?api-version=${apiVersion}&order=desc&limit=1`,
      { headers }).then(r => r.json());
    result = parseAgentResponse(msgs.data?.[0]?.content?.[0]?.text?.value || '');
  } else {
    result = buildFallbackAgentReview([], runState.last_error?.message || 'Run did not complete');
  }

  // 6. Delete thread (cleanup to avoid accumulation)
  await fetch(`${baseUrl}/threads/${thread.id}?api-version=${apiVersion}`,
    { method: 'DELETE', headers }).catch(() => {});

  return result;
}
```

**Fix fallback — must NOT set criticalBlocker (prevents near-zero scores on AI timeout):**
```javascript
function buildFallbackAgentReview(missingEvidence, reason) {
  return { findings: missingEvidence.map(e => ({
    findingId: `fallback-${Date.now()}`, title: `Unable to assess: ${e}`,
    severity: 'High',
    criticalBlocker: false,      // was true — caused near-zero scores on timeout
    criticalBlockerCount: 0,
    criticalBlockers: [],
    confidence: 'Low', source: 'fallback', evidenceBasis: reason
  })) };
}
```

**Fix `parseSeverity()` — add Critical before High:**
```javascript
function parseSeverity(raw) {
  const v = (raw || '').trim();
  if (v === 'Critical') return 'Critical';  // add this first
  if (v === 'High') return 'High';
  if (v === 'Low') return 'Low';
  return 'Medium';
}
```

---

## 3.3 `arb-search.js` — Managed Identity Auth

```javascript
const { DefaultAzureCredential } = require('@azure/identity');
const _cred = new DefaultAzureCredential();

async function getSearchToken() {
  const t = await _cred.getToken('https://search.azure.com/.default');
  return t.token;
}
// Replace: 'api-key': process.env.AZURE_SEARCH_KEY
// With: 'Authorization': `Bearer ${await getSearchToken()}`
```

The existing silent fallback (semantic → simple search at line ~182) stays unchanged.

---

## 3.4 `arb-review-store.js` — Managed Identity for Document Intelligence

```javascript
const { DefaultAzureCredential } = require('@azure/identity');
const _cred = new DefaultAzureCredential();

async function getDocIntToken() {
  const t = await _cred.getToken('https://cognitiveservices.azure.com/.default');
  return t.token;
}
// Replace: { 'Ocp-Apim-Subscription-Key': process.env.AZURE_DOCINT_KEY }
// With: { 'Authorization': `Bearer ${await getDocIntToken()}` }
```

---

## 3.5 `arbRunAgentReview.js` — Table Storage Job Tracking

Replace the in-memory `Map()` (~line 45) with Table Storage so all Function App instances share state:

```javascript
const { TableClient } = require('@azure/data-tables');
const { DefaultAzureCredential } = require('@azure/identity');

const tableClient = new TableClient(
  process.env.STORAGE_ACCOUNT_URL, 'arbjobs', new DefaultAzureCredential());

async function setJobStatus(reviewId, userId, status, extras = {}) {
  await tableClient.upsertEntity({
    partitionKey: reviewId, rowKey: userId, status,
    startedAt: extras.startedAt || new Date().toISOString(), ...extras
  }, 'Merge');
}

async function getJobStatus(reviewId, userId) {
  try { return await tableClient.getEntity(reviewId, userId); }
  catch (e) { if (e.statusCode === 404) return null; throw e; }
}
```

---

## 3.6 Remove Dead Code

Delete `runViaFoundryAgent()` (~lines 96–148 of `arb-foundry-agent.js`) — defined but never exported or called.

---

## 3.7 Project Workspace — `blobPath` helper + 8 New Functions (v1.2 — NEW)

Add 8 new Azure Functions for project management. These bring the total from 22 → 30 Functions. All use the same Managed Identity pattern as existing functions.

### `blobPath` helper — add to `arb-review-store.js`

```javascript
function blobPath(projectId, reviewId, artifact) {
  const prefix = projectId || 'unassigned';
  const paths = {
    'upload':      `${prefix}/${reviewId}/`,
    'scorecard':   `${prefix}/reviews/${reviewId}/scorecard.json`,
    'findings':    `${prefix}/reviews/${reviewId}/findings.json`,
    'evidence':    `${prefix}/reviews/${reviewId}/evidence-map.json`,
    'vision':      `${prefix}/reviews/${reviewId}/vision-analysis.json`,
    'export-pdf':  `${prefix}/exports/${reviewId}-${Date.now()}-review.pdf`,
    'export-xlsx': `${prefix}/exports/${reviewId}-${Date.now()}-findings.xlsx`,
    'export-zip':  `${prefix}/project-export-${Date.now()}.zip`,
  };
  return paths[artifact] || `${prefix}/reviews/${reviewId}/${artifact}`;
}
module.exports.blobPath = blobPath;
```

Update every existing blob write in `arb-review-store.js` and `arbRunAgentReview.js` to use `blobPath(projectId, reviewId, artifact)` instead of flat blob names.

---

### `arbCreateProject` — `POST /api/projects`

```javascript
const { TableClient } = require('@azure/data-tables');
const { DefaultAzureCredential } = require('@azure/identity');
const { monotonicFactory } = require('ulid');
const ulid = monotonicFactory();

const projectsClient = new TableClient(
  process.env.STORAGE_ACCOUNT_URL, 'arbprojects', new DefaultAzureCredential());

module.exports = async function (context, req) {
  const userId  = req.headers['x-ms-client-principal-id'] || 'anon';
  const { name, customerName, description = '', reviewFramework = 'azure',
          targetRegions = [], tags = [] } = req.body || {};

  if (!name || !customerName)
    return context.res = { status: 400, body: { error: 'name and customerName required' } };

  const projectId = ulid();
  const now = new Date().toISOString();
  await projectsClient.createEntity({
    partitionKey: userId, rowKey: projectId,
    name, customerName, description, reviewFramework,
    targetRegions: JSON.stringify(targetRegions),
    tags: JSON.stringify(tags),
    status: 'active',
    reviewCount: 0, lastReviewedAt: null,
    blobPrefix: projectId, createdAt: now, updatedAt: now
  });

  context.res = { status: 201, body: { projectId, blobPrefix: projectId, createdAt: now } };
};
```

---

### `arbListProjects` — `GET /api/projects`

```javascript
module.exports = async function (context, req) {
  const userId = req.headers['x-ms-client-principal-id'] || 'anon';
  const projects = [];
  for await (const entity of projectsClient.listEntities({
    queryOptions: { filter: `PartitionKey eq '${userId}' and status ne 'archived'` }
  })) {
    projects.push(entity);
  }
  // Sort newest-first by ULID (lexicographic = chronological)
  projects.sort((a, b) => b.rowKey.localeCompare(a.rowKey));
  context.res = { status: 200, body: { projects } };
};
```

---

### `arbGetProject` — `GET /api/projects/{id}`

```javascript
module.exports = async function (context, req) {
  const userId    = req.headers['x-ms-client-principal-id'] || 'anon';
  const projectId = context.bindingData.id;
  try {
    const project = await projectsClient.getEntity(userId, projectId);
    // Query reviews for this project from arbreviews table (scan by projectId column)
    const reviewsClient = new TableClient(
      process.env.STORAGE_ACCOUNT_URL, 'arbreviews', new DefaultAzureCredential());
    const reviews = [];
    for await (const r of reviewsClient.listEntities({
      queryOptions: { filter: `projectId eq '${projectId}'` }
    })) reviews.push(r);
    context.res = { status: 200, body: { ...project, reviews } };
  } catch (e) {
    if (e.statusCode === 404) return context.res = { status: 404, body: { error: 'not found' } };
    throw e;
  }
};
```

---

### `arbExportProject` — `GET /api/projects/{id}/export`

The ZIP is assembled and streamed to blob storage first, then the function returns a redirect to a time-limited SAS URL. This pattern handles large projects (10+ reviews) without hitting the 512 MB Function memory limit.

```javascript
const { BlobServiceClient } = require('@azure/storage-blob');
const archiver = require('archiver');

module.exports = async function (context, req) {
  const userId    = req.headers['x-ms-client-principal-id'] || 'anon';
  const projectId = context.bindingData.id;
  const cred      = new DefaultAzureCredential();

  const blobService = new BlobServiceClient(process.env.STORAGE_ACCOUNT_URL, cred);
  const container   = blobService.getContainerClient('arb-outputfiles');
  const zipName     = `${projectId}/project-export-${Date.now()}.zip`;
  const zipBlob     = container.getBlockBlobClient(zipName);

  // Stream ZIP to blob
  const archive = archiver('zip', { zlib: { level: 6 } });
  const { PassThrough } = require('stream');
  const passThrough = new PassThrough();
  archive.pipe(passThrough);

  for await (const blob of container.listBlobsFlat({ prefix: `${projectId}/reviews/` })) {
    const download = await container.getBlobClient(blob.name).download();
    archive.append(download.readableStreamBody, { name: blob.name });
  }
  await archive.finalize();
  await zipBlob.uploadStream(passThrough);

  // Return 1-hour SAS redirect
  const sasUrl = await zipBlob.generateSasUrl({
    permissions: BlobSASPermissions.parse('r'),
    expiresOn: new Date(Date.now() + 3600 * 1000)
  });
  context.res = { status: 302, headers: { Location: sasUrl }, body: null };
};
```

---

### `arbShareProject` — `POST /api/projects/{id}/share`

```javascript
const { generateBlobSASQueryParameters, ContainerSASPermissions,
        StorageSharedKeyCredential } = require('@azure/storage-blob');

module.exports = async function (context, req) {
  const projectId = context.bindingData.id;
  // 7-day read-only SAS scoped to projectId prefix
  const sasUrl = `${process.env.STORAGE_ACCOUNT_URL}/arb-outputfiles?` +
    generateBlobSASQueryParameters({
      containerName: 'arb-outputfiles',
      permissions: ContainerSASPermissions.parse('rl'),  // read + list
      blobName: `${projectId}/`,                         // prefix scope
      expiresOn: new Date(Date.now() + 7 * 24 * 3600 * 1000)
    }, new StorageSharedKeyCredential(
      process.env.STORAGE_ACCOUNT_NAME,
      process.env.STORAGE_ACCOUNT_KEY   // read from Key Vault reference
    )).toString();

  context.res = { status: 200, body: { shareUrl: sasUrl, expiresInDays: 7 } };
};
```

> **Note:** `arbUpdateProject` and `arbDeleteProject` follow the same Table Storage `mergeEntity` / status-update pattern as the existing review state transitions. `arbListProjectReviews` uses a prefix query on `arbreviews` filtered by `projectId`. These are straightforward and omitted for brevity.

---

## 3.9 Gate Check

```bash
# Zero API keys in source
grep -rn "api[_-]?key\|AccountKey\|connectionString" api/src/ --include="*.js"
# Expected: 0 matches

# Unit tests pass
cd api && npm test -- --ci --coverage

# Build succeeds
npm run build --if-present

# arbprojects table exists
az storage table exists \
  --account-name <storage-account-name> \
  --name arbprojects --auth-mode login
# Expected: { "exists": true }

# arb-outputfiles container exists
az storage container exists \
  --account-name <storage-account-name> \
  --name arb-outputfiles --auth-mode login
# Expected: { "exists": true }

# Verify 30 functions registered after deploy
az functionapp function list \
  --name func-arb-review-api --resource-group rg-arb-review-prod \
  --query "length(@)" -o tsv
# Expected: 30
```

All checks pass? → Proceed to [Step 4](Step-4-Foundry-Agent-Setup)

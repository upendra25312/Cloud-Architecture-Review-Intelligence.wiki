# Step 3 — Code Migration (Agents API + Managed Identity)

> **Time:** 1–2 days
> **Gate:** Unit tests pass; zero API keys in source; `npm run build` succeeds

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

## 3.7 Gate Check

```bash
# Zero API keys in source
grep -rn "api[_-]?key\|AccountKey\|connectionString" api/src/ --include="*.js"
# Expected: 0 matches

# Unit tests pass
cd api && npm test -- --ci --coverage

# Build succeeds
npm run build --if-present
```

All checks pass? → Proceed to [Step 4](Step-4-Foundry-Agent-Setup)

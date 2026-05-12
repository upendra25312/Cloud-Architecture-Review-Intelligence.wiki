# Release Notes — May 2026

## Overview

This release introduces significant platform enhancements focused on **reliability**, **scalability**, and **user experience**. The key features are Azure Durable Functions migration for workflow orchestration and automatic Finding-Action synchronization.

---

## Azure Durable Functions Migration

### Summary

The platform now uses **Azure Durable Functions** for enterprise-grade workflow orchestration, replacing the previous synchronous execution model. This provides automatic retry, state persistence, and improved observability for long-running review workflows.

### New Components

| Component | Type | Purpose |
|-----------|------|---------|
| `orchestratorAgentReview` | Orchestrator | Coordinates AI-powered architecture review workflow |
| `orchestratorExtraction` | Orchestrator | Coordinates parallel document extraction with fan-out pattern |
| `loadReviewData` | Activity | Loads review metadata and configuration |
| `checkDiQuota` | Activity | Validates Document Intelligence quota availability |
| `runSearch` | Activity | Executes Azure AI Search queries |
| `runRules` | Activity | Applies deterministic governance rules |
| `runAgent` | Activity | Invokes Azure AI Foundry agent |
| `persistResults` | Activity | Saves review findings and scorecard |
| `syncOutputs` | Activity | Synchronizes outputs to storage |
| `writeArbJobStatus` | Activity | Updates job status tracking |
| `loadFilesForExtraction` | Activity | Loads file list for extraction |
| `extractSingleFile` | Activity | Extracts content from individual file |
| `persistExtractionResults` | Activity | Saves extraction results |

### Architecture

**Agent Review Orchestration:**

```
┌─────────────────────────────────────────────────────────────────┐
│                    Agent Review Orchestrator                     │
├─────────────────────────────────────────────────────────────────┤
│  loadReviewData → checkDiQuota → runSearch → runRules           │
│       ↓                                                          │
│  runAgent → persistResults → syncOutputs → writeArbJobStatus    │
└─────────────────────────────────────────────────────────────────┘
```

**Extraction Fan-Out Orchestration:**

```
┌─────────────────────────────────────────────────────────────────┐
│                   Extraction Orchestrator                        │
├─────────────────────────────────────────────────────────────────┤
│  loadFilesForExtraction                                          │
│       ↓                                                          │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  Fan-Out: extractSingleFile (parallel, max 5 concurrent) │    │
│  │    File 1 ──┐                                            │    │
│  │    File 2 ──┼──→ Results                                 │    │
│  │    File N ──┘                                            │    │
│  └─────────────────────────────────────────────────────────┘    │
│       ↓                                                          │
│  persistExtractionResults                                        │
└─────────────────────────────────────────────────────────────────┘
```

### Feature Flag Control

The migration includes a feature flag for controlled rollout:

| Setting | Value | Behavior |
|---------|-------|----------|
| `DURABLE_FUNCTIONS_ENABLED` | `true` | Use Durable Functions orchestration |
| `DURABLE_FUNCTIONS_ENABLED` | `false` | Use legacy synchronous execution |

**Enable/Disable Commands:**

```bash
# Disable (instant rollback)
az functionapp config appsettings set \
  --name func-arb-review-api \
  --resource-group rg-arb-review-prod \
  --settings DURABLE_FUNCTIONS_ENABLED=false

# Enable
az functionapp config appsettings set \
  --name func-arb-review-api \
  --resource-group rg-arb-review-prod \
  --settings DURABLE_FUNCTIONS_ENABLED=true
```

### Observability

New monitoring capabilities:

| Metric/Alert | Description |
|--------------|-------------|
| `durable_orchestration_started` | Count of orchestrations started |
| `durable_orchestration_completed` | Count of successful completions |
| `durable_orchestration_failed` | Count of failed orchestrations |
| `durable_activity_duration_ms` | Activity execution duration |
| `alert-durable-orchestration-failures` | Alert on failure rate > 5% |

### Benefits

| Benefit | Description |
|---------|-------------|
| **Reliability** | Automatic retry with exponential backoff for transient failures |
| **Scalability** | Fan-out pattern enables parallel processing of large document sets |
| **Observability** | Structured logging and custom metrics for operational visibility |
| **Resilience** | State persistence enables workflow resumption after failures |
| **Control** | Feature flag enables instant rollback without code deployment |

---

## Finding-Action Synchronization

### Summary

When a user updates a finding (status, owner, due date, reviewer note, or critical blocker), the linked remediation action is now **automatically synchronized**. This eliminates the need for manual dual-updates and ensures data consistency.

### Sync Rules

| Finding Field | Action Field | Sync Behavior |
|---------------|--------------|---------------|
| `status` | `status` | Always sync |
| `owner` | `owner` | Sync if action.owner is null, matches finding.owner, or was inherited from suggestedOwner |
| `dueDate` | `dueDate` | Sync if action.dueDate is null, matches finding.dueDate, or was inherited from suggestedDueDate |
| `criticalBlocker` | `reviewerVerificationRequired` | `true` → `true`, `false` → no change |
| `reviewerNote` | `closureNotes` | Append to closureNotes when status is set to Closed |

### API Changes

**Request (unchanged):**

```json
PATCH /api/arb/reviews/{reviewId}/findings/{findingId}
{
  "status": "Closed",
  "owner": "Security Lead",
  "dueDate": "2026-06-01",
  "reviewerNote": "Verified and closed.",
  "criticalBlocker": true
}
```

**Response (enhanced):**

```json
{
  "findingId": "arb-review-find-001",
  "status": "Closed",
  "owner": "Security Lead",
  "dueDate": "2026-06-01",
  "reviewerNote": "Verified and closed.",
  "criticalBlocker": true,
  "linkedAction": {
    "actionId": "arb-review-action-001",
    "status": "Closed",
    "owner": "Security Lead",
    "dueDate": "2026-06-01",
    "reviewerVerificationRequired": true,
    "closureNotes": "[Finding note] Verified and closed."
  },
  "actionSynced": true
}
```

### Benefits

| Benefit | Description |
|---------|-------------|
| **Data Consistency** | Findings and actions always stay in sync |
| **Reduced Manual Work** | No need to update both entities separately |
| **Audit Trail** | Reviewer notes automatically captured in action closure notes |
| **Backward Compatible** | Existing API contracts unchanged |

---

## Enhanced Error Handling

### 401 Authentication Errors

Previously, 401 errors displayed a generic "Unable to load ARB review" message. Now:

- **User-friendly prompt**: Clear message indicating authentication is required
- **Login guidance**: Direct users to sign in rather than showing technical errors
- **Graceful degradation**: Review library handles auth errors without crashing

### Implementation

```typescript
// Frontend: api.ts
if (response.status === 401) {
  throw new AuthenticationError('Please sign in to access this review.');
}

// Frontend: review-library.tsx
if (error instanceof AuthenticationError) {
  setAuthError(true);
  return; // Show login prompt instead of error
}
```

---

## Files Changed

### Durable Functions Migration

| File | Change |
|------|--------|
| `api/src/durable/orchestratorAgentReview.js` | New orchestrator |
| `api/src/durable/orchestratorExtraction.js` | New orchestrator |
| `api/src/durable/activities/*.js` | 11 new activity functions |
| `api/src/durable/shared/featureFlag.js` | Feature flag module |
| `api/src/durable/shared/instanceId.js` | Instance ID generation |
| `api/src/durable/tests/contract.test.js` | Contract tests |
| `infrastructure/terraform/functions.tf` | Durable Functions config |
| `infrastructure/terraform/monitoring.tf` | Alerts and metrics |
| `docs/durable-functions-rollback-runbook.md` | Operational runbook |

### Finding-Action Sync

| File | Change |
|------|--------|
| `api/src/shared/arb-review-store.js` | Sync logic implementation |
| `api/src/shared/arb-review-store.test.js` | New test cases |
| `frontend/src/components/arb/findings/arb-findings-page.tsx` | Frontend handler |
| `docs/FINDING-ACTION-SYNC-DESIGN.md` | Design documentation |

### Error Handling

| File | Change |
|------|--------|
| `frontend/src/arb/api.ts` | 401 handling |
| `frontend/src/components/arb/review-library.tsx` | Auth error UI |
| `docs/RCA-401-ERROR-ARB-REVIEW.md` | Root cause analysis |

---

## Testing

All changes include comprehensive test coverage:

| Test Suite | Tests | Status |
|------------|-------|--------|
| API Unit Tests | 47 | ✅ Pass |
| Durable Functions Contract Tests | 7 | ✅ Pass |
| Finding-Action Sync Tests | 1 | ✅ Pass |

**Run Tests:**

```bash
cd api && npm test
```

---

## Deployment

All changes have been deployed to production:

| Component | Status |
|-----------|--------|
| Azure Functions API | ✅ Deployed |
| Durable Functions | ✅ Active (feature flag enabled) |
| Frontend | ✅ Deployed |
| Terraform Infrastructure | ✅ Applied |
| Monitoring Alerts | ✅ Active |

---

## Documentation

| Document | Link |
|----------|------|
| Durable Functions Rollback Runbook | [docs/durable-functions-rollback-runbook.md](https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence/blob/main/docs/durable-functions-rollback-runbook.md) |
| Finding-Action Sync Design | [docs/FINDING-ACTION-SYNC-DESIGN.md](https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence/blob/main/docs/FINDING-ACTION-SYNC-DESIGN.md) |
| 401 Error RCA | [docs/RCA-401-ERROR-ARB-REVIEW.md](https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence/blob/main/docs/RCA-401-ERROR-ARB-REVIEW.md) |

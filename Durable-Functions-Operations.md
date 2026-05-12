# Durable Functions Operations Guide

## Overview

This guide covers operational procedures for the Azure Durable Functions orchestration layer in CARI. The platform uses Durable Functions for reliable, scalable workflow execution of AI-powered architecture reviews and document extraction.

---

## Architecture

### Orchestrators

| Orchestrator | Purpose | Pattern |
|--------------|---------|---------|
| `orchestratorAgentReview` | AI-powered architecture review | Sequential activity chain |
| `orchestratorExtraction` | Document content extraction | Fan-out/fan-in parallel processing |

### Activities

| Activity | Orchestrator | Purpose |
|----------|--------------|---------|
| `loadReviewData` | Agent Review | Load review metadata |
| `checkDiQuota` | Agent Review | Validate Document Intelligence quota |
| `runSearch` | Agent Review | Execute Azure AI Search |
| `runRules` | Agent Review | Apply governance rules |
| `runAgent` | Agent Review | Invoke AI Foundry agent |
| `persistResults` | Agent Review | Save findings and scorecard |
| `syncOutputs` | Agent Review | Sync to storage |
| `writeArbJobStatus` | Agent Review | Update job status |
| `loadFilesForExtraction` | Extraction | Load file list |
| `extractSingleFile` | Extraction | Extract single file content |
| `persistExtractionResults` | Extraction | Save extraction results |

---

## Feature Flag Control

### Configuration

| Setting | Description |
|---------|-------------|
| `DURABLE_FUNCTIONS_ENABLED` | Master switch for Durable Functions |
| Value: `true` | Use Durable Functions orchestration |
| Value: `false` | Use legacy synchronous execution |

### Commands

**Check Current Status:**

```bash
az functionapp config appsettings list \
  --name func-arb-review-api \
  --resource-group rg-arb-review-prod \
  --query "[?name=='DURABLE_FUNCTIONS_ENABLED'].value" \
  --output tsv
```

**Enable Durable Functions:**

```bash
az functionapp config appsettings set \
  --name func-arb-review-api \
  --resource-group rg-arb-review-prod \
  --settings DURABLE_FUNCTIONS_ENABLED=true
```

**Disable Durable Functions (Rollback):**

```bash
az functionapp config appsettings set \
  --name func-arb-review-api \
  --resource-group rg-arb-review-prod \
  --settings DURABLE_FUNCTIONS_ENABLED=false
```

---

## Monitoring

### Custom Metrics

| Metric | Description | Unit |
|--------|-------------|------|
| `durable_orchestration_started` | Orchestrations initiated | Count |
| `durable_orchestration_completed` | Successful completions | Count |
| `durable_orchestration_failed` | Failed orchestrations | Count |
| `durable_activity_duration_ms` | Activity execution time | Milliseconds |

### Azure Monitor Alerts

| Alert | Condition | Severity |
|-------|-----------|----------|
| `alert-durable-orchestration-failures` | Failure rate > 5% over 5 minutes | Warning |

### Log Analytics Queries

**Orchestration Status:**

```kusto
traces
| where message contains "orchestration"
| where timestamp > ago(1h)
| summarize count() by tostring(customDimensions.status)
| render piechart
```

**Activity Duration:**

```kusto
customMetrics
| where name == "durable_activity_duration_ms"
| where timestamp > ago(1h)
| summarize avg(value), max(value), percentile(value, 95) by tostring(customDimensions.activityName)
| order by avg_value desc
```

**Failed Orchestrations:**

```kusto
traces
| where message contains "orchestration" and message contains "failed"
| where timestamp > ago(24h)
| project timestamp, message, customDimensions
| order by timestamp desc
```

---

## Troubleshooting

### Common Issues

#### Issue: Orchestration Stuck in "Running" State

**Symptoms:**
- Review shows "Processing" indefinitely
- No progress in activity execution

**Diagnosis:**

```kusto
traces
| where customDimensions.instanceId == "<instance-id>"
| order by timestamp desc
| take 50
```

**Resolution:**
1. Check for activity failures in logs
2. Verify Azure AI services are healthy
3. If stuck, terminate the instance:

```bash
# Using Durable Functions HTTP API
curl -X POST "https://func-arb-review-api.azurewebsites.net/runtime/webhooks/durabletask/instances/<instance-id>/terminate?reason=manual&taskHub=DurableFunctionsHub&connection=Storage&code=<function-key>"
```

#### Issue: High Activity Failure Rate

**Symptoms:**
- Multiple activities failing with transient errors
- Retry attempts exhausting

**Diagnosis:**

```kusto
traces
| where message contains "activity" and message contains "failed"
| where timestamp > ago(1h)
| summarize count() by tostring(customDimensions.activityName)
```

**Resolution:**
1. Check dependent service health (AI Foundry, Document Intelligence, Search)
2. Review quota limits
3. If persistent, disable Durable Functions temporarily

#### Issue: Extraction Timeout

**Symptoms:**
- Large document sets timing out
- Fan-out not completing

**Diagnosis:**

```kusto
traces
| where customDimensions.orchestratorName == "orchestratorExtraction"
| where timestamp > ago(1h)
| summarize count() by tostring(customDimensions.status)
```

**Resolution:**
1. Check file count and sizes
2. Verify Document Intelligence quota
3. Consider reducing batch size

---

## Rollback Procedure

### When to Rollback

- Orchestration failure rate > 10%
- Critical functionality broken
- Performance degradation affecting users

### Rollback Steps

1. **Disable Feature Flag:**

```bash
az functionapp config appsettings set \
  --name func-arb-review-api \
  --resource-group rg-arb-review-prod \
  --settings DURABLE_FUNCTIONS_ENABLED=false
```

2. **Verify Rollback:**

```bash
# Check setting
az functionapp config appsettings list \
  --name func-arb-review-api \
  --resource-group rg-arb-review-prod \
  --query "[?name=='DURABLE_FUNCTIONS_ENABLED'].value"

# Test endpoint
curl -s https://func-arb-review-api.azurewebsites.net/api/health | jq .
```

3. **Monitor:**
   - Watch error rates in Application Insights
   - Verify reviews complete successfully
   - Check user-reported issues

4. **Investigate:**
   - Review logs for root cause
   - Document findings
   - Plan fix before re-enabling

### Re-enable After Fix

1. Deploy fix to production
2. Enable feature flag
3. Monitor closely for 30 minutes
4. Confirm stable operation

---

## Instance Management

### List Running Instances

```bash
curl "https://func-arb-review-api.azurewebsites.net/runtime/webhooks/durabletask/instances?runtimeStatus=Running&taskHub=DurableFunctionsHub&connection=Storage&code=<function-key>"
```

### Get Instance Status

```bash
curl "https://func-arb-review-api.azurewebsites.net/runtime/webhooks/durabletask/instances/<instance-id>?taskHub=DurableFunctionsHub&connection=Storage&code=<function-key>"
```

### Terminate Instance

```bash
curl -X POST "https://func-arb-review-api.azurewebsites.net/runtime/webhooks/durabletask/instances/<instance-id>/terminate?reason=manual&taskHub=DurableFunctionsHub&connection=Storage&code=<function-key>"
```

### Purge Instance History

```bash
curl -X DELETE "https://func-arb-review-api.azurewebsites.net/runtime/webhooks/durabletask/instances/<instance-id>?taskHub=DurableFunctionsHub&connection=Storage&code=<function-key>"
```

---

## Performance Tuning

### Extraction Concurrency

The extraction orchestrator uses fan-out with configurable concurrency:

| Setting | Default | Description |
|---------|---------|-------------|
| Max concurrent activities | 5 | Parallel file extractions |

Adjust based on:
- Document Intelligence quota
- Storage throughput
- Memory constraints

### Retry Policy

Activities use exponential backoff:

| Parameter | Value |
|-----------|-------|
| Max attempts | 3 |
| Initial interval | 1 second |
| Backoff coefficient | 2.0 |
| Max interval | 30 seconds |

---

## Health Checks

### Daily Checks

- [ ] Review orchestration success rate in Application Insights
- [ ] Check for stuck instances
- [ ] Verify alert rules are active
- [ ] Review error logs for patterns

### Weekly Checks

- [ ] Analyze activity duration trends
- [ ] Review quota utilization
- [ ] Check storage growth for task hub
- [ ] Validate backup procedures

---

## Related Documentation

| Document | Link |
|----------|------|
| Rollback Runbook | [docs/durable-functions-rollback-runbook.md](https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence/blob/main/docs/durable-functions-rollback-runbook.md) |
| Architecture Overview | [ARCHITECTURE.md](https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence/blob/main/ARCHITECTURE.md) |
| Azure Durable Functions Docs | [Microsoft Docs](https://docs.microsoft.com/azure/azure-functions/durable/) |

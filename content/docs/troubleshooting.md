---
title: "Troubleshooting"
draft: false
summary: "Common failure patterns, diagnostic approaches, and resolution paths."
---

## Diagnostic approach

When the system does not behave as expected, start with the following:

1. Check the log output at `debug` level for the relevant operation.
2. Confirm that the active configuration matches expectations (see [Configuration](/docs/configuration)).
3. Isolate whether the failure occurs at input validation, processing, or output generation.

## Common failure patterns

### Startup failure with configuration error

**Symptom:** The system exits immediately with a validation diagnostic.

**Cause:** A required parameter is missing, a value fails type or range validation, or mutually exclusive options are both set.

**Resolution:** Review the diagnostic message, which identifies the parameter and constraint that failed. Correct the configuration file or environment variable and restart.

### Timeout during processing

**Symptom:** Operations complete with a timeout error after the configured threshold.

**Cause:** The downstream dependency is slow or unreachable, or the `timeout` value is too low for the workload.

**Resolution:** Verify connectivity to the downstream system. If the dependency is responsive, increase the `timeout` parameter and monitor subsequent runs.

### Output validation failure

**Symptom:** Processing completes but the output is rejected by a downstream consumer.

**Cause:** Input data passed validation but produced output that does not conform to the downstream schema. This typically indicates a gap between input validation rules and downstream expectations.

**Resolution:** Compare the generated output against the downstream schema. Check whether a recent configuration or input format change introduced the mismatch.

### Retry exhaustion

**Symptom:** The system logs repeated retry attempts followed by a final failure.

**Cause:** A transient error persisted beyond the configured `max_retries` threshold.

**Resolution:** Examine the underlying error on each retry attempt. If the root cause is not transient, retries will not resolve it. Address the underlying failure and re-run the operation.

## Log interpretation

Log entries include a severity level, timestamp, operation context, and a message. When reporting an issue, capture the full log output at `debug` level for the failed operation. Partial logs or logs at higher severity levels may omit the context needed for diagnosis.

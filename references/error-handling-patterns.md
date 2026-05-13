# Error Handling Patterns

Three reusable patterns. Every production workflow uses at least one.

## Pattern 1: Error Trigger workflow-wide

Add an **Error Trigger** node to the workflow (not connected to anything else). When any node in the same workflow fails, the Error Trigger fires with a payload containing the error details, the failing node, and the input data.

Use it to post failures to Slack:

```
[Error Trigger] → [Slack: Post Message to #ops-alerts]
```

The Slack message template:

```
🚨 n8n workflow failure
Workflow: {{ $json.workflow.name }}
Failed node: {{ $json.execution.error.node.name }}
Error: {{ $json.execution.error.message }}
Time: {{ $now.format('yyyy-MM-dd HH:mm') }}
Execution: {{ $json.execution.url }}
```

**Pros:** One handler covers every node. Set it once, every failure gets reported.

**Cons:** No retry. The failure already happened. Use for monitoring, not recovery.

## Pattern 2: Continue On Fail per node

Check "Continue On Fail" in a node's settings. The node will still error, but instead of halting the workflow, it emits an item with the error attached as `error` and the rest of the workflow runs.

Use it for batch jobs where one bad row shouldn't kill the run:

```
[Sheet: Get rows] → [HTTP: Verify email — Continue On Fail] → [IF: $json.error exists]
                                                                    │
                                                ┌───────────────────┴───────────────────┐
                                                ▼                                       ▼
                                  [Slack: Log skipped row]                 [Sheet: Write verified row]
```

**Pros:** Workflow keeps running. Bad rows are logged, good rows are written.

**Cons:** Easy to forget the IF branch and silently lose data. Always pair Continue On Fail with an explicit downstream check.

## Pattern 3: Retry sub-workflow

For flaky APIs (rate limits, transient 5xx errors), wrap the call in a sub-workflow with built-in retry.

**Main workflow:**

```
[Trigger] → [Execute Workflow: 'API Call with Retry'] → [Next step]
```

**Sub-workflow `API Call with Retry`:**

```
[Workflow Trigger] → [Code: init retry counter] → [HTTP Request — Continue On Fail]
                                                        │
                                                        ▼
                                            [IF: error AND retries < 3]
                                                  │              │
                                                yes              no
                                                  │              │
                                                  ▼              ▼
                                            [Wait: 2^N seconds]  [Return error or result]
                                                  │
                                                  ▼
                                            (loop back to HTTP)
```

Use exponential backoff: 1s, 2s, 4s, 8s.

**Pros:** Clean separation. The main workflow doesn't have retry logic in line. Reusable across workflows.

**Cons:** Adds latency. Don't use for time-sensitive operations.

## What to never do

- **Don't ignore errors silently.** Every external call should have at least Pattern 1 (Error Trigger) for visibility.
- **Don't retry indefinitely.** Always cap retries. 3 attempts is a reasonable default for most APIs.
- **Don't retry non-idempotent operations without a key.** Posting a charge twice is bad. If you're going to retry, send a stable idempotency key in the request.
- **Don't put credentials in the error message.** When you log errors to Slack or Sheets, redact API keys and auth headers. Some node types leak these by default — strip them in a Set node before logging.

## Choosing the right pattern

| Use case | Pattern |
|---|---|
| Monitoring production workflows | Pattern 1 (Error Trigger) |
| Batch processing where some failures are expected | Pattern 2 (Continue On Fail) |
| Calling a flaky API | Pattern 3 (Retry sub-workflow) |
| Calling a paid API with rate limits | Pattern 3 + Wait node between batches |
| Writing to a critical destination (warehouse, CRM) | Pattern 1 + Pattern 3 combined |

The patterns compose. A production workflow often has Pattern 1 wrapping it (Slack alert on any failure) plus Pattern 3 for the flaky third-party calls inside.

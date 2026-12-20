---
# Work-queue worker that applies a Claim-scoped create-issue effect.
# e2e.sh submits the Work with `gh aw work-queue submit-work` and launches this
# worker through the generated `wq-e2e-create-issue` pool dispatcher; the
# workflow is never dispatched directly. Covers the safe-outputs MCP server's
# queue client (claim.context runs the gh-aw binary inside its container).
on:
  workflow_dispatch:
permissions:
  contents: read
  issues: read
  copilot-requests: write
engine:
  id: copilot
tools:
  work-queue:
    worker: true
    require-assignment: true
    allow-submit: false
safe-outputs:
  create-issue:
    title-prefix: "[work-queue] "
    labels: [work-queue-e2e]
    max: 1
timeout-minutes: 10
---

Process only the Claim in your work queue assignment. Its Work payload contains a `sentinel`.

1. Create exactly one issue with the title `sentinel=<sentinel>` and the body `Issue created by the work-queue create-issue E2E worker.`, using the sentinel from the payload.
2. Call `work_queue_claim_finish` with outcome `"completed"`.

If you cannot create the issue, call `work_queue_claim_finish` with outcome `"failed"` instead.

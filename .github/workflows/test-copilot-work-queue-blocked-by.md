---
# Work-queue worker for the blocked_by ordering test. e2e.sh submits three Work
# items to the `e2e-blocked-by` pool (concurrency 1) with
# `gh aw work-queue submit-work`:
#   A: priority 5
#   B: priority 1, blocked by A
#   C: priority 3
# A blocker takes the place of its most urgent dependent, so the
# `wq-e2e-blocked-by` dispatcher must claim A before C. The workflow is never
# dispatched directly.
on:
  workflow_dispatch:
permissions:
  contents: read
  copilot-requests: write
engine:
  id: copilot
tools:
  work-queue:
    worker: true
    require-assignment: true
    allow-submit: false
safe-outputs:
  noop:
timeout-minutes: 5
---

Process only the Claim in your work queue assignment.

1. Report the Work payload's `step` and `sentinel` values with `noop`.
2. Call `work_queue_claim_finish` with outcome `"completed"`.

Do not modify repository resources.

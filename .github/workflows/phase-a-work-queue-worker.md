---
on:
  workflow_dispatch:
permissions:
  contents: read
  copilot-requests: write
tools:
  work-queue:
    worker: true
    require-assignment: true
    allow-submit: false
safe-outputs:
  noop:
timeout-minutes: 5
---

Process only the Claim in your work queue assignment. Its Work payload contains a `marker` and a `sentinel`.

1. Report `marker=<marker> sentinel=<sentinel>` with `noop`, using the values from the payload.
2. Call `work_queue_claim_finish` with outcome `"completed"`.

Do not modify repository resources.

---
on:
  workflow_dispatch:
    inputs:
      sentinel:
        description: "Sentinel value carried in the submitted Work payload"
        required: true
        type: string
permissions:
  contents: read
  copilot-requests: write
tools:
  work-queue: true
safe-outputs:
  dispatch-workflow:
    workflows:
      - phase-a-work-queue-worker
    allowed-refs:
      - refs/heads/main
      - refs/heads/e2e-phase-a-*
    max: 1
timeout-minutes: 5
---

Make exactly two work-queue tool calls, in this order, then stop.

1. Call `work_queue_submit` with:
   `{"nodes":[{"pool":"e2e-dispatch","worker_profile":"phase-a-work-queue-worker","priority":3,"payload":{"marker":"GH_AW_WORK_QUEUE_E2E","sentinel":"${{ github.event.inputs.sentinel }}"}}]}`
2. Call `work_queue_dispatch_next` with:
   `{"pool":"e2e-dispatch","max_claims":1,"max_dispatches":1}`

Do not call `dispatch_workflow` directly and do not submit any other Work.

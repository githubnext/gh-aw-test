---
on:
  slash_command:
    name: test-copilot-nosandbox-command
  reaction: eyes

strict: false

permissions:
  issues: read
  pull-requests: read
  actions: read
  contents: read
  discussions: read
  copilot-requests: write

engine: 
  id: copilot

features:
  dangerously-disable-sandbox-agent: true

sandbox:
  agent: false

safe-outputs:
  add-comment:
    # min: 1
    samples:
      - body: |
          I'm Copilot (No Sandbox). Here's a haiku about this repo:
            freedom to explore
            unrestricted code pathways
            innovation blooms
  report-missing-tool:
  threat-detection: false  # Disable threat detection
---

Add a reply comment to issue #${{ github.event.issue.number }} answering the question "${{ steps.sanitized.outputs.text }}" given the context of the repo, starting with saying you're Copilot (No Sandbox). If there is no command write out a haiku about the repo.

---
type: discovery
title: Explore Hermes cron and triage state files
description: Terminal inspection of ~/.hermes/ directory for triage and cron artifacts
resource: agentmemory://observation/obs_mxzs9gdi_55354467efe9
tags: ["cron job management", "email triage state", "Hermes agent", "file system exploration", "state persistence", "discovery"]
timestamp: 2026-12-23T07:00:13.734763+00:00
source: agentmemory
session_id: local-b5e1b352a374ba4b12b770a67f314fe29046730228ccabaf511521482485a949
importance: 5
confidence: 1
---
# Summary

The agent ran a terminal command to inspect Hermes cron state and locate triage-related files under ~/.hermes/. The exploration revealed cron lock files, a deliveries database, dispatch hold state, email-inbox-triage state files, and multiple triage artifacts across cron, skills, and plugin catalog directories. However, the hermes CLI binary at /opt/homebrew/bin/hermes does not exist, preventing cron job listing.

## Facts
- ~/.hermes/cron/ contains .fire-*.lock files, .jobs.lock, .tick.lock, admissions/, deliveries.db (122880 bytes), dispatch_held.json (63 bytes)
- email-inbox-triage directory exists with state.json (828 bytes) and lastrun (90 bytes); email-triage-state.json (924 bytes) present
- Triage artifacts found under ~/.hermes/cron/, ~/.hermes/skills/email/email-inbox-triage, and ~/.hermes/hermes-agent/plugin-catalog/triage.yaml
- /opt/homebrew/bin/hermes binary not found; "No such file or directory" prevented cron job listing
- Command ran via terminal tool, 627ms duration, task_id cron:4146a8cc1cca:aaba7f52e4364b11a28012354a3fed82, exit code 0

## Concepts
- cron job management
- email triage state
- Hermes agent
- file system exploration
- state persistence

## Files
- `/Users/davec/.hermes/cron/`
- `/Users/davec/.hermes/email-triage-state.json`
- `/Users/davec/.hermes/email-inbox-triage/`
- `/Users/davec/.hermes/cron/email-triage-state.json`
- `/Users/davec/.hermes/cron/email-inbox-triage.state.json`
- `/Users/davec/.hermes/skills/email/email-inbox-triage`
- `/Users/davec/.hermes/hermes-agent/plugin-catalog/triage.yaml`

_Importance: 5 · Confidence: 1_

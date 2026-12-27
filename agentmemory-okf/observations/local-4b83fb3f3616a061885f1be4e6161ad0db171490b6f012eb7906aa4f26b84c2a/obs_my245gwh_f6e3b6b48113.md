---
type: CommandRun
title: Hermes profiles and cron state files discovered
description: Terminal listing of ~/.hermes profiles and cron directory
resource: agentmemory://observation/obs_my245gwh_f6e3b6b48113
tags: ["Hermes profiles", "cron state management", "lock files", "commandrun"]
timestamp: 2026-12-24T22:08:35.537271+00:00
source: agentmemory
session_id: local-4b83fb3f3616a061885f1be4e6161ad0db171490b6f012eb7906aa4f26b84c2a
importance: 3
confidence: 1
---
# Summary

A terminal command inspected the Hermes configuration directory, listing available profiles and locating cron-related JSON state files. The output revealed state tracking for email triage, dispatch holds, admissions, and scheduled jobs, along with lock files indicating concurrent access control. This matters for understanding how the Hermes cron system persists state across executions.

## Facts
- Nine Hermes profiles exist: 3cl, ctc, default, desktop, develop, documents, free, mini, systems
- Cron state JSON files found under /Users/davec/.hermes/cron/: email-triage-state.json, dispatch_held.json, email-inbox-triage.state.json, jobs.json, and an admissions hash-named JSON
- Cron directory contains numerous .fire-*.lock files dated from August to December 2025
- Terminal command exited with code 0 and no error

## Concepts
- Hermes profiles
- cron state management
- lock files

## Files
- `~/.hermes/profiles/`
- `~/.hermes/cron/email-triage-state.json`
- `~/.hermes/cron/dispatch_held.json`
- `~/.hermes/cron/admissions/5d9f7d9bd7009d7bcd94ea0dfecc31fe641dbc37f8326c2c4fd9cb395000ea2e.json`
- `~/.hermes/cron/email-inbox-triage.state.json`
- `~/.hermes/cron/jobs.json`

_Importance: 3 · Confidence: 1_

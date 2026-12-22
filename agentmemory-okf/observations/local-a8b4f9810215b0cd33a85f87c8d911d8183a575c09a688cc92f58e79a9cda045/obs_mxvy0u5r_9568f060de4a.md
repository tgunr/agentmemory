---
type: discovery
title: Discovered Hermes triage state and inbox files
description: Explored ~/.hermes directory structure for inbox/triage artifacts
resource: agentmemory://observation/obs_mxvy0u5r_9568f060de4a
tags: ["inbox", "triage state", "Hermes agent", "cron", "discovery"]
timestamp: 2026-12-20T14:30:24.685907+00:00
source: agentmemory
session_id: local-a8b4f9810215b0cd33a85f87c8d911d8183a575c09a688cc92f58e79a9cda045
importance: 4
confidence: 1
---
# Summary

The command explored the ~/.hermes directory to locate inbox and triage state files, revealing cron lock files, triage state JSON files, and various inbox-related source and test files across the hermes-agent codebase. This establishes the locations of key triage and inbox infrastructure.

## Facts
- ~/.hermes/cron contains .fire-*.lock files
- Found /Users/davec/.hermes/email-triage-state.json
- Found /Users/davec/.hermes/mail-triage-state.json
- Found email-inbox-triage skill at /Users/davec/.hermes/hermes-agent/skills/email/email-inbox-triage
- Found session_inbox.py at /Users/davec/.hermes/hermes-agent/gateway/session_inbox.py
- Found test files for inbox delivery and session inbox under hermes-agent/tests

## Concepts
- inbox
- triage state
- Hermes agent
- cron

## Files
- `/Users/davec/.hermes/email-triage-state.json`
- `/Users/davec/.hermes/mail-triage-state.json`
- `/Users/davec/.hermes/hermes-agent/gateway/session_inbox.py`
- `/Users/davec/.hermes/hermes-agent/skills/email/email-inbox-triage`

_Importance: 4 · Confidence: 1_

---
type: CommandRun
title: Inspect Hermes cron and inbox/triage files
description: Found cron lock files plus triage and inbox state/plugin resources
resource: agentmemory://observation/obs_my1px6nz_9c7d9c7d6524
tags: ["Hermes cron locks", "email triage state", "inbox plugins", "commandrun"]
timestamp: 2026-12-24T15:30:14.399053+00:00
source: agentmemory
session_id: local-8ff5275efd6afdd33f3c3aea068c4458902f2ee1f00694a88f70fc198f60589c
importance: 3
confidence: 1
---
# Summary

The command inspected the Hermes cron directory and searched for inbox/triage-related files. The cron directory appears to contain lock files rather than job definitions, while several triage state files, plugin resources, agent modules, and skills were located.

## Facts
- ~/.hermes/cron contains only .fire-*.lock files (about 18 shown)
- Found /Users/davec/.hermes/email-triage-state.json and /Users/davec/.hermes/mail-triage-state.json
- Found /Users/davec/.hermes/plugin-data/whiteboard/inbox
- Found /Users/davec/.hermes/email-triage-lastrun.txt and .bak
- Found Hermes agent inbox/cron/plugin-catalog and triage-related files under /Users/davec/.hermes/hermes-agent
- Found skills at /Users/davec/.hermes/skills/email/email-inbox-triage and /Users/davec/.hermes/skills/devops/reverse-proxy-triage

## Concepts
- Hermes cron locks
- email triage state
- inbox plugins

## Files
- `/Users/davec/.hermes/cron`
- `/Users/davec/.hermes/email-triage-state.json`
- `/Users/davec/.hermes/mail-triage-state.json`
- `/Users/davec/.hermes/plugin-data/whiteboard/inbox`
- `/Users/davec/.hermes/hermes-agent/cron/inbox.py`
- `/Users/davec/.hermes/hermes-agent/gateway/session_inbox.py`

_Importance: 3 · Confidence: 1_

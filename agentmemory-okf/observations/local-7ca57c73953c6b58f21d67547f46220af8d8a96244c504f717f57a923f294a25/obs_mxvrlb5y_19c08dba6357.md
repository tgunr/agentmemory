---
type: CommandRun
title: Inspect Hermes cron and email inbox triage state
description: Terminal listing of ~/.hermes/cron and search for inbox/triage artifacts
resource: agentmemory://observation/obs_mxvrlb5y_19c08dba6357
tags: ["cron scheduling", "email inbox triage", "lock files", "state persistence", "Hermes agent", "commandrun"]
timestamp: 2026-12-20T11:30:22.531885+00:00
source: agentmemory
session_id: local-7ca57c73953c6b58f21d67547f46220af8d8a96244c504f717f57a923f294a25
importance: 2
confidence: 1
---
# Summary

The command enumerated the Hermes cron directory and searched for inbox/triage-related files to understand the email triage setup. It revealed multiple cron lock files, per-job output logs, and several state files split between the cron directory and the home .hermes directory. This maps out how the inbox triage job is scheduled and persisted.

## Facts
- ~/.hermes/cron/ contains many .fire-*.lock lock files, plus .tick.lock and .jobs.lock
- Email triage artifacts exist under ~/.hermes/cron/: email-inbox-triage/ directory, email-inbox-triage.state.json, email-triage-lastrun, email-triage-state.json, and dispatch_held.json
- Matching state files also live in ~/.hermes/: email-triage-state.json, mail-triage-state.json, and email-triage-lastrun.txt (with a .bak variant)
- Search matched jobs.json backups: jobs.json.bak-20261215-okfworkdir, jobs.json.bak-disable-kilo-models, jobs.json.bak-disable-mail
- Cron output for job id a9b330e497a5 spans dates from 2026-11-26 through 2026-12-19, stored under ~/.hermes/cron/output/a9b330e497a5/
- Source code references found: ~/.hermes/hermes-agent/cron/inbox.py and ~/.hermes/hermes-agent/gateway/session_inbox.py
- Plugin catalog files exist: ~/.hermes/hermes-agent/plugin-catalog/inbox-sentinel.yaml and unified-inbox.yaml
- Whiteboard inbox path: ~/.hermes/plugin-data/whiteboard/inbox

## Concepts
- cron scheduling
- email inbox triage
- lock files
- state persistence
- Hermes agent

## Files
- `/Users/davec/.hermes/cron/email-inbox-triage.state.json`
- `/Users/davec/.hermes/cron/email-triage-state.json`
- `/Users/davec/.hermes/cron/email-triage-lastrun`
- `/Users/davec/.hermes/cron/dispatch_held.json`
- `/Users/davec/.hermes/email-triage-state.json`
- `/Users/davec/.hermes/mail-triage-state.json`
- `/Users/davec/.hermes/email-triage-lastrun.txt`
- `/Users/davec/.hermes/hermes-agent/cron/inbox.py`
- `/Users/davec/.hermes/hermes-agent/gateway/session_inbox.py`
- `/Users/davec/.hermes/hermes-agent/plugin-catalog/inbox-sentinel.yaml`
- `/Users/davec/.hermes/hermes-agent/plugin-catalog/unified-inbox.yaml`
- `/Users/davec/.hermes/plugin-data/whiteboard/inbox`

_Importance: 2 · Confidence: 1_

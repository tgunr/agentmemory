---
type: CommandRun
title: Listed Hermes cron directory and searched for triage/inbox files
description: Discovery of cron job state and email triage artifacts under ~/.hermes
resource: agentmemory://observation/obs_my0ncfoc_870b253851e9
tags: ["email triage", "cron job state", "inbox management", "Hermes agent", "commandrun"]
timestamp: 2026-12-23T21:30:20.892088+00:00
source: agentmemory
session_id: local-e73b1a14e49b74d34b77b14bc9c4114cefbb5860490d933e4962b17a8e51efa4
importance: 3
confidence: 1
---
# Summary

A cron-triggered command explored the Hermes cron directory and searched for triage/inbox-related files. It revealed multiple overlapping email triage state files, a cron-managed email-inbox-triage directory, and several inbox plugin definitions, indicating several triage mechanisms coexist.

## Facts
- Cron directory is ~/.hermes/cron/ with 44 entries, containing job lock files (.fire-*.lock), admissions/, deliveries.db, dispatch_held.json, and email-inbox-triage/ directory
- email-inbox-triage/ directory exists under ~/.hermes/cron/ with state file email-inbox-triage.state.json (1223 bytes, updated Dec 23 14:02)
- Additional triage state files at ~/.hermes/: email-triage-state.json (924 bytes, Dec 22 06:00), email-triage-lastrun (90 bytes, Dec 20 04:01), mail-triage-state.json
- Plugin data inbox location: ~/.hermes/plugin-data/whiteboard/inbox
- Relevant source files: ~/.hermes/hermes-agent/cron/inbox.py and session_inbox.py
- Plugin catalog entries: inbox-sentinel.yaml and unified-inbox.yaml

## Concepts
- email triage
- cron job state
- inbox management
- Hermes agent

## Files
- `~/.hermes/cron/`
- `~/.hermes/email-triage-state.json`
- `~/.hermes/mail-triage-state.json`
- `~/.hermes/hermes-agent/cron/inbox.py`

_Importance: 3 · Confidence: 1_

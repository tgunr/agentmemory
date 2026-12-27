---
type: CommandRun
title: Inspected Hermes scratch cache and triage state files
description: Terminal command listing ~/.hermes/cache/scratch/ and finding triage-related files under ~/.hermes
resource: agentmemory://observation/obs_my1lmtky_009fa3b178f1
tags: ["Hermes agent", "email triage", "state files", "cron task", "scratch cache", "commandrun"]
timestamp: 2026-12-24T13:30:12.418993+00:00
source: agentmemory
session_id: local-fab192e613ee4aae70104c0acd224cbd0b3139cb7ca8494d11afec7e74fb5394
importance: 3
confidence: 1
---
# Summary

A terminal command explored the Hermes agent's local state directory, listing the near-empty scratch cache and discovering multiple email/mail triage state files under ~/.hermes. The output reveals an active email triage automation setup with state files, a plugin catalog, skill directories, and install logs. This inspection likely served to verify or debug the triage agent's persisted state.

## Facts
- Command: ls -la ~/.hermes/cache/scratch/ 2>/dev/null | head -30; echo \"--- state files ---\"; find ~/.hermes -maxdepth 3 -name \"*triage*\" 2>/dev/null | head
- Exit code 0, no error, duration 715ms
- Task ID: cron:4146a8cc1cca:b7bbd7fcde284e80928180eee0157094
- Scratch cache contains only .last_prune (0 bytes, Dec 24 06:51)
- Found triage state files: email-triage-state.json, email-triage-lastrun.txt, mail-triage-state.json, and backups
- Found triage plugin catalog at ~/.hermes/hermes-agent/plugin-catalog/triage.yaml
- Found triage skills directories: skills/email/email-inbox-triage and skills/devops/reverse-proxy-triage
- Found triage log at ~/.hermes/logs/action-skills-install-clawhub-macos-memory-triage-dfb554d0.log

## Concepts
- Hermes agent
- email triage
- state files
- cron task
- scratch cache

## Files
- `~/.hermes/cache/scratch/.last_prune`
- `/Users/davec/.hermes/email-triage-state.json`
- `/Users/davec/.hermes/email-triage-lastrun.txt`
- `/Users/davec/.hermes/mail-triage-state.json`
- `/Users/davec/.hermes/hermes-agent/plugin-catalog/triage.yaml`
- `/Users/davec/.hermes/skills/email/email-inbox-triage`
- `/Users/davec/.hermes/logs/action-skills-install-clawhub-macos-memory-triage-dfb554d0.log`

_Importance: 3 · Confidence: 1_

---
type: CommandRun
title: Explored ~/.hermes/cron directory and triage state files
description: Terminal command listing cron lock files and triage-related state under ~/.hermes
resource: agentmemory://observation/obs_mxw4g2ca_ac44c8245c88
tags: ["cron state files", "email triage", "hermes agent", "triage state", "mail-triage-state.json", "commandrun"]
timestamp: 2026-12-20T17:30:12.826577+00:00
source: agentmemory
session_id: local-b0d5250a966c2cdf2b175df26dca6ae6215701465f14683da16b976e22e8e099
importance: 3
confidence: 1
---
# Summary

A terminal command explored the Hermes cron directory and triage-related state files under ~/.hermes. The output revealed numerous lock files in the cron directory and several triage state JSON files, log files, plugin catalog entries, and skill directories for email and devops triage. This indicates an active email/mail triage automation system with persisted state and scheduled tasks.

## Facts
- Command: ls -la ~/.hermes/cron/ | head -20 plus find for *triage* files, exit_code 0
- ~/.hermes/cron/ contains multiple .fire-*.lock files dated Aug-Dec 2026
- Triage state files found: email-triage-state.json, mail-triage-state.json, lastrun.txt, and backups
- Skill directories exist: skills/devops/reverse-proxy-triage and skills/email/email-inbox-triage
- Plugin catalog file present: hermes-agent/plugin-catalog/triage.yaml
- Log file present: logs/action-skills-install-clawhub-macos-memory-triage-dfb554d0.log

## Concepts
- cron state files
- email triage
- hermes agent
- triage state
- mail-triage-state.json

## Files
- `~/.hermes/cron/`
- `/Users/davec/.hermes/email-triage-state.json`
- `/Users/davec/.hermes/mail-triage-state.json`
- `/Users/davec/.hermes/hermes-agent/plugin-catalog/triage.yaml`
- `/Users/davec/.hermes/skills/email/email-inbox-triage`
- `/Users/davec/.hermes/skills/devops/reverse-proxy-triage`

_Importance: 3 · Confidence: 1_

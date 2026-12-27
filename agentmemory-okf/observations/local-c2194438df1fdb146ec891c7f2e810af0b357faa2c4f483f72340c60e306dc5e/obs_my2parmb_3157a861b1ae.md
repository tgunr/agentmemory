---
type: CommandRun
title: Explored Hermes cron cache and triage state files
description: Terminal listing of ~/.hermes directories and triage-related files
resource: agentmemory://observation/obs_my2parmb_3157a861b1ae
tags: ["Hermes triage state", "email triage", "cron lock files", "scratch cache", "commandrun"]
timestamp: 2026-12-25T08:00:34.643822+00:00
source: agentmemory
session_id: local-c2194438df1fdb146ec891c7f2e810af0b357faa2c4f483f72340c60e306dc5e
importance: 4
confidence: 1
---
# Summary

A terminal command listed the Hermes cron directory, cache scratch directory, and searched for triage/inbox state files. The output revealed lock files in cron, dated mail and billing logs in the scratch cache, and multiple triage state files plus skill/plugin directories, indicating an active email triage automation setup.

## Facts
- Terminal command ran with exit code 0 and no error, duration 512ms
- ~/.hermes/cron contains multiple .fire lock files dated Aug 2025 through Dec 2025
- ~/.hermes/cache/scratch contains bills.txt, gcp_billing.txt, mail logs for 2026-12-23 and 2026-12-24, parse_mail.py, sanoid_crit.txt, voipms.txt
- Found email-triage-state.json and mail-triage-state.json with .bak variants under ~/.hermes
- Plugin catalog at ~/.hermes/hermes-agent/plugin-catalog/triage.yaml found
- Skill directories exist: skills/email/email-inbox-triage and skills/devops/reverse-proxy-triage
- Task ID: cron:4146a8cc1cca:d6f482df14584e0b82c8064fd45df3f5

## Concepts
- Hermes triage state
- email triage
- cron lock files
- scratch cache

## Files
- `/Users/davec/.hermes/cron`
- `/Users/davec/.hermes/cache/scratch`
- `/Users/davec/.hermes/email-triage-state.json`
- `/Users/davec/.hermes/mail-triage-state.json`
- `/Users/davec/.hermes/hermes-agent/plugin-catalog/triage.yaml`
- `/Users/davec/.hermes/skills/email/email-inbox-triage`
- `/Users/davec/.hermes/skills/devops/reverse-proxy-triage`

_Importance: 4 · Confidence: 1_

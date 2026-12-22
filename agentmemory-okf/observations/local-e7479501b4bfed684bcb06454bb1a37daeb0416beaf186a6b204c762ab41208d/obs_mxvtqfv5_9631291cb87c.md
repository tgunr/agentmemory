---
type: discovery
title: Located email triage state, backups, and related skills in ~/.hermes
description: Terminal search of ~/.hermes for cron locks and triage/inbox state files on macOS
resource: agentmemory://observation/obs_mxvtqfv5_9631291cb87c
tags: ["email triage", "cron lock files", "state files and backups", "Hermes agent skills", "macOS filesystem", "discovery"]
timestamp: 2026-12-20T12:30:21.135501+00:00
source: agentmemory
session_id: local-e7479501b4bfed684bcb06454bb1a37daeb0416beaf186a6b204c762ab41208d
importance: 3
confidence: 1
---
# Summary

The command listed the cron directory and searched for triage/inbox state files under ~/.hermes, revealing a local email triage workflow with state files, backups, tests, and related skills. This establishes where triage state and scheduled cron locks live, useful for inspecting or resetting the email triage setup.

## Facts
- ~/.hermes/cron exists and contains many empty .fire-*.lock files with modification dates from Aug 2026 through Dec 2026
- Email triage state files found at /Users/davec/.hermes/email-triage-state.json, /Users/davec/.hermes/mail-triage-state.json, /Users/davec/.hermes/email-triage-lastrun.txt, and /Users/davec/.hermes/email-triage-lastrun.txt.bak
- Backup of mail triage state exists at /Users/davec/.hermes/mail-triage-state.json.bak-20261219
- A test for daily ops evening triage exists at /Users/davec/.hermes/plugins/personal-assistant/tests/test_daily_ops_evening_triage.py
- An email inbox triage skill is located at /Users/davec/.hermes/hermes-agent/skills/email/email-inbox-triage
- A triage plugin catalog entry exists at /Users/davec/.hermes/hermes-agent/plugin-catalog/triage.yaml
- An install log for a clawhub macOS memory triage skill exists at /Users/davec/.hermes/logs/action-skills-install-clawhub-macos-memory-triage-dfb554d0.log
- A reverse proxy triage skill exists at /Users/davec/.hermes/skills/devops/reverse-proxy-triage
- Home directory is /Users/davec on macOS; user account is davec with staff group membership

## Concepts
- email triage
- cron lock files
- state files and backups
- Hermes agent skills
- macOS filesystem

## Files
- `/Users/davec/.hermes/email-triage-state.json`
- `/Users/davec/.hermes/mail-triage-state.json`
- `/Users/davec/.hermes/mail-triage-state.json.bak-20261219`
- `/Users/davec/.hermes/email-triage-lastrun.txt`
- `/Users/davec/.hermes/email-triage-lastrun.txt.bak`
- `/Users/davec/.hermes/plugins/personal-assistant/tests/test_daily_ops_evening_triage.py`
- `/Users/davec/.hermes/hermes-agent/skills/email/email-inbox-triage`
- `/Users/davec/.hermes/hermes-agent/plugin-catalog/triage.yaml`
- `/Users/davec/.hermes/logs/action-skills-install-clawhub-macos-memory-triage-dfb554d0.log`
- `/Users/davec/.hermes/skills/devops/reverse-proxy-triage`
- `/Users/davec/.hermes/cron`

_Importance: 3 · Confidence: 1_

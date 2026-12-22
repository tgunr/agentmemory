---
type: CommandRun
title: Calendar tooling and config discovery scan
description: Terminal search for caldav/khal/gcal configs in hermes home
resource: agentmemory://observation/obs_mxwga9gx_591f2692bb59
tags: ["calendar integration", "dotfile discovery", "hermes cron", "caldav", "commandrun"]
timestamp: 2026-12-20T23:01:37.521187+00:00
source: agentmemory
session_id: local-c36081752970089c9872546d5bf0ef470267936876f60fb5687e3f7baabdde63
importance: 4
confidence: 1
---
# Summary

A discovery command was run to locate calendar integration tooling and configuration in the user's home directory. It found hermes cron state files but no caldav/calendar config matches, no gcalcli or khal installations, and only a hermes config backup plus Chrome directories. This suggests calendar integration is not currently configured via standard caldav/khal tooling.

## Facts
- Ran command to list calendar-related dotfiles: ~/.credentials, ~/.gcal, ~/.config/google*, ~/.config/gws*, ~/.config/khal, ~/.local/share/khal, ~/.hermes/*cal*, ~/.hermes/*google*
- Grep of ~/.hermes/config.yaml for caldav|calendar returned no matches
- which gcalcli khal returned nothing (tools not installed)
- Existing cron JSON files: dispatch_held.json, email-inbox-triage.state.json, email-triage-state.json, jobs.json under /home/davec/.hermes/cron/
- /home/davec/.config/google-chrome and google-chrome-for-testing directories exist
- /home/davec/.hermes/config.yaml.bak.localmodel.1788114773 backup file exists
- Exit code 0, duration 171ms, no error

## Concepts
- calendar integration
- dotfile discovery
- hermes cron
- caldav

## Files
- `/home/davec/.hermes/config.yaml`
- `/home/davec/.hermes/cron/dispatch_held.json`
- `/home/davec/.hermes/cron/email-inbox-triage.state.json`
- `/home/davec/.hermes/cron/email-triage-state.json`
- `/home/davec/.hermes/cron/jobs.json`
- `/home/davec/.config/google-chrome`

_Importance: 4 · Confidence: 1_

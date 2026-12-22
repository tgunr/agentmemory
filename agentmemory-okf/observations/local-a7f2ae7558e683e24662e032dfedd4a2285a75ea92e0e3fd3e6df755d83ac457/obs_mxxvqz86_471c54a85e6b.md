---
type: CommandRun
title: Discovered calendar plugins and hermes cron directory contents
description: Searched ~/.hermes and ~/.config for token/credential/calendar files
resource: agentmemory://observation/obs_mxxvqz86_471c54a85e6b
tags: ["calendar integration", "plugin catalog", "hermes-agent", "cron directory", "token discovery", "commandrun"]
timestamp: 2026-12-21T23:02:17.814494+00:00
source: agentmemory
session_id: local-a7f2ae7558e683e24662e032dfedd4a2285a75ea92e0e3fd3e6df755d83ac457
importance: 4
confidence: 1
---
# Summary

A terminal command searched for token, credentials, and calendar-related files under ~/.hermes and ~/.config, then listed the ~/.hermes/cron directory. The search surfaced two calendar plugin catalogs under the hermes-agent plugin directory and an Evolution system calendar source file. The cron directory contains various task databases and state files, indicating scheduled automation workloads.

## Facts
- Command: find ~/.hermes ~/.config -maxdepth 3 \( -name 'token.json' -o -name 'credentials.json' -o -name '*calendar*' \) 2>/dev/null | head -10; ls ~/.hermes/cron 2>/dev/null | head
- Found plugin-catalog file: /home/davec/.hermes/hermes-agent/plugin-catalog/yandex_calendar.yaml
- Found plugin-catalog file: /home/davec/.hermes/hermes-agent/plugin-catalog/calendar-agenda.yaml
- Found calendar source file: /home/davec/.config/evolution/sources/system-calendar.source
- ~/.hermes/cron directory contains: admissions, catch_up_occurrences, deliveries.db, dispatch_held.json, email-inbox-triage, email-inbox-triage.state.json, email-triage-lastrun, email-triage-state.json, executions.db, external-workers
- Exit code was 0 with no error output

## Concepts
- calendar integration
- plugin catalog
- hermes-agent
- cron directory
- token discovery

## Files
- `/home/davec/.hermes/hermes-agent/plugin-catalog/yandex_calendar.yaml`
- `/home/davec/.hermes/hermes-agent/plugin-catalog/calendar-agenda.yaml`
- `/home/davec/.config/evolution/sources/system-calendar.source`
- `/home/davec/.hermes/cron`

_Importance: 4 · Confidence: 1_

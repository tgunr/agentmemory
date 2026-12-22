---
type: CommandRun
title: remindctl add help and reminder info query
description: Terminal command showing remindctl CLI usage and reminder E1BB8528 details
resource: agentmemory://observation/obs_mxma8mkx_4136f877afa8
tags: ["remindctl CLI", "Reminders.app / EventKit integration", "DKIM DNS configuration", "DMARC policy", "commandrun"]
timestamp: 2026-12-13T20:14:41.745690+00:00
source: agentmemory
session_id: local-55d3234fa48db6d28adcd0ebcb955e51b7abbef55dd327698d1d3ae5493c9c06
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to display remindctl add command help and retrieve details for reminder E1BB8528-665C-412A-BEB7-FEC63399BDE8. The reminder concerns raising DKIM TTL for carltontc.com from 60s to 3600s and includes notes about Cloudflare DNS configuration, DKIM publishing, and DMARC setup status.

## Facts
- Tool: terminal, exit_code: 0, status: ok, duration_ms: 565
- Command ran: remindctl add --help and remindctl info E1BB8528-665C-412A-BEB7-FEC63399BDE8
- remindctl add options: --title, --list, --list-id, --due, --alarm, --location, --radius, --notes, --url, --repeat, --priority, --format, --leaving, --json, --plain, --quiet, --no-color, --no-input
- Reminder E1BB8528: Title "Raise DKIM TTL on carltontc.com (60s -> 3600s)", List: Systems, Status: open, Priority: medium, Due/Alarm: Oct 22, 2026 09:00
- Notes reference Cloudflare zone ad3f5e50c4294258b5bb7557c9a3a5a6, DKIM TXT record 824f2a7a37d177d4f93f4ce2258b7928 at TTL 60, DMARC record ce14f0346e43f2e17137c6257b94157a with p=none and no rua

## Concepts
- remindctl CLI
- Reminders.app / EventKit integration
- DKIM DNS configuration
- DMARC policy

_Importance: 5 · Confidence: 1_

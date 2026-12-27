---
type: CommandRun
title: List recent Gmail emails via Himalaya (excluding Hermes Agent)
description: Routine inbox search for emails after 2026-12-23
resource: agentmemory://observation/obs_my2l0krw_3c30c6c5e07b
tags: ["email CLI", "Himalaya", "inbox triage", "commandrun"]
timestamp: 2026-12-25T06:00:40.748409+00:00
source: agentmemory
session_id: local-23d62bf7fa372d39481ea186ff821bdd31102f66618e0d8fa75adcaca4eec9b6
importance: 2
confidence: 1
---
# Summary

Ran a Himalaya CLI search against Gmail All Mail for messages after Dec 23, 2026, excluding Hermes Agent subjects. The result is a routine inbox listing dominated by cron job notifications and promotional digests; no actionable errors surfaced.

## Facts
- Command: himalaya envelope search --account gmail -m "[Gmail]/All Mail" -s 60 'after 2026-12-23 and not subject "Hermes Agent"'
- Returned multiple emails dated 2026-12-24 to 2026-12-25
- Senders included Cron Daemon (syncoid-runner cleanup jobs), Ground News, Kilo, Quora Digest, MyMiniFactory, Plex, Termly, VEVOR, Nextdoor
- Some messages flagged with * (unread)
- Output truncated after ~14 rows

## Concepts
- email CLI
- Himalaya
- inbox triage

_Importance: 2 · Confidence: 1_

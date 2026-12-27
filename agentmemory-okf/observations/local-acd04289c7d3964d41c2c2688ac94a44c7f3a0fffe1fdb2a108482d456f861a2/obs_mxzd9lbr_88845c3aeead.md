---
type: CommandRun
title: Inspected cron jobs to surface Important-mail monitor
description: Terminal python3 command read /Users/davec/.hermes/cron/jobs.json and filtered for inbox-related jobs
resource: agentmemory://observation/obs_mxzd9lbr_88845c3aeead
tags: ["cron job scheduling", "email monitoring", "himalaya IMAP", "urgency classification", "commandrun"]
timestamp: 2026-12-23T00:00:25.911084+00:00
source: agentmemory
session_id: local-acd04289c7d3964d41c2c2688ac94a44c7f3a0fffe1fdb2a108482d456f861a2
importance: 5
confidence: 1
---
# Summary

A terminal command was run to dump and filter cron job definitions from a JSON file. It surfaced the Important-mail monitor job, which runs every 30 minutes and uses himalaya IMAP to scan email for urgent messages from manager/family or with deadlines, applying an urgency classifier and staying silent if nothing matches. This reveals how automated email triage is configured on this host.

## Facts
- Command: python3 heredoc loading /Users/davec/.hermes/cron/jobs.json, printing jobs whose prompt contains 'inbox', 'SIDE GIG', or 'needs a reply'
- Found job id 4146a8cc1cca named 'Important-mail monitor', schedule {'kind': 'cron', 'expr': '*/30 * * * *'}, enabled=True, last_run=None
- Job prompt: check user's inbox for new messages since last run; surface only mail needing a reply today, from manager/family, or mentioning a deadline; score with urgency classifier; respond [SILENT] if nothing clears the bar
- Mail source: himalaya IMAP v2.1.0 at /opt/homebrew/bin/himalaya, config in ~/.config/himalaya/config.toml; accounts include default = iCloud davec@mac.com and gmail (output truncated)
- Terminal exit_code 0, no error, duration 259 ms

## Concepts
- cron job scheduling
- email monitoring
- himalaya IMAP
- urgency classification

## Files
- `/Users/davec/.hermes/cron/jobs.json`
- `/opt/homebrew/bin/himalaya`
- `~/.config/himalaya/config.toml`

_Importance: 5 · Confidence: 1_

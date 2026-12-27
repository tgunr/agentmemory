---
type: CommandRun
title: Email inbox triage cron job found in hermes config
description: Searched ~/.hermes/cron/*.json for triage/inbox references
resource: agentmemory://observation/obs_my3v2zd6_aaf41a503c65
tags: ["cron job configuration", "email inbox triage", "himalaya IMAP", "Mail.app Envelope Index", "commandrun"]
timestamp: 2026-12-26T03:30:15.306829+00:00
source: agentmemory
session_id: local-d8230507a9598e6f39e3852ae9a39ef8a71931990606a9169d4e45a4b6708ea5
importance: 5
confidence: 1
---
# Summary

A terminal command searched the hermes cron configuration for triage/inbox references and discovered an email-inbox-triage job defined in jobs.json. The job uses himalaya IMAP (v2.1.0) as the primary mail source with two configured accounts, falling back to Mail.app's Envelope Index only on himalaya auth/connection failure. It filters for urgent messages requiring replies today, from manager/family, or mentioning deadlines, and outputs [SILENT] when nothing clears the urgency bar.

## Facts
- Command: grep -rn "triage\|inbox" ~/.hermes/cron/*.json 2>/dev/null | head -10; echo "==="; ls ~/.hermes/cron/state 2>/dev/null | head
- Found email-inbox-triage job in /Users/davec/.hermes/cron/jobs.json at lines 285, 287, 289
- Mail source: himalaya IMAP v2.1.0 at /opt/homebrew/bin/himalaya, accounts: default (iCloud davec@mac.com), gmail (davec@carltontc.com)
- Fallback: Mail.app local Envelope Index read-only if himalaya fails with auth/connection error
- Job surfaces mail needing reply today, from manager/family, or mentioning deadlines; uses urgency classifier; responds [SILENT] if nothing matches
- Task ID: cron:4146a8cc1cca:9c72877bf33a472d97d7e2d95a76d3d1; status ok, no error

## Concepts
- cron job configuration
- email inbox triage
- himalaya IMAP
- Mail.app Envelope Index

## Files
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 5 · Confidence: 1_

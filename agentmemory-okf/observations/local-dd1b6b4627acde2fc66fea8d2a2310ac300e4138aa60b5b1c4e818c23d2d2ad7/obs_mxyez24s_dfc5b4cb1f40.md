---
type: CommandRun
title: himalaya envelope list executed via terminal
description: Listed email envelopes from default account via himalaya CLI
resource: agentmemory://observation/obs_mxyez24s_dfc5b4cb1f40
tags: ["himalaya CLI", "email envelope listing", "cron job", "commandrun"]
timestamp: 2026-12-22T08:00:27.532493+00:00
source: agentmemory
session_id: local-dd1b6b4627acde2fc66fea8d2a2310ac300e4138aa60b5b1c4e818c23d2d2ad7
importance: 3
confidence: 1
---
# Summary

A terminal command ran the himalaya CLI to enumerate email envelopes from the default account, piping output through awk and sed to extract ID, flags, sender, date, and size fields. The command completed successfully in 1526ms and returned roughly 70 email entries spanning Dec 21-22, 2026. This appears to be a read-only email listing operation, likely part of a cron-based email processing workflow.

## Facts
- Command: cd /tmp; /opt/homebrew/bin/himalaya envelope list --account default --page-size 60 2>/dev/null | awk -F'┆' '{print $1\"|\"$2\"|\"$4\"|\"$5\"|\"$6}' | sed 's/│//g' | head -70
- Tool: terminal, duration_ms: 1526, status: ok, is_error: false
- Task ID: cron:4146a8cc1cca:5257ab9939af41d9b80be358061c7746
- Output contained email ID, flags, sender, date, and size columns for messages dated 2026-12-21 to 2026-12-22
- Sample senders included Amazon.com, root, Harbor Freight, davec@carltontc.com, Aikido Security, Prime Video, FedEx Delivery Manager

## Concepts
- himalaya CLI
- email envelope listing
- cron job

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_

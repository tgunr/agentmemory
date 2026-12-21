---
type: CommandRun
title: Himalaya envelope list rejects unsupported --folder flag
description: Terminal command executed via cron task
resource: agentmemory://observation/obs_mxwkivag_44b85a15484f
tags: ["himalaya CLI", "command-line argument validation", "cron task automation", "commandrun"]
timestamp: 2026-12-21T01:00:17.512536+00:00
source: agentmemory
session_id: local-3532813a88c1334014f274fbdfa6598e8d5bd122df50766ed4f8edb5651bb7b7
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list envelopes from the Gmail INBOX using himalaya CLI, but the --folder argument is not supported by the envelope list subcommand. The CLI returned an error stating the valid syntax only accepts --account <NAME>. Although the command produced an error, the shell exit code was 0 because stdout was piped to head.

## Facts
- Command: cd /tmp; /opt/homebrew/bin/himalaya envelope list --account gmail --folder INBOX --page-size 25 2>&1 | head -60
- Error: unexpected argument '--folder' found
- Correct usage per error output: himalaya envelope list --account <NAME>
- Shell exit code was 0 because stdout was piped to head
- Task ID: cron:4146a8cc1cca:657df174ac9d419bb680510c2a79bee6
- Account targeted: gmail

## Concepts
- himalaya CLI
- command-line argument validation
- cron task automation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_

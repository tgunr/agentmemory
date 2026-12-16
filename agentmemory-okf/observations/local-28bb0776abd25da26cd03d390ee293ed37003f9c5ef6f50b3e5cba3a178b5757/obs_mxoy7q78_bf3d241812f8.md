---
type: CommandRun
title: Search Gmail envelopes via Himalaya
description: Running terminal command to list recent emails
resource: agentmemory://observation/obs_mxoy7q78_bf3d241812f8
tags: ["CLI email client", "himalaya", "envelope search", "JSON output", "commandrun"]
timestamp: 2026-12-15T17:01:22.916222+00:00
source: agentmemory
session_id: local-28bb0776abd25da26cd03d390ee293ed37003f9c5ef6f50b3e5cba3a178b5757
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command using the Himalaya CLI to search for Gmail envelopes received after 2026-12-14. The command returned a JSON list of recent email metadata including subjects, senders, and dates.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope search --account gmail --page-size 50 --json "after 2026-12-14"
- Results include emails from Atlassian, Nextdoor, Total Phase, and Atomm
- Emails were sent to davec@polymicro.net and davec@carltontc.com

## Concepts
- CLI email client
- himalaya
- envelope search
- JSON output

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_

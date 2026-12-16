---
type: CommandRun
title: Search Gmail envelopes via Himalaya
description: Running terminal command to fetch recent emails
resource: agentmemory://observation/obs_mxp1fs7u_bd97b0279b4a
tags: ["CLI email client", "himalaya", "JSON output parsing", "commandrun"]
timestamp: 2026-12-15T18:31:37.626129+00:00
source: agentmemory
session_id: local-eb68aa9046af4c36029cbe4f36b403a28f10de83580417e40b554850a8171b1b
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command using the Himalaya CLI to search for Gmail messages received after 2026-12-14. The output provides a JSON list of recent email metadata such as IDs, subjects, senders, and timestamps.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope search --account gmail --page-size 50 --json "after 2026-12-14"
- Retrieved multiple email envelopes including subjects: "Ready to unify Dev and Ops?", "Termination of Workbench Account Access", "Re: Hermes Agent", and "Alias probe from iCloud"
- Email accounts involved: gmail, apple.com, mac.com, carltontc.com, polymicro.net, nextdoor.com, atlassian.net

## Concepts
- CLI email client
- himalaya
- JSON output parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_

---
type: CommandRun
title: Himalaya envelope list help retrieved
description: Terminal command ran himalaya envelope list --help successfully
resource: agentmemory://observation/obs_mxzufzl4_409499ac863a
tags: ["Himalaya CLI", "mail envelope listing", "command help", "commandrun"]
timestamp: 2026-12-23T08:01:17.800632+00:00
source: agentmemory
session_id: local-1c2561cc90bb1d325ed92219d14bb90c085b1b0fe4eb5aced5572ade8b30f7ca
importance: 2
confidence: 1
---
# Summary

The agent queried the help output for the himalaya envelope list command to understand available mailbox paging and formatting options. This supports later correct usage of the CLI for listing mail.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help
- Exit code 0 and no error; output listed envelope list usage and options.
- Envelopes are ordered by date descending, most recent first; use envelope search to filter or sort.
- Options include -m/--mailbox, -p/--page (default 1), -s/--page-size (merged envelope.list.page-size config, else 25), -w/--max-width, -r/--recipient, --has-attachment, and -c/--config with HIMALAYA_CONFIG.

## Concepts
- Himalaya CLI
- mail envelope listing
- command help

_Importance: 2 · Confidence: 1_

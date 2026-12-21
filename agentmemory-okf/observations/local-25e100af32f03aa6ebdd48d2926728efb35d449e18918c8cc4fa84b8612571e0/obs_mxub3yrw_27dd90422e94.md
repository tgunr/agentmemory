---
type: CommandRun
title: Ran himalaya envelope list --help
description: Inspected CLI help for listing email envelopes
resource: agentmemory://observation/obs_mxub3yrw_27dd90422e94
tags: ["CLI help", "himalaya email client", "envelope list", "commandrun"]
timestamp: 2026-12-19T11:01:13.292553+00:00
source: agentmemory
session_id: local-25e100af32f03aa6ebdd48d2926728efb35d449e18918c8cc4fa84b8612571e0
importance: 3
confidence: 1
---
# Summary

The agent ran the himalaya envelope list --help command to inspect CLI options for listing email envelopes. The command succeeded and revealed supported flags such as mailbox, pagination, max width, recipient rendering, and attachment population. This matters for understanding how to query and display envelopes in the himalaya email client.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --help 2>&1 | head -40
- Exit code 0, status ok, duration 501ms
- himalaya envelope list lists envelopes for the active account, ordered by date descending
- Options include -m/--mailbox, -p/--page, -s/--page-size, -w/--max-width, -r/--recipient, --has-attachment, -c/--config
- Default page-size fallback is 25 when config is unset

## Concepts
- CLI help
- himalaya email client
- envelope list

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_

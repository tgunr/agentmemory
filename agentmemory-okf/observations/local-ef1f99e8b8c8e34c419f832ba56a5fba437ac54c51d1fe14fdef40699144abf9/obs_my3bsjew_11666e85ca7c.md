---
type: CommandRun
title: Himalaya email envelope list retrieved and filtered
description: Terminal command listing recent emails with marketing senders excluded
resource: agentmemory://observation/obs_my3bsjew_11666e85ca7c
tags: ["email envelope listing", "himalaya CLI", "grep sender filtering", "commandrun"]
timestamp: 2026-12-25T18:30:15.368575+00:00
source: agentmemory
session_id: local-ef1f99e8b8c8e34c419f832ba56a5fba437ac54c51d1fe14fdef40699144abf9
importance: 4
confidence: 1
---
# Summary

A terminal command used himalaya to list email envelopes from the default account, filtering out known marketing and newsletter senders via grep, then displaying the 40 most recent messages. The command completed successfully with a table of email IDs, subjects, senders, dates, and sizes.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 60
- Command piped through grep -v to exclude senders: VEVOR, Etsy, ReciMe, BackerPilot, CoBacker, Nail Gun, Atomm, EasyBacker, O'Reilly, Tiiny, Conservative, Product Hunt, Robinhood, Harbor Freight, Tractor Supply, NexusTrade, HOZO, KSGadgets, Northridge
- Output truncated at tail -40, showing emails dated 2026-12-25 from USAA, Kickstargogo, No Grid Survival Projects, Graphiqly, We the People Convention, davec@carltontc.com, Fidelity Investments, Chase
- Status: ok, is_error: false, duration_ms: 1280, task_id: cron:4146a8cc1cca:ee24db19871a4ca68d6f480cff538c60

## Concepts
- email envelope listing
- himalaya CLI
- grep sender filtering

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_

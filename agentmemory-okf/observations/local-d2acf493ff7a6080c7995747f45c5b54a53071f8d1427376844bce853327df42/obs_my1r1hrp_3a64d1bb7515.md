---
type: CommandRun
title: Himalaya envelope list (default account)
description: Routine inbox listing via terminal, page-size 150, output truncated to 60 lines
resource: agentmemory://observation/obs_my1r1hrp_3a64d1bb7515
tags: ["email triage", "himalaya CLI", "inbox listing", "commandrun"]
timestamp: 2026-12-24T16:01:35.029434+00:00
source: agentmemory
session_id: local-d2acf493ff7a6080c7995747f45c5b54a53071f8d1427376844bce853327df42
importance: 2
confidence: 1
---
# Summary

Ran a routine himalaya inbox listing for the default account with a 150-message page size, capturing only the first 60 lines of output. The visible portion shows recent December 24, 2026 promotional, transactional, and newsletter emails with no errors. Full inbox contents beyond the truncated view were not captured.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 150, piped through sed -n 1,60p
- Status ok, no error, duration 1458 ms
- Output shows recent emails dated 2026-12-24 from senders including USAA, T-Mobile, Product Hunt, Kickstargogo, ROCKLER, SpeTool, DX Engineering, Conservative HQ, Cindy Gallop, EasyBacker, No Grid Survival Projects
- Visible message IDs range from 370169 down to at least 370156; table truncated before full 150-message page

## Concepts
- email triage
- himalaya CLI
- inbox listing

_Importance: 2 · Confidence: 1_

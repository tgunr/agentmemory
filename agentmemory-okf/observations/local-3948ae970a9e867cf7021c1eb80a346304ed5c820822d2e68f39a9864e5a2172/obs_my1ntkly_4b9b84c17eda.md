---
type: CommandRun
title: Himalaya email sender search (filtered)
description: Search emails after 2026-11-24, extract unique senders excluding known noise
resource: agentmemory://observation/obs_my1ntkly_4b9b84c17eda
tags: ["email triage", "Himalaya CLI", "inbox filtering", "commandrun"]
timestamp: 2026-12-24T14:31:26.614960+00:00
source: agentmemory
session_id: local-3948ae970a9e867cf7021c1eb80a346304ed5c820822d2e68f39a9864e5a2172
importance: 2
confidence: 1
---
# Summary

Ran a Himalaya email search for envelopes after 2026-11-24, extracted unique sender names, and filtered out ~60 known promotional/newsletter senders. The remaining senders include Apple, Atomm, Cloudflare, Costco Wholesale, Gridfinity Generator, History Facts, Melvin (Capital of One), Nail Gun Depot, Tom Bills, Willis Animal Hospital, davec@carltontc.com, and root.

## Facts
- Command: himalaya envelope search --account default --page-size 100 "after 2026-11-24 order by date desc"
- Filtered senders returned: Apple, Atomm, Cloudflare, Costco Wholesale, Gridfinity Generator, History Facts, Melvin (Capital of One), Nail Gun Depot, Tom Bills, Willis Animal Hospital, davec@carltontc.com, root
- Excluded many known promotional/newsletter senders via grep -viE filter
- Exit code 0, no error, duration 2511ms

## Concepts
- email triage
- Himalaya CLI
- inbox filtering

_Importance: 2 · Confidence: 1_

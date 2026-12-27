---
type: CommandRun
title: himalaya envelope list --folder flag unsupported
description: Terminal command listing email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mxymi67h_f6bd6363f7c0
tags: ["himalaya CLI", "email envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T11:31:16.589981+00:00
source: agentmemory
session_id: local-dea1310f72e43336f462f1e5b099633e2862eae3624ad05b96e1041d6652de4b
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list Gmail All Mail envelopes using himalaya with an unsupported --folder flag, which returned a usage error. The fallback query against the default account succeeded, displaying recent envelope metadata including a TikTok Shop order confirmation and syncoid-runner cron job emails from a Proxmox host.

## Facts
- Command attempted: export PATH=/opt/homebrew/bin:$PATH; himalaya envelope list --account gmail --folder "[Gmail]/All Mail" --page-size 6 piped to head
- Gmail account listing failed: error: unexpected argument '--folder' found
- Correct usage per CLI help: himalaya envelope list --account <NAME>
- Fallback command himalaya envelope list --account default --page-size 4 succeeded with exit code 0
- Default inbox showed 4 envelopes: TikTok Shop order confirmation (69.43 KiB) and 3 syncoid-runner cron emails from davec@carltondc.com
- Cron emails dated 2026-12-22 04:00-06:00 for datasets beta/ai, alpha/data, alpha/sources

## Concepts
- himalaya CLI
- email envelope listing
- terminal command execution

_Importance: 4 · Confidence: 1_

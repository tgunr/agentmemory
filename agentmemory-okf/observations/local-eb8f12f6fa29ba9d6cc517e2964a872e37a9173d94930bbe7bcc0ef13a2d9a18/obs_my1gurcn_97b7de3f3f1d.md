---
type: CommandRun
title: Amazon orders fetched via amazon-orders CLI
description: Ran amazon-orders list to retrieve order history JSON
resource: agentmemory://observation/obs_my1gurcn_97b7de3f3f1d
tags: ["amazon-orders CLI", "order data extraction", "terminal command execution", "commandrun"]
timestamp: 2026-12-24T11:16:24.695012+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 4
confidence: 1
---
# Summary

Executed the amazon-orders CLI tool to list Amazon orders, saving raw JSON to /tmp/amazon_orders_p1.json. A Python snippet parsed the output to confirm 20 orders were retrieved across 2 pages with more pages available, spanning dates from December 21, 2026 back to November 7, 2026. The command completed successfully with exit code 0.

## Facts
- Command: ~/.venvs/amazon-access/bin/amazon-orders list --limit 100 --json --headless > /tmp/amazon_orders_p1.json 2>/tmp/amazon_orders_p1.err
- Exit code: 0, no error
- Fetched 20 orders across 2 pages, has_more: True
- Newest order date: 2026-12-21, oldest: 2026-11-07
- Output saved to /tmp/amazon_orders_p1.json, errors to /tmp/amazon_orders_p1.err
- Command was flagged for heredoc script execution and auto-approved via saved 'always' approval

## Concepts
- amazon-orders CLI
- order data extraction
- terminal command execution

## Files
- `/tmp/amazon_orders_p1.json`
- `/tmp/amazon_orders_p1.err`

_Importance: 4 · Confidence: 1_

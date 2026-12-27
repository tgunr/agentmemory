---
type: CommandRun
title: Amazon orders export failed because limit 300 exceeds CLI maximum 100
description: Terminal command attempted to download Amazon orders as JSON and parse the result
resource: agentmemory://observation/obs_my1gtcvv_16b59c121fc4
tags: ["amazon-orders CLI", "CLI pagination limit", "JSON output parsing", "shell redirection", "Python json.load", "commandrun"]
timestamp: 2026-12-24T11:15:19.291410+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 2
confidence: 1
---
# Summary

A terminal command tried to export Amazon orders as JSON using a limit of 300. The CLI rejected the limit because it permits only 1 to 100, leaving an empty JSON file and causing a Python parse error; the export needs a valid limit and pagination to retrieve multiple orders.

## Facts
- The command used ~/.venvs/amazon-access/bin/amazon-orders list --limit 300 --json --headless and redirected stdout to /tmp/amazon_orders_all.json and stderr to /tmp/amazon_orders_all.err.
- The amazon-orders CLI exited with code 1 and reported "limit must be between 1 and 100".
- /tmp/amazon_orders_all.json was 0 bytes, so the follow-up Python json.load call raised JSONDecodeError: Expecting value: line 1 column 1 (char 0).
- The terminal command was auto-approved by a prior always approval even though a script execution via heredoc was flagged.

## Concepts
- amazon-orders CLI
- CLI pagination limit
- JSON output parsing
- shell redirection
- Python json.load

## Files
- `/tmp/amazon_orders_all.json`
- `/tmp/amazon_orders_all.err`

_Importance: 2 · Confidence: 1_

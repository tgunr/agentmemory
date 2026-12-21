---
type: CommandRun
title: Amazon product search via AppleScript
description: Terminal executed osascript to search powder coating products on Amazon
resource: agentmemory://observation/obs_mxuxagxd_6a4124b15914
tags: ["AppleScript automation", "Amazon product search", "terminal command execution", "JSON parsing", "commandrun"]
timestamp: 2026-12-19T21:22:08.305474+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 4
confidence: 1
---
# Summary

A terminal command ran an AppleScript to search Amazon for powder coating products, piping JSON output through Python for formatted display. The search returned results including various powder coating paint sets, metallic acrylics, and color powders with ASINs, prices, and ratings. The osascript execution required explicit user approval before running.

## Facts
- Tool: terminal, command: osascript /tmp/amz-search.applescript piped to python3 JSON formatter
- Duration: 52906 ms, status: ok, no error
- Device: user, command required explicit user approval for osascript execution
- Search results included powder coating kits and paints (GOODTAKE brand), metallic acrylic paint set, and color run powder
- Observed ASINs: B0FZJRRGRJ, B0F47L71B4, B0FZQ5NBM8, B0DF54X7G5, B0CWR52X1X, B0F4848JQL, B0FSRMV6TF, B0F475TGJG, B0FZFQW197
- Prices ranged from $25.99 to $99.99; some entries had missing ratings

## Concepts
- AppleScript automation
- Amazon product search
- terminal command execution
- JSON parsing

## Files
- `/tmp/amz-search.applescript`

_Importance: 4 · Confidence: 1_

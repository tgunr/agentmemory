---
type: CommandRun
title: Read Hermes cache scratch message files
description: terminal head of d.txt and g.txt showing message metadata tables
resource: agentmemory://observation/obs_mxwt3l5r_9874dd3c9bd8
tags: ["terminal command", "Hermes cache scratch files", "message metadata table", "commandrun"]
timestamp: 2026-12-21T05:00:21.087397+00:00
source: agentmemory
session_id: local-715e281d1d1f07d6f2fee558a2067f39086af1f7eb0539d706a42a7a01b68041
importance: 3
confidence: 1
---
# Summary

A terminal command read the first 1200 bytes of two Hermes cache scratch files (~/.hermes/cache/scratch/d.txt and ~/.hermes/cache/scratch/g.txt). Both files contain structured message metadata tables with columns for ID, FLAGS, SUBJECT, FROM, DATE, and SIZE, suggesting cached email or message listing data. The command completed successfully with no errors.

## Facts
- Command: head -c 1200 ~/.hermes/cache/scratch/d.txt; echo; echo "=== G ==="; head -c 1200 ~/.hermes/cache/scratch/g.txt
- Tool: terminal, exit_code: 0, status: ok, no error
- Output contains table headers: ID, FLAGS, SUBJECT, FROM, DATE, SIZE for both d.txt and g.txt
- Files separated by "=== G ===" marker in output
- Task ID: cron:4146a8cc1cca:6ed585e85cde42cca6e8393e5f9f86f6

## Concepts
- terminal command
- Hermes cache scratch files
- message metadata table

## Files
- `~/.hermes/cache/scratch/d.txt`
- `~/.hermes/cache/scratch/g.txt`

_Importance: 3 · Confidence: 1_

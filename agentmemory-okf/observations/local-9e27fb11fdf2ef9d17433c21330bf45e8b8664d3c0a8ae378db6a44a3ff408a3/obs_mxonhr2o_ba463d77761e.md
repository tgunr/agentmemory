---
type: CommandRun
title: List email envelopes via Himalaya
description: Querying default and gmail accounts
resource: agentmemory://observation/obs_mxonhr2o_ba463d77761e
tags: ["CLI email client", "security alert", "himalaya envelope list", "JSON output", "commandrun"]
timestamp: 2026-12-15T12:01:14.832093+00:00
source: agentmemory
session_id: local-9e27fb11fdf2ef9d17433c21330bf45e8b8664d3c0a8ae378db6a44a3ff408a3
importance: 6
confidence: 1
---
# Summary

The user executed terminal commands to list recent email envelopes from both 'default' and 'gmail' accounts using the himalaya CLI. The output reveals critical security notifications from GitGuardian and Hugging Face that require investigation.

## Facts
- Command used: himalaya envelope list --account [default|gmail] --page-size 15 --json
- Found security alert from GitGuardian: "Secret detected in tgunr/agentmemory"
- Found security alerts from Hugging Face regarding expired tokens
- Output truncated using head -c 12000 for brevity

## Concepts
- CLI email client
- security alert
- himalaya envelope list
- JSON output

## Files
- `tgunr/agentmemory`

_Importance: 6 · Confidence: 1_

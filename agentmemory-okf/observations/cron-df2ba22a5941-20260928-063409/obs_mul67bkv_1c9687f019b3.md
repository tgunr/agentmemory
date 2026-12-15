---
type: Error
title: Terminal command blocked by security scan
description: Attempted to search agent memory via curl with sensitive environment variable
resource: agentmemory://observation/obs_mul67bkv_1c9687f019b3
tags: ["security scan", "command injection prevention", "environment variable extraction", "Tirith security engine", "error"]
timestamp: 2026-09-28T11:34:49.179628+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260928_063409
importance: 6
confidence: 1
---
# Summary

The agent tried to query the agent memory service using a secret retrieved from a local .env file. The terminal execution was intercepted and blocked by a high-severity security scan because the command structure appeared suspicious/ambiguous.

## Facts
- Command attempted to extract AGENTMEMORY_SECRET from ~/.agentmemory/.env
- Command attempted to perform a POST request to http://127.0.0.1:3111/agentmemory/search
- Security engine (Tirith) blocked the command due to an ambiguous execution-wrapper chain and sensitive upload shape
- Error suggests setting approvals.cron_mode: approve in config.yaml to allow such commands in cron jobs

## Concepts
- security scan
- command injection prevention
- environment variable extraction
- Tirith security engine

## Files
- `~/.agentmemory/.env`

_Importance: 6 · Confidence: 1_

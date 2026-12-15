---
type: Error
title: Command blocked by security scan
description: Attempted multi-curl search verification via terminal
resource: agentmemory://observation/obs_mup9hbsz_41772ac4d2df
tags: ["security scanning", "command injection prevention", "secret management", "Tirith security", "error"]
timestamp: 2026-10-01T08:17:39.584199+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20261001_031701
importance: 7
confidence: 1
---
# Summary

The terminal command was intercepted and blocked by a security layer (Tirith) because it attempted to handle a secret and perform multiple network requests in a single complex chain. The system flagged this as a potential sensitive upload risk and refused to execute the command.

## Facts
- Command attempted to extract AGENTMEMORY_SECRET from ~/.agentmemory/.env
- Command attempted POST requests to http://127.0.0.1:3111/agentmemory/search for 'kilo' and 'hermes' sources
- Tirith security scanner blocked execution due to ambiguous execution-wrapper chain and sensitive upload shape
- Exit code: -1

## Concepts
- security scanning
- command injection prevention
- secret management
- Tirith security

## Files
- `~/.agentmemory/.env`

_Importance: 7 · Confidence: 1_

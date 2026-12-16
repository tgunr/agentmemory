---
type: CommandRun
title: Search email envelopes for security alerts
description: Using himalaya CLI to filter messages from security providers
resource: agentmemory://observation/obs_mxp1gw17_efc1d76d30e1
tags: ["email envelope search", "security alert", "secret detection", "token expiration", "commandrun"]
timestamp: 2026-12-15T18:32:29.227108+00:00
source: agentmemory
session_id: local-eb68aa9046af4c36029cbe4f36b403a28f10de83580417e40b554850a8171b1b
importance: 6
confidence: 1
---
# Summary

The user executed a terminal command via the himalaya CLI to search for specific security-related emails. The search returned critical notifications regarding a secret leak in agentmemory and expired Hugging Face tokens.

## Facts
- GitGuardian reported a secret detected in tgunr/agentmemory
- Hugging Face issued multiple security alerts regarding expired tokens
- Search criteria: after 2026-12-14 and from GitGuardian, HuggingFace, Discord, Iadworkbench, or Atlassian

## Concepts
- email envelope search
- security alert
- secret detection
- token expiration

## Files
- `tgunr/agentmemory`

_Importance: 6 · Confidence: 1_

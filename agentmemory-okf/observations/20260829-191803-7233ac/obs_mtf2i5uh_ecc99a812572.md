---
type: Search
title: quick_command handling in gateway/run.py
description: Searched for "quick_command" in /Users/davec/.hermes/hermes-agent/gateway/run.py
resource: agentmemory://observation/obs_mtf2i5uh_ecc99a812572
tags: ["quick commands", "alias expansion", "slash command dispatch", "admin access control", "search"]
timestamp: 2026-08-30T00:24:57.110454+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

Search located two quick-command code paths in run.py: an early alias-expansion block that rewrites events so alias targets reach their handlers, and a later dispatch block handling exec-type commands with slash-access policy enforcement. Both read quick_commands from config and support dict/attribute access.

## Facts
- 54 total matches in gateway/run.py
- Lines 17924-17944: alias-type quick commands expanded before built-in dispatch; only fires when typed command is not already known (_cmd_def is None); rewrites event.text to target + user args
- Lines 18398-18421+: user-defined quick commands bypass agent loop; applies _check_slash_access admin/user policy to raw typed name (#44727)
- exec-type quick commands retrieve "command" field and substitute $1/$@ placeholders with user args
- quick_commands sourced from self.config (dict or attribute), defaulting to {}

## Concepts
- quick commands
- alias expansion
- slash command dispatch
- admin access control

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 5 · Confidence: 1_

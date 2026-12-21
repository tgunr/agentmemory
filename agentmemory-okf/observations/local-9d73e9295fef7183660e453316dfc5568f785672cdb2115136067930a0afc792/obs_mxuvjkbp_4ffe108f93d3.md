---
type: CommandRun
title: amazon-orders list fails: no stored Amazon session
description: CLI returned error code session-expired with exit status 3
resource: agentmemory://observation/obs_mxuvjkbp_4ffe108f93d3
tags: ["amazon-orders CLI", "session-expired authentication error", "amazon-access login", "PIPESTATUS exit code handling", "commandrun"]
timestamp: 2026-12-19T20:33:13.381734+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 4
confidence: 1
---
# Summary

The amazon-orders CLI was invoked to list the five most recent orders as JSON, but it failed immediately with a session-expired error stating that no stored Amazon session exists. The fix is to run `amazon-access login` before retrying the order listing. This blocks any downstream order-processing work that depends on the amazon-access CLI.

## Facts
- Command: ~/.venvs/amazon-access/bin/amazon-orders list --limit 5 --json 2>&1 | tail -60
- Tool output: {"error": {"code": "session-expired", "message": "no stored Amazon session; run `amazon-access login`"}}
- Pipeline exit status was 3 (reported via echo exit=${PIPESTATUS[0]})
- Tool wrapper reported exit_code 0, is_error false, duration 852ms; timeout was 240s
- No Amazon session credentials are stored for the amazon-access virtualenv

## Concepts
- amazon-orders CLI
- session-expired authentication error
- amazon-access login
- PIPESTATUS exit code handling

## Files
- `~/.venvs/amazon-access/bin/amazon-orders`

_Importance: 4 · Confidence: 1_

---
type: CommandRun
title: Diff confirmed config changes add token-audit skill command
description: Comparing live config vs dry-run config
resource: agentmemory://observation/obs_muqj8l21_256d337dd06f
tags: ["config diff", "token audit", "skill command registration", "commandrun"]
timestamp: 2026-10-02T05:38:34.007914+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 4
confidence: 1
---
# Summary

A diff between the live config (~/.hermes/config.yaml) and the dry-run config (/tmp/cfg-dryrun.yaml) confirmed that the dry-run adds a new token-audit exec skill command. This command invokes a Python token audit script to display per-request token overhead breakdown. The files differ as expected, indicating the dry-run change is present and ready to apply.

## Facts
- Diff shows 5 lines added to dry-run config at line 958
- Added entry: token-audit with args_hint '[count]', type exec
- Command runs python3 ~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/token_audit.py "$@"
- Description: Show per-request token overhead (schemas vs system prompt vs conversation)
- Exit code 1 indicates files differ as expected

## Concepts
- config diff
- token audit
- skill command registration

## Files
- `~/.hermes/config.yaml`
- `/tmp/cfg-dryrun.yaml`

_Importance: 4 · Confidence: 1_

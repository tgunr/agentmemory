---
type: CommandRun
title: Git state inspection command blocked by hardline blocklist
description: Attempted to check git branch/tracking/ahead-behind in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mt5igrjx_7321fdfc7e43
tags: ["command blocklist", "git state inspection", "blocked script recovery", "commandrun"]
timestamp: 2026-08-23T07:54:04.024553+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 3
confidence: 1
---
# Summary

A terminal command intended to inspect the final git state of the hermes-agent repository was blocked before execution because the inline payload triggered a hardline blocklist. The script was persisted to a blocked-scripts cache file for manual execution outside the agent. No git state was actually read or modified.

## Facts
- Command tried to print checked-out branch, tracking branch, behind/ahead counts vs origin/main, parked_branch_strategy config, tgpush alias, and working tree path
- Working directory target: ~/.hermes/hermes-agent, branch expected: tg-main
- Exit code: -1, status: blocked
- Block reason: oversized/unparseable inline command payload on unconditional blocklist
- Blocked script saved to: /Users/davec/.hermes/cache/blocked-scripts/blocked-1787471644-1151c79c.sh
- Recovery: run terminal(command=\"bash /Users/davec/.hermes/cache/blocked-scripts/blocked-1787471644-1151c79c.sh\") outside inline execution

## Concepts
- command blocklist
- git state inspection
- blocked script recovery

## Files
- `/Users/davec/.hermes/cache/blocked-scripts/blocked-1787471644-1151c79c.sh`
- `~/.hermes/hermes-agent`
- `~/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_

---
type: CommandRun
title: Git alias tgpush setup blocked by hardline blocklist
description: Terminal command to configure and dry-run a git alias in ~/.hermes/hermes-agent was rejected as an oversized inline payload
resource: agentmemory://observation/obs_mt5ifykm_dc266f1f766a
tags: ["git alias", "git config alias.tgpush", "git dry-run push", "hardline blocklist", "terminal command parser limit", "hermes-agent", "commandrun"]
timestamp: 2026-08-23T07:53:26.466690+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 3
confidence: 1
---
# Summary

An attempt to configure and dry-run a git alias named tgpush in the hermes-agent repository was rejected by a hardline command blocklist because the inline payload was oversized/unparseable. The block concerns payload formatting rather than the git operation, so the command was saved to a script for a separate execution path. This matters because the alias setup remains pending until the saved script is run manually or via the documented recovery call.

## Facts
- The terminal command was blocked with exit_code -1 and status "blocked" by a hardline blocklist for an oversized/unparseable inline command payload (heredoc or giant one-liner), not for the underlying operation.
- The block is unconditional and not bypassable via --yolo, /yolo, approvals.mode=off, or cron approve mode; the command must not be retried inline.
- The full command was saved to /Users/davec/.hermes/cache/blocked-scripts/blocked-1787471606-b320ef90.sh; recovery is to run terminal(command="bash /Users/davec/.hermes/cache/blocked-scripts/blocked-1787471606-b320ef90.sh") or execute it manually in a terminal outside the agent.
- Intended work: in ~/.hermes/hermes-agent set git config alias.tgpush to "push tg tg-main:main", verify with git config --get, test with git tgpush --dry-run, then report current branch (tg-main), upstream tracking, counts from git rev-list --count for tg-main..origin/main and origin/main..tg-main, parked_branch_strategy from ~/.hermes/config.yaml, and that desktop launches from the working tree.
- The blocked response contained empty output and an error string explaining the parser limit.

## Concepts
- git alias
- git config alias.tgpush
- git dry-run push
- hardline blocklist
- terminal command parser limit
- hermes-agent

## Files
- `/Users/davec/.hermes/cache/blocked-scripts/blocked-1787471606-b320ef90.sh`

_Importance: 3 · Confidence: 1_

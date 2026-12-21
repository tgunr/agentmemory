---
type: Observation
title: shell-command-patterns skill viewed
description: post_tool_call hook output for skill_view tool
resource: agentmemory://observation/obs_mx90mf7u_6b119cbe24a1
tags: ["shell-command-patterns", "terminal hardline blocklist", "script file recovery", "non-interactive shell execution", "observation"]
timestamp: 2026-12-04T13:24:28.938606+00:00
source: agentmemory
session_id: 20261204_072416_cf42d2
importance: 4
confidence: 1
---
# Summary

The agent viewed the shell-command-patterns skill documentation, which describes the terminal tool's hardline blocklist for oversized inline commands and the reliable recovery method of writing scripts to files before executing them via bash. It also covers safety rules for repro scripts, including avoiding rc file sourcing, using non-interactive shells, auditing unintended side effects, and the lack of cross-call shell state persistence.

## Facts
- Tool skill_view returned skill "shell-command-patterns" successfully
- Terminal tool has a hardline blocklist rejecting oversized or malformed inline command payloads
- Blocked scripts are saved to /Users/davec/.hermes/cache/blocked-scripts/blocked-<ts>-<hash>.sh
- Recovery: write command to a file with write_file, then execute with terminal(command="bash /tmp/diag.sh")
- Do not source ~/.zshrc, .bashrc, .profile, or any rc file from repro scripts
- Run repros in non-interactive shells (sh script.sh, bash script.sh) so aliases and rc hooks do not load
- Each terminal call runs in a fresh shell; shell variables do not persist across calls

## Concepts
- shell-command-patterns
- terminal hardline blocklist
- script file recovery
- non-interactive shell execution

## Files
- `/Users/davec/.hermes/cache/blocked-scripts/blocked-<ts>-<hash>.sh`

_Importance: 4 · Confidence: 1_

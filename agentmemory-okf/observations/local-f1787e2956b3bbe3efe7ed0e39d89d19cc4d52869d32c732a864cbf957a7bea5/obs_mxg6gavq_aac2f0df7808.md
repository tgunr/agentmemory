---
type: discovery
title: shell-command-patterns skill documentation retrieved
description: skill_view returned terminal hardline blocklist recovery procedures
resource: agentmemory://observation/obs_mxg6gavq_aac2f0df7808
tags: ["shell-command-patterns", "terminal hardline blocklist", "write script to file then execute via bash", "non-interactive shell", "rc file sourcing safety", "discovery"]
timestamp: 2026-12-09T13:42:04.310617+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

The agent viewed the shell-command-patterns skill documentation, which explains the terminal tool's hardline blocklist for oversized or unparseable inline commands and the reliable recovery method of writing scripts to files before executing them with bash. It also covers safety rules for diagnostic scripts, including avoiding sourcing user rc files, running in non-interactive shells, and auditing any unintended side effects from probes.

## Facts
- skill name: shell-command-patterns
- terminal tool blocks oversized or malformed inline command payloads (heredocs, giant one-liners)
- recovery: write command to file with write_file, then execute with terminal(command="bash /path/to/file.sh")
- blocked scripts saved to /Users/davec/.hermes/cache/blocked-scripts/blocked-<ts>-<hash>.sh
- do not source ~/.zshrc, .bashrc, .profile in repro scripts; run with sh script.sh or bash script.sh
- each terminal call runs in a fresh shell; shell variables do not persist across calls
- if a probe executes real commands, audit and disclose what ran, what state was created, and verify integrity

## Concepts
- shell-command-patterns
- terminal hardline blocklist
- write script to file then execute via bash
- non-interactive shell
- rc file sourcing safety

## Files
- `/Users/davec/.hermes/cache/blocked-scripts/blocked-<ts>-<hash>.sh`

_Importance: 5 · Confidence: 1_

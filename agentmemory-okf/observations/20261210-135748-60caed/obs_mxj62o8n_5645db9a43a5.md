---
type: discovery
title: Shell command patterns skill viewed
description: Hardline blocklist recovery and repro safety guidelines
resource: agentmemory://observation/obs_mxj62o8n_5645db9a43a5
tags: ["shell command blocklist", "heredoc recovery", "non-interactive shell", "repro safety", "discovery"]
timestamp: 2026-12-11T15:54:46.967947+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 3
confidence: 1
---
# Summary

The agent viewed the shell-command-patterns skill documentation, which describes the terminal hardline blocklist for oversized or malformed inline commands and the reliable recovery method of writing scripts to files before executing them. The documentation also covers repro safety rules: never source user rc files, run in non-interactive shells, unalias or use absolute paths, and audit any unexpected command execution. Cross-call shell state does not persist, so variables must be re-set each terminal call.

## Facts
- Tool skill_view returned content for skill "shell-command-patterns"
- Terminal hardline blocklist rejects oversized or malformed inline command payloads (heredocs, giant one-liners)
- Recovery: write command to file then execute with bash /path/to/file.sh to bypass inline parser limit
- Repro scripts must not source ~/.zshrc, .bashrc, .profile, or any rc file
- Run repros in non-interactive shell (sh script.sh, bash script.sh) so aliases and rc hooks do not load
- Each terminal call runs in a fresh shell; shell variables do not persist between calls
- Blocked scripts are saved to /Users/davec/.hermes/cache/blocked-scripts/blocked-<ts>-<hash>.sh

## Concepts
- shell command blocklist
- heredoc recovery
- non-interactive shell
- repro safety

## Files
- `/Users/davec/.hermes/cache/blocked-scripts/blocked-<ts>-<hash>.sh`

_Importance: 3 · Confidence: 1_

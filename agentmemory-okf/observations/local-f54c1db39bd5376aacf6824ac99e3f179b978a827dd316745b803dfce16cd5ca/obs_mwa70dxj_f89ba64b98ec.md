---
type: discovery
title: shell-command-patterns skill: hardline blocklist recovery
description: Skill guidance for running terminal commands and avoiding inline parser limits
resource: agentmemory://observation/obs_mwa70dxj_f89ba64b98ec
tags: ["shell command patterns", "terminal hardline blocklist", "script file bypass", "non-interactive shell", "shell environment inheritance", "cross-call shell state", "diagnostic audit", "discovery"]
timestamp: 2026-11-10T04:31:21.986370+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 6
confidence: 1
---
# Summary

The retrieved skill defines a recovery pattern for terminal commands blocked by an inline parser limit: write the script to a file and execute it with bash instead of retrying inline. It also warns that repro scripts can inherit dangerous shell rc behavior and that cross-call shell variables are not persistent.

## Facts
- The shell-command-patterns skill says to save a command or script to a file with write_file, then run it via terminal(command="bash /tmp/diag.sh") when a terminal command is oversized, malformed, or uses heredocs, loops, or large pipelines.
- The terminal tool has a hardline blocklist that rejects oversized or malformed inline command payloads even with --yolo, /yolo, approvals.mode=off, or cron approve mode; blocked scripts are saved under /Users/davec/.hermes/cache/blocked-scripts/.
- Diagnostic/repro scripts must not source ~/.zshrc, .bashrc, .profile, or any rc file, because that can execute user-defined commands; run with sh or bash non-interactively, use unalias or absolute paths for user aliases/functions, and never eval user-environment values when inspecting them.
- Each terminal call runs in a fresh shell, so variables set in one call do not persist; re-set variables inline or pass literals. After an unexpected 403/401, verify the variable value and length before concluding a credential is invalid.
- If a probe unexpectedly executes a real command, audit and disclose what ran using set -x or bash -x, what state was created, what was not touched, and run cheap integrity checks such as codesign --verify --deep --strict and git reflog -N.

## Concepts
- shell command patterns
- terminal hardline blocklist
- script file bypass
- non-interactive shell
- shell environment inheritance
- cross-call shell state
- diagnostic audit

## Files
- `/tmp/diag.sh`

_Importance: 6 · Confidence: 1_

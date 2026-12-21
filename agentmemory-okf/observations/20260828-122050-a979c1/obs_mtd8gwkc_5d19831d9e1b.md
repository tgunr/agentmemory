---
type: Error
title: Blocked inline verification one-liner (parser limit)
description: Post-tool hook recorded hardline block; command saved to cache for rerun via bash
resource: agentmemory://observation/obs_mtd8gwkc_5d19831d9e1b
tags: ["hardline command blocklist", "inline payload size limit", "recovery via saved blocked script", "Hermes skill verification", "quick command configuration", "error"]
timestamp: 2026-08-28T17:36:23.769763+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 4
confidence: 1
---
# Summary

A multi-part shell verification of the projects skill (SKILL.md docs, cmd_use in all profile copies, /pu quick command config, and the verify_projects.py harness) was blocked before execution because the inline payload exceeded the command parser limit. The payload was persisted to a cache script, so the work can proceed by invoking that saved file with bash. This matters as a known operational constraint: large inline one-liners/heredocs must be written to a file and executed, not passed inline.

## Facts
- The terminal call was rejected with "BLOCKED (hardline): command parser limit or malformed executable payload" — blocked unconditionally, not bypassable with --yolo, /yolo, approvals.mode=off, or cron approve mode.
- The intended command was a 4-step verification: (1) confirm SKILL.md documents "use <name>", (2) confirm "def cmd_use" exists in the base script ~/.hermes/skills/productivity/projects/scripts/projects.py and all profiles/*/skills/productivity/projects/scripts/projects.py, (3) check "hermes config get quick_commands.pu", (4) run the verify harness ~/.hermes/profiles/cc/skills/productivity/projects/scripts/verify_projects.py and show the last line.
- The command also began with "unset HERMES_PROJECT_FILE" to isolate the verification from the project file env var.
- Command payload was saved to /Users/davec/.hermes/profiles/cc/cache/blocked-scripts/blocked-1787938583-7e187f73.sh with exit_code -1 and empty output.
- Recovery path: run terminal(command="bash /Users/davec/.hermes/profiles/cc/cache/blocked-scripts/blocked-1787938583-7e187f73.sh"); do not retry inline.

## Concepts
- hardline command blocklist
- inline payload size limit
- recovery via saved blocked script
- Hermes skill verification
- quick command configuration

## Files
- `/Users/davec/.hermes/profiles/cc/cache/blocked-scripts/blocked-1787938583-7e187f73.sh`
- `~/.hermes/profiles/cc/skills/productivity/projects/SKILL.md`
- `~/.hermes/skills/productivity/projects/scripts/projects.py`
- `~/.hermes/profiles/cc/skills/productivity/projects/scripts/verify_projects.py`

_Importance: 4 · Confidence: 1_

---
type: FileRead
title: shell-command-patterns skill viewed
description: post_tool_call hook for skill_view with name shell-command-patterns
resource: agentmemory://observation/obs_muuqsove_055355e31268
tags: ["terminal hardline blocklist recovery", "SKILL.md skill definition", "cross-call shell state persistence", "bash inline parser limit", "fileread"]
timestamp: 2026-10-05T04:21:14.086400+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 4
confidence: 1
---
# Summary

The agent retrieved the shell-command-patterns skill, which documents handling terminal hardline blocklist errors by writing oversized or malformed inline commands to files under /tmp and executing them via bash, avoiding the inline parser limit entirely. The skill also warns that each terminal call starts a fresh shell so variables must be re-inlined, and notes a common bash syntax error with redirects on for-lists. This matters for reliably running builds, installs, git, network probes, and diagnostics through the agent.

## Facts
- Skill name: shell-command-patterns; path: devops/shell-command-patterns/SKILL.md
- Skill directory: /Users/davec/.hermes/skills/devops/shell-command-patterns
- Description: Hardline blocklist? Write cmd to a file, run with bash.
- Readiness status: available; no missing environment variables, credentials, or commands
- Blocklist recovery: write command/script to a file under /tmp (e.g. /tmp/diag.sh) then run terminal(command="bash /tmp/diag.sh") to bypass inline parser limits
- Each terminal call runs in a fresh shell — variables do not persist across calls; only cwd/env from the session survive
- Bash syntax pitfall: `for f in a b 2>/dev/null; do` is invalid; redirects cannot hang off the for-list

## Concepts
- terminal hardline blocklist recovery
- SKILL.md skill definition
- cross-call shell state persistence
- bash inline parser limit

## Files
- `/Users/davec/.hermes/skills/devops/shell-command-patterns/SKILL.md`

_Importance: 4 · Confidence: 1_

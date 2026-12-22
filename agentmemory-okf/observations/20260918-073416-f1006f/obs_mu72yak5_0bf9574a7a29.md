---
type: Error
title: Terminal tool called with wrong parameter name
description: Attempted to run Python shell command via terminal with 'code' instead of 'command'
resource: agentmemory://observation/obs_mu72yak5_0bf9574a7a29
tags: ["terminal tool parameter error", "execute_code vs terminal", "skill name deduplication", "error"]
timestamp: 2026-09-18T14:55:02.641395+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 3
confidence: 1
---
# Summary

A terminal tool call failed because the input used a 'code' key containing Python and shell commands, but the terminal tool expects a 'command' key for shell execution. Python snippets must be routed to execute_code instead. The intended work was to detect duplicate skill names in the local skills directory and inspect an external knowledge skills directory.

## Facts
- Terminal tool received a 'code' parameter but requires a 'command' parameter for shell commands
- Python code should be executed via execute_code(code=...), while shell commands use terminal(command=...)
- The attempted command searched for duplicate skill names by reading SKILL.md files under /Users/davec/.hermes/skills
- It also attempted to list ~/sources/hermes-knowledge/skills to check external_dirs
- No files were modified; the call returned an error before executing anything

## Concepts
- terminal tool parameter error
- execute_code vs terminal
- skill name deduplication

## Files
- `/Users/davec/.hermes/skills`
- `/Users/davec/sources/hermes-knowledge/skills`

_Importance: 3 · Confidence: 1_

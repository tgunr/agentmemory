---
type: CommandRun
title: Grep searched kanban_parser.py for failure/retry/workspace patterns
description: Terminal grep for failure, retry, respawn, workspace in hermes CLI kanban parser
resource: agentmemory://observation/obs_mxykrz28_242cfc7e317b
tags: ["CLI argument parsing", "failure retry policy", "workspace configuration", "commandrun"]
timestamp: 2026-12-22T10:42:54.656173+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 5
confidence: 1
---
# Summary

A terminal grep command searched kanban_parser.py for keywords around failure handling, retries, respawn, and workspaces. The command succeeded and returned matches spanning argument definitions (default-workdir, workspace, max-retries, failure-limit), circuit breaker help text, task claiming, transient failure marking, and workspace garbage collection logic. This surfaces the CLI surface area for task failure policy and workspace configuration.

## Facts
- Command ran in /home/davec/.hermes/hermes-agent
- Searched hermes_cli/kanban_parser.py for failure|retry|respawn|workspace
- Exit code 0, no error; matches found at lines 107, 122, 154, 167, 192-195, 277, 320, 367, 375, 443, 448, 465
- Matches relate to --default-workdir, --workspace, --max-retries, --failure-limit, circuit breaker, workspace GC

## Concepts
- CLI argument parsing
- failure retry policy
- workspace configuration

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_parser.py`

_Importance: 5 · Confidence: 1_

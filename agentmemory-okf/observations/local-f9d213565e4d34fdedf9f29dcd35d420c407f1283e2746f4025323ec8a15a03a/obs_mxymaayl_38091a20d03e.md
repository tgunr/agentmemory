---
type: CommandRun
title: Ran Hermes CLI help and diagnostic grep commands
description: Batched terminal commands for config and desktop app searches
resource: agentmemory://observation/obs_mxymaayl_38091a20d03e
tags: ["CLI help", "terminal diagnostics", "commandrun"]
timestamp: 2026-12-22T11:25:09.501614+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 3
confidence: 1
---
# Summary

A batch of diagnostic terminal commands was run. The visible portion showed the Hermes CLI command list, while output truncation prevented the config and desktop source search results from being seen.

## Facts
- Executed `hermes --help` and displayed the Hermes CLI usage summary through the `hooks` command.
- Also queued `sed` inspection of lines 840-860 and 1250-1265 in `~/.hermes/config.yaml`.
- Also queued searches for API Keys/Credentials and YouTube references in `~/.hermes/hermes-agent/apps/desktop/src`.
- The displayed output was truncated after the first command, so later command results were not visible.

## Concepts
- CLI help
- terminal diagnostics

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/hermes-agent/apps/desktop/src`

_Importance: 3 · Confidence: 1_

---
type: Search
title: Git history search reveals /shell CLI command addition
description: Searched hermes-agent repo for /shell references and CommandDef shell usage
resource: agentmemory://observation/obs_muf7a4hu_fe52f53f1e9a
tags: ["git history search", "/shell command", "CLI slash command", "hermes-agent", "search"]
timestamp: 2026-09-24T07:18:22.525525+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

Searched the hermes-agent git history for commits mentioning /shell and for code introducing CommandDef("shell". The search discovered that commit cab55c2b83 added a /shell slash command for direct shell execution in CLI-only mode, alongside related /route command commits. This provides historical context for shell execution capabilities in the CLI.

## Facts
- Repository: /Users/davec/.hermes/hermes-agent
- Commit cab55c2b83: feat(cli): add /shell command for direct shell execution (CLI-only)
- Commit c5d1091796: feat(cli): /route slash command for prompt-time routing recommendation
- Commit 769ca57fd3: feat(cli): add /route command and improve cwd resolution
- Git grep -S 'CommandDef("shell"' returned exactly 3 commits, all CLI feature additions

## Concepts
- git history search
- /shell command
- CLI slash command
- hermes-agent

## Files
- `/Users/davec/.hermes/hermes-agent`

_Importance: 5 · Confidence: 1_

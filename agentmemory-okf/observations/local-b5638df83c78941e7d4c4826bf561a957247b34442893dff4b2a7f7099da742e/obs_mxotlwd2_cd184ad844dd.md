---
type: CommandRun
title: Git history scrubbing via git-filter-repo
description: Removing sensitive tokens from repository history
resource: agentmemory://observation/obs_mxotlwd2_cd184ad844dd
tags: ["git-filter-repo", "history scrubbing", "data redaction", "credential leakage", "commandrun"]
timestamp: 2026-12-15T14:52:26.006370+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 7
confidence: 1
---
# Summary

The agent executed a git-filter-repo command to scrub leaked Hugging Face tokens from the repository history. It used a sed-generated replacement pattern to overwrite sensitive strings found in /tmp/hf-leaked.tokens.

## Facts
- Command used: git filter-repo --force --replace-text
- Source of patterns: /tmp/hf-leaked.tokens
- Target directory: /tmp/am-scrub/agentmemory
- Operation completed successfully in approximately 27 seconds

## Concepts
- git-filter-repo
- history scrubbing
- data redaction
- credential leakage

## Files
- `/tmp/am-scrub/agentmemory`
- `/tmp/hf-leaked.tokens`

_Importance: 7 · Confidence: 1_

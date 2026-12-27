---
type: FileRead
title: hermes-agent config management reference read
description: Rules for tracking .hermes directory changes with git
resource: agentmemory://observation/obs_mxmakbnu_f31d9c5ee465
tags: ["config management", "git tracking", ".hermes directory", "fileread"]
timestamp: 2026-12-13T20:23:47.466573+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A skill reference document was read describing the required workflow for modifying .hermes config files. It mandates checking git tracking status before edits, adding untracked config files, and committing changes afterward to preserve history and reversibility.

## Facts
- Before editing any .hermes config file, check git tracking with git ls-files and git diff
- If not tracked and config-related, add files like config.yaml and auth.json first
- After successful modification, stage and commit with a descriptive message
- Purpose: enable revert, debugging visibility, and configuration history

## Concepts
- config management
- git tracking
- .hermes directory

## Files
- `references/config-management.md`

_Importance: 5 · Confidence: 1_

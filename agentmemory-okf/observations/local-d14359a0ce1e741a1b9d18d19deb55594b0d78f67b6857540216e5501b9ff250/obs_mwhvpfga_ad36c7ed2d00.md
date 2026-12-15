---
type: CommandRun
title: Inspect git diff and configuration changes
description: Reviewing changes in ~/.hermes repository
resource: agentmemory://observation/obs_mwhvpfga_ad36c7ed2d00
tags: ["git diff", "git submodule", "configuration versioning", "repository pruning", "commandrun"]
timestamp: 2026-11-15T13:37:04.375824+00:00
source: agentmemory
session_id: local-d14359a0ce1e741a1b9d18d19deb55594b0d78f67b6857540216e5501b9ff250
importance: 5
confidence: 1
---
# Summary

The user executed a git diff to assess the current state of the repository. The output reveals a significant cleanup or pruning operation, involving a version bump in config.yaml and the removal of numerous skill files and documentation.

## Facts
- config.yaml updated: config_version bumped from 52 to 53
- Massive deletion of 4166 lines across 41 files
- Submodule hermes-agent updated from 15578ef to 97b7187
- Deleted content includes various skill definitions (apple-notes, web-scraping, systematic-debugging, etc.) and reference markdown files

## Concepts
- git diff
- git submodule
- configuration versioning
- repository pruning

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/hermes-agent`

_Importance: 5 · Confidence: 1_

---
type: file_edit
title: Update CLI documentation for project nesting
description: Adding set-parent command and nesting details to cli-commands.md
resource: agentmemory://observation/obs_mwwl5a9h_d21fdb0515f5
tags: ["CLI documentation", "project nesting", "command-line interface", "file_edit"]
timestamp: 2026-11-25T20:38:01.013611+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 5
confidence: 1
---
# Summary

The documentation for the hermes CLI was updated via a script to include new project management capabilities. Specifically, it adds support for hierarchical project structures using `set-parent` and the `--parent` flag in the `create` command.

## Facts
- Added `set-parent` command to the hermes project CLI command list.
- Updated `create` command description to include the `--parent` flag.
- Updated `list` command description to mention nested project indentation.
- Documented project nesting rules: prevents self-nesting/descendant nesting and handles parent deletion by moving children up.

## Concepts
- CLI documentation
- project nesting
- command-line interface

## Files
- `website/docs/reference/cli-commands.md`

_Importance: 5 · Confidence: 1_

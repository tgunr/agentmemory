---
type: file_edit
title: Update hermes-cron documentation/knowledge
description: Patching skill management for agent-mode jobs
resource: agentmemory://observation/obs_mxopc64c_715c8326a5fb
tags: ["cron shell PATH issues", "agent-mode job troubleshooting", "skill management", "file_edit"]
timestamp: 2026-12-15T12:52:53.628536+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The user updated the 'hermes-cron' skill documentation to include critical troubleshooting steps for environment-related failures in agent-mode jobs. This helps prevent incorrect job edits by explaining path visibility issues in cron shells.

## Facts
- Updated the note regarding agent-mode job failures after env changes to be more concise.
- Added troubleshooting guidance for "no source connected / nothing configured" errors.
- Advised that cron shells have different PATHs and tools might require absolute paths.
- Added instruction to patch job prompts with verified sources/accounts using `hermes cron edit`.

## Concepts
- cron shell PATH issues
- agent-mode job troubleshooting
- skill management

_Importance: 5 · Confidence: 1_

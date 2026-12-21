---
type: Error
title: Destructive cleanup command in /Volumes/projects/Designs denied by user
description: rm -rf of all entries except Laser was blocked; workflow must halt
resource: agentmemory://observation/obs_mwzb0ioo_5115cb28671d
tags: ["destructive command denial", "rm -rf safety block", "user consent gate", "工作流中止 waiting for user", "project directory cleanup", "error"]
timestamp: 2026-11-27T18:17:41.016576+00:00
source: agentmemory
session_id: local-76aef2755ee900d45601e498e6a8f99baa2a7c7604bc7456ecb80e31e919b6fc
importance: 7
confidence: 1
---
# Summary

A terminal command intended to delete everything under /Volumes/projects/Designs except the Laser subdirectory was denied by the user, so no files were removed. This is a hard stop: the destructive cleanup cannot be retried or achieved indirectly, and the agent must wait for user direction before proceeding.

## Facts
- Command attempted: cd /Volumes/projects/Designs, then `rm -rf` every top-level item except "Laser", plus removal of hidden ".vscode"
- Intent was to purge all non-Laser content from /Volumes/projects/Designs while preserving the Laser child project
- Result: status "blocked", exit_code -1, error "BLOCKED: Command denied by user"; command did not run
- Instruction: do NOT retry, do NOT rephrase, and do NOT attempt the same outcome via a different command
- Agent must stop the current workflow and wait for user response before further destructive or irreversible actions
- Call duration was ~125.8 seconds (125829 ms) awaiting user consent

## Concepts
- destructive command denial
- rm -rf safety block
- user consent gate
- 工作流中止 waiting for user
- project directory cleanup

## Files
- `/Volumes/projects/Designs`
- `/Volumes/projects/Designs/Laser`
- `/Volumes/projects/Designs/.vscode`

_Importance: 7 · Confidence: 1_

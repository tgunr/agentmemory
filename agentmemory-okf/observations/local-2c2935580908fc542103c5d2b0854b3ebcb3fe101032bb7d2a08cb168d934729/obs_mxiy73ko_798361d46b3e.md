---
type: CommandRun
title: Git diff between backup/nesting branch and rebased projects/nesting
description: Ran in ~/.hermes/hermes-agent; compared backup/nesting-20261211-0611 against current state
resource: agentmemory://observation/obs_mxiy73ko_798361d46b3e
tags: ["git diff", "backup branch", "rename detection limit", "mass file changes", "commandrun"]
timestamp: 2026-12-11T12:14:16.536565+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A terminal command listed backup branches matching 'backup/nesting*' in ~/.hermes/hermes-agent and ran a name-status diff between backup/nesting-20261211-0611 and the current projects/nesting. The diff revealed an enormous structural change affecting over 13k files, including a binary image reduced to zero bytes and tsconfig.json losing lines, suggesting a major rebase or restructuring occurred. Git's rename detection was throttled due to file count.

## Facts
- Backup branch found: backup/nesting-20261211-0611
- Diff scope: projects/nesting directory
- 13175 files changed, 1,209,834 insertions, 512,211 deletions
- website/static/img/dashboard/admin-mcp.png changed from 507403 bytes to 0 bytes (binary removed/emptied)
- website/tsconfig.json had 10 lines removed
- Git warned exhaustive rename detection was skipped; suggests diff.renameLimit of at least 4318
- Command exit code: 0, no error

## Concepts
- git diff
- backup branch
- rename detection limit
- mass file changes

## Files
- `~/.hermes/hermes-agent`
- `projects/nesting`
- `website/static/img/dashboard/admin-mcp.png`
- `website/tsconfig.json`

_Importance: 5 · Confidence: 1_

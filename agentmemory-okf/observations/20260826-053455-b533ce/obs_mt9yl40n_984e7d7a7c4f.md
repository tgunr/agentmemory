---
type: FileRead
title: Read Hermes profile config.yaml skills section (lines 590-619)
description: Partial read of /Users/davec/.hermes/profiles/cc/config.yaml, offset 590, limit 30
resource: agentmemory://observation/obs_mt9yl40n_984e7d7a7c4f
tags: ["Hermes agent configuration", "YAML config skills mapping", "exec command definitions", "skill script invocation", "session transfer/merge/move workflow", "project detection and stats", "fileread"]
timestamp: 2026-08-26T10:36:25.365021+00:00
source: agentmemory
session_id: 20260826_053455_b533ce
importance: 2
confidence: 1
---
# Summary

A partial read of the Hermes agent profile config surfaced the skills/exec command definitions for classification, session transfer/merge/move, and project management. These entries document how the agent invokes skill scripts, which matters for understanding available tooling and command wiring. The file was not fully read, leaving later entries unknown.

## Facts
- File /Users/davec/.hermes/profiles/cc/config.yaml has 1017 total lines and is 24821 bytes; this read showed lines 590-619 with a hint to continue via offset=620.
- The config defines a skills/commands mapping with keys classify, optimize, session-transfer, session-merge, session-move, project-list, project-stats, and project-detect.
- classify runs `python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py "$1"` with type exec; optimize runs the sibling optimize.py in the same skill directory.
- session-transfer runs `python3 ~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py $1 $2 $3` (type exec).
- session-merge and session-move both call `python3 ~/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/scripts/session_move.py`, with the first argument being `merge` or `move` respectively.
- project-list, project-stats, and project-detect each call `python3 ~/.hermes/skills/productivity/projects/scripts/projects.py` with subcommands list, stats, and detect respectively, all type exec.
- The read ended mid-entry at line 620 (key "action:" begins), so the full command mapping was not captured.

## Concepts
- Hermes agent configuration
- YAML config skills mapping
- exec command definitions
- skill script invocation
- session transfer/merge/move workflow
- project detection and stats

## Files
- `/Users/davec/.hermes/profiles/cc/config.yaml`

_Importance: 2 · Confidence: 1_

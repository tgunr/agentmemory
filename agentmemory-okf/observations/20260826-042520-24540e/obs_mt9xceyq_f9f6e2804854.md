---
type: file_write
title: hermes-agent modification workspace brief created
description: write_file at /Volumes/AI/ai/workspace/hermes-agent/notes/brief.md
resource: agentmemory://observation/obs_mt9xceyq_f9f6e2804854
tags: ["hermes-agent", "AI agent workspace", "modification workflow", "Python/TypeScript", "NousResearch", "workspace de travail hermes-agent", "file_write"]
timestamp: 2026-08-26T10:01:40.028907+00:00
source: agentmemory
session_id: 20260826_042520_24540e
importance: 5
confidence: 1
---
# Summary

A living brief was written for the hermes-agent modification workspace, documenting scope, workflow, file locations, and open questions for developing patches to the personal AI agent codebase. The file lives outside the repos to avoid polluting their git trees, with upstream source of truth at NousResearch main.

## Facts
- Wrote brief.md (2854 bytes) documenting the hermes-agent modification workspace
- Source checkout: ~/.hermes/hermes-agent on branch tg-main; agent home: ~/.hermes
- Tech stack: Python (core agent/CLI/gateway) + TypeScript/Electron (desktop); upstream truth is NousResearch main
- Workspace dirs: work/, assets/, deliverables/, notes/, archive/; dirs_created was true
- Workflow: branch off tg-main → edit → test with temp HERMES_HOME → record in notes/ → upstream cherry-pick or PR
- Lint status skipped (no linter for .md files); verified: true

## Concepts
- hermes-agent
- AI agent workspace
- modification workflow
- Python/TypeScript
- NousResearch
- workspace de travail hermes-agent

## Files
- `/Volumes/AI/ai/workspace/hermes-agent/notes/brief.md`

_Importance: 5 · Confidence: 1_

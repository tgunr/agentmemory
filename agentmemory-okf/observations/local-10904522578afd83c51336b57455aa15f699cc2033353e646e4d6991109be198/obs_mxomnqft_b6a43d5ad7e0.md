---
type: file_edit
title: Update SKILL.md with agent workdir fix documentation
description: Documenting workdir configuration for agent-mode jobs
resource: agentmemory://observation/obs_mxomnqft_b6a43d5ad7e0
tags: ["agent-mode jobs", "environment change troubleshooting", "working directory configuration", "file_edit"]
timestamp: 2026-12-15T11:37:54.329314+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 5
confidence: 1
---
# Summary

The documentation in SKILL.md was patched to record a fix for agent-mode jobs that fail following environment changes. This fix involves explicitly setting a workdir for specific default-profile agent jobs.

## Facts
- Agent-mode jobs failing after env changes require a workdir setting.
- Jobs updated: agentmemory-okf-mirror, hermes-conversations-okf-mirror, nightly-okf-index, Evening wind-down summary, Morning briefing, Workday file prep start reminder.
- Workdir set to: /Users/davec
- Backup created at: ~/.hermes/cron/jobs.json.bak-20261215-okfworkdir

## Concepts
- agent-mode jobs
- environment change troubleshooting
- working directory configuration

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-cron/SKILL.md`

_Importance: 5 · Confidence: 1_

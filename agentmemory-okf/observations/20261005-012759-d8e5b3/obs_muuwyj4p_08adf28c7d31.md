---
type: CommandRun
title: Compared file trees for two Hermes skill directories
description: Verified sync between source and destination skill folders
resource: agentmemory://observation/obs_muuwyj4p_08adf28c7d31
tags: ["file tree comparison", "skill synchronization", "hermes-workspace-context", "model-selection-routing", "commandrun"]
timestamp: 2026-10-05T07:13:44.278489+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 3
confidence: 1
---
# Summary

A Python script compared the file trees of two skill directories (model-selection-routing and hermes-workspace-context) between a source volume and a local Hermes skills folder. The results confirm both skills are synchronized, with only minor drop-only artifacts (a markdown reference and Python bytecode caches) in model-selection-routing and no differences at all in hermes-workspace-context.

## Facts
- Compared model-selection-routing: 8 shared files, KEEP-only empty, DROP-only contains references/kilo-aux-models.md and two router .pyc cache files
- Compared hermes-workspace-context: 28 shared files, no differences between KEEP and DROP trees
- Source root: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents
- Destination root: /Users/davec/.hermes/skills/autonomous-ai-agents
- Script used os.walk to build relative-path file sets and printed KEEP-only, DROP-only, and shared counts

## Concepts
- file tree comparison
- skill synchronization
- hermes-workspace-context
- model-selection-routing

## Files
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/hermes-workspace-context`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-workspace-context`

_Importance: 3 · Confidence: 1_

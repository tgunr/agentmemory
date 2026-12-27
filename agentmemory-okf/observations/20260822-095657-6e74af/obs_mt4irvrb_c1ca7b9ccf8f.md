---
type: CommandRun
title: Git status of ~/.hermes working tree
description: Inspected tracked modifications and untracked files; develop config diff empty
resource: agentmemory://observation/obs_mt4irvrb_c1ca7b9ccf8f
tags: ["git status", "working tree changes", "commandrun"]
timestamp: 2026-08-22T15:14:56.516230+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 3
confidence: 1
---
# Summary

Ran git status and attempted to diff profiles/develop/config.yaml. The working tree has numerous modifications and untracked additions, notably new scraping scripts and several skill directories, but the develop config file shows no diff.

## Facts
- Working directory is ~/.hermes (git repository)
- Modified tracked files: config.yaml, hermes-agent, memories/MEMORY.md, memories/USER.md, skills/.curator_ledger.jsonl, skills/.hub/audit.log, skills/.hub/lock.json, skills/autonomous-ai-agents/model-selection-routing/references/cli-dispatch.md, skills/autonomous-ai-agents/optimize/references/dispatch.md
- Untracked files include scripts/homemade_downloader.py, scripts/homemade_state.json, scripts/homemadetools_scrape.log, scripts/homemadetools_scraper.py, scripts/ht_state.py, skills/.hub/scan-cache/, skills/apple/apple-notes/, skills/autonomous-ai-agents/nous-inference-api/, skills/creative/creative-ideation/, skills/creative/pixel-art/, skills/gaming/minecraft-modpack-server/
- git diff for profiles/develop/config.yaml returned no output (unchanged or not present at that path)

## Concepts
- git status
- working tree changes

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/hermes-agent`
- `~/.hermes/memories/MEMORY.md`
- `~/.hermes/memories/USER.md`
- `~/.hermes/scripts/homemadetools_scraper.py`
- `~/.hermes/profiles/develop/config.yaml`

_Importance: 3 · Confidence: 1_

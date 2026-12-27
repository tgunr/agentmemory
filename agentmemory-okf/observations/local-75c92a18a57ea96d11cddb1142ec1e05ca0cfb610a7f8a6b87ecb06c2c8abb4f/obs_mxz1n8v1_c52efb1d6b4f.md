---
type: CommandRun
title: Listed Hermes profile directories and profile.yaml headers
description: Ran shell loop over ctc, default, free, systems profiles in ~/.hermes/profiles/
resource: agentmemory://observation/obs_mxz1n8v1_c52efb1d6b4f
tags: ["Hermes profiles", "profile.yaml configuration", "shell scripting", "directory listing", "commandrun"]
timestamp: 2026-12-22T18:35:07.549878+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 3
confidence: 1
---
# Summary

A terminal command listed directory contents and the first 400 bytes of profile.yaml for four Hermes profiles (ctc, default, free, systems). The command completed successfully in 153ms, revealing profile metadata, configuration backups, and runtime state directories across the profiles. This provides an inventory of Hermes profile structure and configuration state.

## Facts
- Command executed: for p in ctc default free systems; do echo "=== $p ==="; ls ~/.hermes/profiles/$p/ 2>/dev/null; head -c 400 ~/.hermes/profiles/$p/profile.yaml 2>/dev/null; echo; done
- Tool: terminal, duration: 153ms, status: ok, no error
- Profiles inspected: ctc, default, free, systems
- ctc profile.yaml shows ui_meta hermes-bots color '#a33f00', sectionName CarltonCrafted
- free profile.yaml shows ui_meta hermes-bots color '#00f279', title Free, sectionName PVE
- systems profile contains AGENTS.md, sandboxes, scripts, pets, models_dev_cache.json, ollama_cloud_models_cache.json
- default profile lists multiple config.yaml backup files but no profile.yaml content shown

## Concepts
- Hermes profiles
- profile.yaml configuration
- shell scripting
- directory listing

## Files
- `~/.hermes/profiles/ctc/`
- `~/.hermes/profiles/default/`
- `~/.hermes/profiles/free/`
- `~/.hermes/profiles/systems/`

_Importance: 3 · Confidence: 1_

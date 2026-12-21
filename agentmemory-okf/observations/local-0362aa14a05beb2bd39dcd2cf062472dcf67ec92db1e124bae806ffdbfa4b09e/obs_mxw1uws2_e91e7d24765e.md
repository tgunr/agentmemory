---
type: FileRead
title: Read opportunity_scanner CONFIG.md documentation
description: /home/davec/.hermes/kanban/workspaces/t_c9a13b5c/docs/CONFIG.md
resource: agentmemory://observation/obs_mxw1uws2_e91e7d24765e
tags: ["configuration schema", "YAML validation", "opportunity_scanner", "fileread"]
timestamp: 2026-12-20T16:17:46.610074+00:00
source: agentmemory
session_id: local-0362aa14a05beb2bd39dcd2cf062472dcf67ec92db1e124bae806ffdbfa4b09e
importance: 3
confidence: 1
---
# Summary

The agent read the CONFIG.md configuration reference for the opportunity_scanner tool. The file documents the full schema for YAML/JSON configuration, validation behavior with exit codes 0/2, global settings, and source definitions for reddit and web sources. This establishes the configuration contract used by the scanner.

## Facts
- Tool read_file successfully read /home/davec/.hermes/kanban/workspaces/t_c9a13b5c/docs/CONFIG.md in 83ms
- The document is a configuration reference for opportunity_scanner supporting YAML (.yaml/.yml) and JSON (.json) config files
- YAML is parsed with yaml.safe_load; JSON is parsed as JSON when extension is .json, otherwise YAML
- Validation exit codes: 0 valid, 2 invalid; warnings go to stderr and never fail a run
- Global fields include version, timezone, run_hour, output_dir, max_items_per_source, rate_limit_delay_seconds, dedupe_window_days, user_agent, sources, topics
- Sources fields include id, type (reddit or web), enabled, subreddit, url, include_keywords, exclude_keywords, max_items, notes
- Unknown keys are rejected with did-you-mean suggestions

## Concepts
- configuration schema
- YAML validation
- opportunity_scanner

## Files
- `/home/davec/.hermes/kanban/workspaces/t_c9a13b5c/docs/CONFIG.md`

_Importance: 3 · Confidence: 1_

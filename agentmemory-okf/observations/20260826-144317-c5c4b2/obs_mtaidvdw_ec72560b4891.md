---
type: FileRead
title: Read get_external_skills_dirs in skill_utils.py
description: Lines 533-592 of /Users/davec/.hermes/hermes-agent/agent/skill_utils.py
resource: agentmemory://observation/obs_mtaidvdw_ec72560b4891
tags: ["mtime-based cache invalidation", "YAML config parsing", "external skills directories", "hermes cold-start optimization", "fileread"]
timestamp: 2026-08-26T19:50:39.906565+00:00
source: agentmemory
session_id: 20260826_144317_c5c4b2
importance: 5
confidence: 1
---
# Summary

Read the get_external_skills_dirs function which implements mtime-based in-process caching for external skills directories parsed from config.yaml. The cache avoids repeated YAML parsing (~85ms) by using stat() (~2us) as a fast-path key, and is critical to hermes cold-start performance since the function runs once per skill during banner and tool-registry scans.

## Facts
- Function get_external_skills_dirs() -> List[Path] reads skills.external_dirs from config.yaml
- Entries are expanded (~ and ${VAR}), resolved to absolute paths; only existing directories returned
- Duplicates and paths resolving to local ~/.hermes/skills/ are silently skipped
- In-process cache keyed on (config_path absolute path, mtime_ns); stat() ~2us vs ~85ms YAML parse
- Cached list is returned as a copy to prevent caller mutation
- Function called once per skill during banner/tool-registry scans; YAML parse dominates hermes cold-start when cache absent
- Uses _EXTERNAL_DIRS_CACHE and _load_raw_config(); imports get_hermes_home from hermes_constants
- File is 1260 lines, 48702 bytes; read was truncated at line 592, hint to continue at offset=593

## Concepts
- mtime-based cache invalidation
- YAML config parsing
- external skills directories
- hermes cold-start optimization

## Files
- `/Users/davec/.hermes/hermes-agent/agent/skill_utils.py`

_Importance: 5 · Confidence: 1_

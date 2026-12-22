---
type: file_write
title: apply_classify.py written to flip mcp_servers enabled flags
description: Profile-aware Hermes config.yaml modification script
resource: agentmemory://observation/obs_mtf9xzgc_ad846c81bf7f
tags: ["Python script", "config.yaml", "mcp_servers", "profile-aware targeting", "dry-run", "Hermes desktop panel", "file_write"]
timestamp: 2026-08-30T03:53:12.631399+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 6
confidence: 1
---
# Summary

A Python script was created to apply /classify suggestions by flipping mcp_servers enabled flags in Hermes config.yaml. It implements profile-aware config resolution to fix a bug where writes to root config.yaml were silently invisible to the desktop panel, which reads the active profile's config instead. The script is dry-run by default and only modifies the enabled key, ensuring idempotency and safety.

## Facts
- Wrote 9993 bytes to /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py
- Script toggles enabled flags under mcp_servers in config.yaml, preserving all other keys (command, args, env, secrets)
- Dry-run by default; --apply required to actually write config.yaml
- Profile-aware targeting resolves to the active profile's config.yaml that the desktop panel actually reads
- Resolution order: --config path, HERMES_PROFILE env, HERMES_HOME in profiles dir, HERMES_HOME root with active profile fallback, root config.yaml legacy
- Lint status ok, file verified, dirs created

## Concepts
- Python script
- config.yaml
- mcp_servers
- profile-aware targeting
- dry-run
- Hermes desktop panel

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 6 · Confidence: 1_

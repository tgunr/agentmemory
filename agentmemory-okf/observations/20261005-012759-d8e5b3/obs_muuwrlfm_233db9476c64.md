---
type: Search
title: Search PERMANENT_SERVERS in apply_classify.py
description: Located definition and usage context of permanent server protection
resource: agentmemory://observation/obs_muuwrlfm_233db9476c64
tags: ["permanent server protection", "MCP server config", "apply_classify", "search"]
timestamp: 2026-10-05T07:08:20.672548+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

A search for PERMANENT_SERVERS located its definition in apply_classify.py. The constant protects "agentmemory" from being disabled during classify or optimize applies. The script also mirrors Hermes core config resolution, supporting per-profile config files via HERMES_HOME.

## Facts
- PERMANENT_SERVERS = {"agentmemory"} defined in /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/apply_classify.py line 54
- Permanent servers must never be disabled by apply operations, even if suggestions omit them
- Applies to both /classify and /optimize apply flows since they share this script
- Config path resolves via get_hermes_home() / "config.yaml", supporting profile isolation via HERMES_HOME
- 81 total matches found, output truncated

## Concepts
- permanent server protection
- MCP server config
- apply_classify

## Files
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 5 · Confidence: 1_

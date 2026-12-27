---
type: subagent
title: Memory write failed: apply_classify.py bug entry exceeds limit
description: post_tool_call hook, memory tool add action rejected at 4,849/4,096 chars
resource: agentmemory://observation/obs_mtf3xpih_52f077a0e959
tags: ["apply_classify.py", "MCP server enabled toggle", "desktop MCP panel", "memory limit", "subagent"]
timestamp: 2026-08-30T01:05:02.053302+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

An attempt to record the apply_classify.py toggle bug and desktop MCP panel behavior in memory failed because the write would push total memory over the 4,096 character limit (projected 4,849). The bug is that apply_classify.py only flips existing `enabled:` keys, leaving keyless servers like canva and desktop-commander enabled invisibly; the user chose to disable them via the desktop panel instead, which edits the active profile's config.yaml.

## Facts
- apply_classify.py only flips `enabled:` for servers that already have an explicit `enabled:` key; servers lacking the key (e.g. canva, desktop-commander in default profile) default to ON and are silently skipped
- Proposed fix: explicitly WRITE `enabled: false` for every server NOT in the keep-set rather than only flipping existing keys
- Desktop MCP panel reflects `profiles/<active>/config.yaml` (lit house = active profile); desktop spawns a per-profile `serve` process, so editing root/develop/ai configs does not change the panel
- User accepted disabling canva/desktop-commander via the panel toggle instead of patching apply_classify.py
- Memory add rejected: projected 4,849 chars exceeds 4,096 char limit; entry not stored

## Concepts
- apply_classify.py
- MCP server enabled toggle
- desktop MCP panel
- memory limit

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`
- `~/.hermes/profiles/<active>/config.yaml`

_Importance: 5 · Confidence: 1_

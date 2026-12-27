---
type: file_edit
title: Correct agentmemory wrapper path in macOS sandbox troubleshooting skill
description: One-line doc fix replacing a deleted Kilo-specific hook path with the generic agentmemory hooks path
resource: agentmemory://observation/obs_mt5kw55o_eec3170c1c68
tags: ["agentmemory MCP bridge", "macOS MCP sandbox troubleshooting", "wrapper script path", "documentation correction", "file_edit"]
timestamp: 2026-08-23T09:02:00.730515+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 4
confidence: 1
---
# Summary

A documentation correction was applied to a macOS MCP sandbox troubleshooting skill, fixing the wrapper path so the verified example points at the active agentmemory hooks directory rather than a deleted Kilo-specific one. This keeps the skill's documented example accurate for future sessions.

## Facts
- Edited /Users/davec/.hermes/skills/mcp/macos-mcp-sandbox-troubleshooting/SKILL.md, replacing /Volumes/AI/agentmemory-kilo-hooks/agentmemory-wrapper.sh with /Volumes/AI/agentmemory-hooks/agentmemory-wrapper.sh
- Change is in the "Verified example (this session)" section near line 92 (hunk @@ -92,7 +92,7 @@)
- Context states the agentmemory MCP bridge had pointed at the deleted Kilo wrapper; the real entrypoint is /Volumes/AI/agentmemory/dist/standalone.mjs (the AM service's own build), after ~/agentmemory was moved via Finder and repointed to /Users/davec/agentmemory/dist/standalone.mjs
- Patch reported success: true, linter skipped because no linter exists for .md files

## Concepts
- agentmemory MCP bridge
- macOS MCP sandbox troubleshooting
- wrapper script path
- documentation correction

## Files
- `/Users/davec/.hermes/skills/mcp/macos-mcp-sandbox-troubleshooting/SKILL.md`

_Importance: 4 · Confidence: 1_

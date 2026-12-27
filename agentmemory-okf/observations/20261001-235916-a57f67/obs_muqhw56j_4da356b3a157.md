---
type: file_write
title: Created Hermes real prompt payload measurement script
description: Diagnostic Python script to inspect installed Hermes prompt components and recent session dumps
resource: agentmemory://observation/obs_muqhw56j_4da356b3a157
tags: ["Hermes agent", "MCP tool schema discovery", "prompt payload measurement", "Python diagnostic script", "SKILL.md descriptions", "system prompt builder", "session request dumps", "file_write"]
timestamp: 2026-10-02T05:00:53.944651+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 4
confidence: 1
---
# Summary

A diagnostic script was written to measure the actual prompt payload used by the running Hermes install. It combines MCP schema discovery, core toolset counts, SKILL.md description sizing, build_system_prompt signature inspection, and recent session request dumps. This helps identify real prompt token overhead and integration details.

## Facts
- Wrote a 2060-byte Python script at /private/tmp/hermes-verify-realprompt.py; lint status ok, verified true, and dirs_created true.
- Script is intended to measure the real prompt payload, including system prompt and tool schemas, from the running Hermes install.
- It adds ~/.hermes/hermes-agent to sys.path, imports tools.registry, and attempts to inspect agent.mcp_client for schema or discovery function candidates.
- It reports the number of core toolsets from toolsets._HERMES_CORE_TOOLS.
- It scans ~/.hermes/skills/**/SKILL.md recursively, reads up to 2000 characters per skill file, sums description line lengths, and estimates token count by dividing by 3.7.
- It inspects agent.prompt_builder.build_system_prompt and prints its parameter names.
- It searches ~/.hermes/sessions for recent JSON and dump files by mtime, reports the count, and lists up to five with timestamp, path, and size.

## Concepts
- Hermes agent
- MCP tool schema discovery
- prompt payload measurement
- Python diagnostic script
- SKILL.md descriptions
- system prompt builder
- session request dumps

## Files
- `/private/tmp/hermes-verify-realprompt.py`

_Importance: 4 · Confidence: 1_

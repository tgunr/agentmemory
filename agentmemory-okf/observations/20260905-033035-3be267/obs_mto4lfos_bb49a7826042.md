---
type: FileRead
title: Read tail of send_message_tool.py showing lazy plugin-compat layer
description: Lines 2820-2843 of /Users/davec/.hermes/hermes-agent/tools/send_message_tool.py
resource: agentmemory://observation/obs_mto4lfos_bb49a7826042
tags: ["PEP 562 lazy module attributes", "lazy imports to avoid import cycles", "plugin compatibility layer", "merge conflict marker", "fileread"]
timestamp: 2026-09-05T08:33:24.649271+00:00
source: agentmemory
session_id: 20260905_033035_3be267
importance: 5
confidence: 1
---
# Summary

Read the end of send_message_tool.py, revealing a PEP 562 lazy module __getattr__ that provides backward-compatible plugin aliases (e.g., redact_sensitive_text) by deferring imports to avoid cycles. The preceding comments list the shared transport callers across cron, CLI, dashboard, and MCP server. A stray '>>>>>>> origin/main' conflict marker appears at the file's end, suggesting an unresolved merge state.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tools/send_message_tool.py, 2843 total lines, 133972 bytes
- Comment block documents _send_via_adapter as shared transport used by cron/scheduler.py, hermes_cli/send_cmd.py, gateway kanban notifier, and mcp_serve.py
- _PLUGIN_COMPAT_LAZY dict maps 'redact_sensitive_text' to ('agent.redact', 'redact_sensitive_text')
- Module-level __getattr__ implements PEP 562 lazy attribute resolution using importlib.import_module to avoid import cycles
- Lazy loader calls hermes_cli.plugin_compat.warn_once before delegating to the target module attribute
- Content ends with '>>>>>>> origin/main' merge-conflict marker at line 2843

## Concepts
- PEP 562 lazy module attributes
- lazy imports to avoid import cycles
- plugin compatibility layer
- merge conflict marker

## Files
- `/Users/davec/.hermes/hermes-agent/tools/send_message_tool.py`

_Importance: 5 · Confidence: 1_

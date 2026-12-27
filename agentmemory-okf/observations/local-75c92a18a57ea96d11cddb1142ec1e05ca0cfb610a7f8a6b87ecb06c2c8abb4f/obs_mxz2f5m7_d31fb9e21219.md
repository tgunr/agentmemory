---
type: CommandRun
title: Inspected tool-search deferral config and deferral implementation
description: Read config_defaults.py lines 1920-1960 and tools/deferral.py lines 1-60
resource: agentmemory://observation/obs_mxz2f5m7_d31fb9e21219
tags: ["progressive tool disclosure", "tool search bridge", "deferred tools", "config defaults", "MCP and plugin tools", "commandrun"]
timestamp: 2026-12-22T18:56:49.711921+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

The agent inspected configuration defaults and the deferral module to understand how tools are progressively disclosed. The config shows a tiered tool-search bridge with listing budgets and a broad default deferral set covering cold and event-triggered tools. This matters for modeling the model-visible tool array and runtime fallback behavior.

## Facts
- config_defaults.py sets max_session_kernels to 4.
- Tool Search is enabled with value "auto", meaning it activates when at least one deferred tool exists; "on" is an alias and "off" is pass-through.
- Tool Search defaults include threshold_pct 5, search_default_limit 5, max_search_limit 25, listing "auto", and listing_max_tokens 4000.
- Tiered behavior: tier 0 has no deferred tools and all tools eager; tier 1 includes a bridge plus a name-and-description manifest when it fits, degrading to names-only; tier 2 uses a bare bridge plus a one-line-per-server summary for very large catalogs.
- The default defer list includes computer_use, session_search, image_generate, todo_list, process_manage, cronjob_manage, browser_vault, text_to_speech, drive_preview, gui_tour, desktop_preview, annotate_preview, manage_catalog, show_tip, desktop_project, close_terminal, set_theme, read_terminal, read_window_below, and focus_pane; output was truncated after focus_pane so more entries may exist.
- tools/deferral.py documents that three bridge tools, tool_search, tool_describe, and tool_call, replace hidden MCP/plugin tools and curated event-triggered core tools in the model-visible array.
- Working-set core tools stay eager, while the defer list can include cold event-triggered built-ins and plugin/MCP tools.
- An explicit defer list replaces the default list wholesale; an empty list keeps every tool eager, and the runtime fallback in tools/deferral.py derives from the config value.

## Concepts
- progressive tool disclosure
- tool search bridge
- deferred tools
- config defaults
- MCP and plugin tools

## Files
- `~/.hermes/hermes-agent/hermes_cli/config_defaults.py`
- `~/.hermes/hermes-agent/tools/deferral.py`

_Importance: 4 · Confidence: 1_

---
type: CommandRun
title: Browser provider availability check returns unavailable
description: Diagnostic Python command executed in hermes-agent venv
resource: agentmemory://observation/obs_mudtvrpi_42439bd7b551
tags: ["Browser provider configuration", "Tool backend helpers", "Browser-use integration", "commandrun"]
timestamp: 2026-09-23T08:15:31.587066+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 5
confidence: 1
---
# Summary

A diagnostic Python command inspected the browser tool backend in the hermes-agent environment. It confirmed read_selection('browser') resolves to 'browser-use', but BrowserUseBrowserProvider reports unavailable with no configuration present (managed_mode, base_url, and api_key all None). This indicates the browser-use provider is not configured or available in the current environment.

## Facts
- read_selection('browser') returns 'browser-use'
- BrowserUseBrowserProvider.is_available() returns False
- _get_config_or_none() returns None
- managed_mode, base_url, and api_key are all None
- Command executed in /Users/davec/.hermes/hermes-agent using ./.venv/bin/python
- Exit code 0, no error reported

## Concepts
- Browser provider configuration
- Tool backend helpers
- Browser-use integration

## Files
- `tools/tool_backend_helpers.py`
- `plugins/browser/browser_use/provider.py`

_Importance: 5 · Confidence: 1_

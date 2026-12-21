---
type: Error
title: web_extract fails: Brave Search backend is search-only
description: Attempt to fetch Kilo gateway API reference doc blocked by backend config
resource: agentmemory://observation/obs_mwurf6kp_667a86ba81bd
tags: ["web_extract", "web extraction backend configuration", "web.extract_backend", "search-only backend limitation", "Kilo gateway API reference", "GitHub raw document fetching", "error"]
timestamp: 2026-11-24T13:58:08.137516+00:00
source: agentmemory
session_id: local-1ac3a257f2001a5841856bf510bbc4117960fb57ebe3302769932e9d4577c51e
importance: 3
confidence: 1
---
# Summary

The agent tried to read the Kilo-Org/kilocode gateway API reference markdown from GitHub using hermes_tools.web_extract, but extraction is unsupported because the active web backend is Brave Search (Free), which can only search. To proceed, web.extract_backend must be set to one of firecrawl, tavily, keenable, exa, or parallel, or the doc must be fetched another way (e.g., raw.githubusercontent URL via a different fetch tool).

## Facts
- Called web_extract via execute_code on https://github.com/Kilo-Org/kilocode/blob/main/packages/kilo-docs/pages/gateway/api-reference.md with char_limit=5000
- Result: {'success': False, 'error': 'Brave Search (Free) is a search-only backend and cannot extract URL content. Set web.extract_backend to firecrawl, tavily, keenable, exa, or parallel.'}
- Outer tool call status was ok (exit_code 0, 40 ms), but the inner tool_errors entry records the web_extract failure
- The script printed the dict rather than raising, so parsing output requires inspecting the 'success'/'error' keys
- Kernel ran in session mode, reused=true, execution_count=2, state_reset=false
- The target document is the Kilo Code gateway API reference (markdown doc under packages/kilo-docs/pages/gateway/)

## Concepts
- web_extract
- web extraction backend configuration
- web.extract_backend
- search-only backend limitation
- Kilo gateway API reference
- GitHub raw document fetching

_Importance: 3 · Confidence: 1_

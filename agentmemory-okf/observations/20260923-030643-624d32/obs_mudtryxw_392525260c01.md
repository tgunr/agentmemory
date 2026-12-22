---
type: FileRead
title: Read tool_backend_helpers.py shared helpers
description: First 60 lines of tool backend selection module
resource: agentmemory://observation/obs_mudtryxw_392525260c01
tags: ["tool backend selection", "Nous Tool Gateway entitlement", "modal mode normalization", "browser provider normalization", "fileread"]
timestamp: 2026-09-23T08:12:34.337383+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 3
confidence: 1
---
# Summary

Read the first 60 lines of tool_backend_helpers.py via sed. The module contains shared helpers for tool backend selection, including Nous Tool Gateway entitlement gating, unavailable gateway messaging, browser cloud provider normalization, and modal mode coercion with defaults.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tools/tool_backend_helpers.py
- Module provides shared helpers for tool backend selection
- Constants: _DEFAULT_BROWSER_PROVIDER="local", _DEFAULT_MODAL_MODE="auto", _VALID_MODAL_MODES={"auto","direct","managed"}
- Function managed_nous_tools_enabled checks Nous Tool Gateway entitlement via get_nous_portal_account_info
- Function nous_tool_gateway_unavailable_message returns account-aware guidance for unavailable gateway
- Function normalize_browser_cloud_provider normalizes browser provider key with local default
- Function coerce_modal_mode validates modal mode against valid set with auto default; aliased as normalize_modal_mode

## Concepts
- tool backend selection
- Nous Tool Gateway entitlement
- modal mode normalization
- browser provider normalization

## Files
- `/Users/davec/.hermes/hermes-agent/tools/tool_backend_helpers.py`

_Importance: 3 · Confidence: 1_

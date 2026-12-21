---
type: discovery
title: Described BTT trigger JSON validation tool schema
description: tool_describe returned the parameter schema for mcp__BTT__validate_btt_trigger_json
resource: agentmemory://observation/obs_mwzax2h9_410aac3b8482
tags: ["BetterTouchTool (BTT)", "BTT trigger JSON schema validation", "BTTPredefinedActionType", "BTTTriggerClass", "BTTAdditionalActionData", "MCP tool schema inspection", "discovery"]
timestamp: 2026-11-27T18:15:00.045594+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 2
confidence: 1
---
# Summary

The agent inspected the schema of the BetterTouchTool trigger JSON validation tool. It confirms the tool can pre-validate trigger/action JSON (syntax, action IDs, trigger classes, typed actionData keys/ranges) without importing, and supports partial-update validation via existing_trigger_uuid plus a replace_action_data merge toggle.

## Facts
- Tool: mcp__BTT__validate_btt_trigger_json — validates BetterTouchTool trigger/action JSON without importing it.
- Checks JSON syntax, that BTTPredefinedActionType is a real action ID, and that BTTTriggerClass is a real trigger class.
- For actions with a typed configuration schema, validates BTTAdditionalActionData keys exist, have plausible value types, are within allowed ranges/selectable values, and that dependent keys take effect with the provided values.
- Unknown root properties that import would discard are reported as errors; unverified actionData keys are warnings with did-you-mean suggestions.
- Recurses through all action categories and menu children.
- Parameters: trigger_json (string, required — single object or non-empty array, supports abbreviations © = BTT, $ = BTTMenu, § = BTTMenuItem), existing_trigger_uuid (string, optional for partial update validation), replace_action_data (boolean, default false — replace BTTAdditionalActionData rather than merge).
- Validation is partial, so a pass does not guarantee runtime behavior; recommended before creating a configuration.

## Concepts
- BetterTouchTool (BTT)
- BTT trigger JSON schema validation
- BTTPredefinedActionType
- BTTTriggerClass
- BTTAdditionalActionData
- MCP tool schema inspection

_Importance: 2 · Confidence: 1_

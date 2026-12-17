---
type: discovery
title: Lookup BTT Keyboard Shortcut Trigger Definition
description: Retrieving documentation for BTTTriggerClass BTTTriggerTypeKeyboardShortcut
resource: agentmemory://observation/obs_mwzaww48_701bc5f3f9ad
tags: ["BetterTouchTool (BTT)", "Keyboard Shortcut Trigger", "macOS virtual key codes", "Modifier key flags", "discovery"]
timestamp: 2026-11-27T18:14:51.800052+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

The tool retrieved the technical specification for BetterTouchTool (BTT) keyboard shortcut triggers. This includes property types, specific key code ranges, and a JSON schema example for constructing shortcut triggers.

## Facts
- BTTTriggerClass for keyboard shortcuts is "BTTTriggerTypeKeyboardShortcut"
- BTTShortcutKeyCode uses macOS virtual key codes; special keys use codes 1000+
- BTTShortcutModifierKeys uses numeric flags; Fn flag is 8388608
- BTTTriggerOnDown: 1 for key down (default), 0 for key up
- BTTKeyboardShortcutPerformDefaultOnAdvancedConditionMismatch handles event passthrough if conditions fail

## Concepts
- BetterTouchTool (BTT)
- Keyboard Shortcut Trigger
- macOS virtual key codes
- Modifier key flags

_Importance: 5 · Confidence: 1_

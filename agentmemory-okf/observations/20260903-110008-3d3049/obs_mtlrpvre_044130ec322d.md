---
type: CommandRun
title: Looked up BetterTouchTool trigger definitions via MCP
description: Local run_javascript call requested line 571 and returned BetterTouchTool trigger/config documentation
resource: agentmemory://observation/obs_mtlrpvre_044130ec322d
tags: ["BetterTouchTool", "BTTTriggerConfig", "Touch Bar icons", "OSC messages", "trigger JSON configuration", "commandrun"]
timestamp: 2026-09-03T16:57:24.740818+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A local MCP JavaScript lookup was run to retrieve BetterTouchTool trigger definitions around line 571. The result supplied detailed configuration schemas and JSON examples for custom menu bar icons, variable changes, and OSC messages. The truncation means any subsequent trigger sections remain unknown.

## Facts
- The terminal command used curl against local MCP endpoint http://127.0.0.1:64832/mcp and called run_javascript to execute ai.lookup_btt_trigger_definition({line_number: 571}).
- The returned documentation described Custom Menu Bar Icons triggers: 674 Menu Bar Icon, 680 Menu Bar Icon with AppleScript content, 681 Menu Bar Icon with Shell Script content, and 803 Always Hidden Status Item that runs actions without showing an icon.
- These are configured with BTTTriggerConfig using Touch Bar-style properties for icon, font, color, and optional script.
- Relevant properties include BTTTouchBarButtonColor (background RGBA), BTTTouchBarFontColor (text RGBA), BTTTouchBarButtonFontSize, BTTTouchBarOnlyShowIcon (0/1), BTTTouchBarItemSFSymbolDefaultIcon (SF Symbol name), BTTTouchBarItemIconWidth, BTTTouchBarItemIconHeight, BTTTouchBarScriptUpdateInterval (seconds for 680/681), BTTTouchBarAppleScriptString (for 680), and BTTTouchBarShellScriptString (for 681).
- An example 674 trigger JSON uses BTTTriggerType 674, BTTTriggerClass BTTTriggerTypeOtherTriggers, icon star.fill, icon width/height 18, BTTTouchBarOnlyShowIcon 1, and BTTActionsToExecute with BTTPredefinedActionType 45.
- The documentation also covered Variable Value Changed trigger 789, using BTTAdditionalConfiguration as the variable name to watch and an example action BTTPredefinedActionType 172 with BTTNotificationText.
- It covered OSC Message Received trigger 850, fired by BetterTouchTool's built-in OSC receiver after enabling it under Variables & Scripting > OSC, with default listen address 127.0.0.1 and port 8000.
- For OSC, BTTGestureConfig is an address filter or regex that must match the whole incoming address (empty matches any), and available variables include BTTOSCAddress, BTTOSCArgsJSON, BTTOSCArg0, BTTOSCArg0Type, BTTOSCPath0, BTTOSCSourceHost, BTTOSCReceiveCounter, plus indexed variants.
- An example OSC trigger uses BTTTriggerType 850, BTTGestureConfig /btt/fader1, and action BTTPredefinedActionType 172 with BTTNotificationText.
- The output was truncated after the heading "Left-Click Dock App Icon", so later trigger definitions were not included.

## Concepts
- BetterTouchTool
- BTTTriggerConfig
- Touch Bar icons
- OSC messages
- trigger JSON configuration

_Importance: 5 · Confidence: 1_

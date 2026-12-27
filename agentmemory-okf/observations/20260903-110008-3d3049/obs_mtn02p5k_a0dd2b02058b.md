---
type: discovery
title: BetterTouchTool Swift action plugin reference retrieved
description: Documentation for creating custom action plugins via MCP run_javascript
resource: agentmemory://observation/obs_mtn02p5k_a0dd2b02058b
tags: ["BetterTouchTool action plugin", "Swift plugin compilation", "BTTActionPluginInterface", "discovery"]
timestamp: 2026-09-04T13:39:05.812271+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

Retrieved reference documentation for creating BetterTouchTool custom action plugins in Swift. The docs cover file placement, metadata comments, the BTTActionPluginInterface protocol, and the recommended compile_swift_plugin workflow. This informs subsequent plugin development tasks.

## Facts
- Action plugins add new action types to BetterTouchTool, appearing under "Custom Plugin Actions" in the action selector
- Swift source plugins require a single .swift file placed in ~/Library/Application Support/BetterTouchTool/Plugins/
- Command Line Developer Tools must be installed for compilation
- BTT detects, compiles, and loads the .swift file automatically
- Metadata comments: BTT-Plugin-Name, BTT-Plugin-Identifier, BTT-Plugin-Type (must be "Action"), BTT-Plugin-Icon (SF Symbol), BTT-AI-Managed
- Preferred compilation method is the compile_swift_plugin tool with source_code and plugin_file_name parameters
- Writing .swift files via run_javascript is discouraged due to JS escaping corrupting Swift string interpolation and backslash sequences
- Plugin class must conform to BTTActionPluginInterface with delegate property, configurationFormItems(), and executeAction(withConfiguration:completionBlock:)

## Concepts
- BetterTouchTool action plugin
- Swift plugin compilation
- BTTActionPluginInterface

## Files
- `~/Library/Application Support/BetterTouchTool/Plugins/`

_Importance: 5 · Confidence: 1_

---
type: WebFetch
title: PopClip Config.plist documentation retrieved via web search
description: Searched for PopClip extension Config.plist keys, options, requirements, and action script docs
resource: agentmemory://observation/obs_mxubrtak_058148d1c8d8
tags: ["PopClip extension", "Config.plist", "PopClip extension development", "webfetch"]
timestamp: 2026-12-19T11:19:45.932866+00:00
source: agentmemory
session_id: local-00ccf84c335c67ad55ce1895147573a4337d30fde9ac02ae31bcf2d13509d643
importance: 4
confidence: 1
---
# Summary

A web search was performed to locate PopClip extension Config.plist documentation. The search returned the official config.md from popclip.app/dev and a GitHub repository, revealing the structure of extension configuration including top-level properties, the options array with identifiers and types, entitlements for JavaScript extensions, and action definitions.

## Facts
- web_search tool called with query: "PopClip extension Config.plist keys Options Requirements Action Script documentation"
- Result 1: config.md at https://www.popclip.app/dev/config.md documents PopClip extension configuration dictionary
- Top-level Config.plist keys include: name (required), popclip version (integer build number), options (array), entitlements (network/dynamic/script for JS extensions), action or actions (dictionary or array), shell script rationale
- Options array defines user preferences saved in PopClip preferences; option dictionary keys include identifier (required, passed to script), type, and values (required for multiple type)
- Option types include string (text field) and multiple (multiple choice list requiring values array)
- Result 2: GitHub repo twinproject/popClip_ext also documents Config.plist structure with keys like Required Software Version and Actions
- Tool call completed successfully in 861ms with no errors

## Concepts
- PopClip extension
- Config.plist
- PopClip extension development

## Files
- `https://www.popclip.app/dev/config.md`
- `https://github.com/twinproject/popClip_ext`

_Importance: 4 · Confidence: 1_

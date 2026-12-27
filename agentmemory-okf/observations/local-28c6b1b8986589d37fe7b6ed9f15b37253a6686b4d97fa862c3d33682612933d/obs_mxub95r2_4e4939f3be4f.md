---
type: WebFetch
title: PopClip JavaScript Environment Documentation
description: Fetched dev docs for JS environment, action properties, and external scripts
resource: agentmemory://observation/obs_mxub95r2_4e4939f3be4f
tags: ["PopClip JavaScript environment", "popclip global API", "popclip.d.ts type definitions", "secure JS sandbox", "webfetch"]
timestamp: 2026-12-19T11:05:15.614055+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 5
confidence: 1
---
# Summary

Fetched PopClip developer documentation covering the JavaScript environment. The pages document the global popclip object (input, context, modifiers, options), plus util, pasteboard, and print globals. Content was truncated, so methods and other sections (libraries, module resolution, async, network, TypeScript, test harness) were only partially captured.

## Facts
- PopClip JS environment runs in a secure sandbox with no filesystem access
- popclip global provides input.text, input.matchedText, input.regexResult, input.html, input.markdown, input.data.urls
- popclip.context exposes browserUrl, browserTitle, appName, appIdentifier
- popclip.modifiers exposes command, option, shift, control booleans
- popclip.options holds user-configured option values (strings or booleans)
- Global util, pasteboard, and print() are available alongside popclip
- API definitions available in popclip.d.ts TypeScript definitions file
- Output was truncated at ~4200 chars per page; three URLs fetched

## Concepts
- PopClip JavaScript environment
- popclip global API
- popclip.d.ts type definitions
- secure JS sandbox

## Files
- `https://www.popclip.app/dev/js-environment`
- `https://www.popclip.app/dev/action-properties`
- `https://www.popclip.app/dev/calling-external-scripts`

_Importance: 5 · Confidence: 1_

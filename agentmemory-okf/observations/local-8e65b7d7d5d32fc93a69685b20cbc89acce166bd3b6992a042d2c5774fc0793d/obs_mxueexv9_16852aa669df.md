---
type: Search
title: PopClip URL scheme and extension action documentation found
description: web_search for PopClip URL scheme run extension action with text popclip:// documentation
resource: agentmemory://observation/obs_mxueexv9_16852aa669df
tags: ["PopClip URL scheme", "PopClip extension action", "popclip.openUrl", "macOS 自定义 URL 方案", "search"]
timestamp: 2026-12-19T12:33:44.181850+00:00
source: agentmemory
session_id: local-8e65b7d7d5d32fc93a69685b20cbc89acce166bd3b6992a042d2c5774fc0793d
importance: 5
confidence: 1
---
# Summary

Searched for PopClip URL scheme documentation to understand how to run extension actions with text via popclip://. Found official developer docs confirming that Open URL actions support custom schemes and placeholders for selected text, and that JavaScript actions can invoke popclip.openUrl()/popclip.openTemplateUrl(). This informs how to design a PopClip extension that passes selected text to a custom URL scheme.

## Facts
- PopClip Open URL actions use a url field with {popclip text} or *** as placeholder for selected text
- Custom URL schemes (e.g. maps://?q={popclip text}) are supported; macOS opens them in the default app for the scheme
- JavaScript actions can call popclip.openUrl() and popclip.openTemplateUrl() to open URLs programmatically
- Extension definitions are YAML blocks with name, icon, and url fields, activated by selecting text starting with # popclip
- Source docs: https://www.popclip.app/dev/all and https://www.popclip.app/dev/url-actions

## Concepts
- PopClip URL scheme
- PopClip extension action
- popclip.openUrl
- macOS 自定义 URL 方案

## Files
- `https://www.popclip.app/dev/all`
- `https://www.popclip.app/dev/url-actions`

_Importance: 5 · Confidence: 1_

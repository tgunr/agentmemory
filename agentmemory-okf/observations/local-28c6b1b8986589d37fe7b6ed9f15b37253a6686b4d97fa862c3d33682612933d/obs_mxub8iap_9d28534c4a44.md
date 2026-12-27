---
type: WebFetch
title: Read PopClip developer docs: script variables, shell script actions, options
description: Browser fetch of PopClip extension contract documentation
resource: agentmemory://observation/obs_mxub8iap_9d28534c4a44
tags: ["PopClip extension", "shell script action", "script variables", "captureHtml", "webfetch"]
timestamp: 2026-12-19T11:04:45.217944+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 5
confidence: 1
---
# Summary

Read three PopClip developer doc pages (script variables, shell script actions, options) to understand the extension contract. The fetched content confirms the variable naming scheme and which captures require captureHtml, with the output truncated before full modifier-value and options details.

## Facts
- PopClip classic script actions (shell/AppleScript) receive env variables named POPCLIP_TEXT, POPCLIP_BROWSER_TITLE, POPCLIP_OPTION_FOO, etc.
- All variable values are strings; empty string when unavailable.
- POPCLIP_TEXT is the regex-matched text; POPCLIP_FULL_TEXT is the entire selected plain text.
- POPCLIP_HTML, POPCLIP_RAW_HTML, POPCLIP_MARKDOWN require captureHtml to be set.
- POPCLIP_URLENCODED_TEXT provides URL-encoded matched text; POPCLIP_URLS gives newline-separated detected web URLs.
- POPCLIP_MODIFIER_FLAGS reports held modifier keys; POPCLIP_BUNDLE_IDENTIFIER and POPCLIP_APP_NAME identify source app.
- In JavaScript actions, variables live on the global `popclip` object instead of env vars.
- AppleScript uses {popclip text}-style placeholders rather than env vars.

## Concepts
- PopClip extension
- shell script action
- script variables
- captureHtml

_Importance: 5 · Confidence: 1_

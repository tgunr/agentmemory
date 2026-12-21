---
type: Search
title: PopClip JavaScript API Action and Extension documentation
description: web_search for PopClip extension API pasteboard.text requirements
resource: agentmemory://observation/obs_mxuedotj_efbfe5a4277f
tags: ["PopClip JavaScript API", "extension requirements", "pasteboard", "PopClip 拡張機能要件", "search"]
timestamp: 2026-12-19T12:32:45.799095+00:00
source: agentmemory
session_id: local-47860c1ef7c7ccac4f84a5f1cb30703a83f01900df40262eafef7fc3d099c3ad
importance: 5
confidence: 1
---
# Summary

Searched PopClip JavaScript extension API documentation to understand requirements and pasteboard behavior. Found that Action.requirements controls action visibility with default ["text"], and restorePasteboard governs pasteboard restoration after paste-result. This informs how to configure PopClip extensions for text selection handling.

## Facts
- Action interface has requirements property: array of condition strings including "!cut", "!copy", "!paste", "!text", "!url", "!formatting", "!isurl", "!urls", "!email", "!emails", "!path", "!option-${string}=${string}"
- Default requirements value is ["text"]; empty array [] means no requirements and action always appears; all specified requirements must be satisfied (AND logic)
- restorePasteboard boolean controls whether pasteboard is restored to original state after paste-result
- Action.regex property determines whether action appears in popup based on matched selected text; matchedText exposes first match
- Extension.actions can be a single Action or an array of actions subject to requirements and regex conditions
- Source URLs: https://www.popclip.app/dev/api/interfaces/Action.html and https://www.popclip.app/dev/api/interfaces/Extension.html

## Concepts
- PopClip JavaScript API
- extension requirements
- pasteboard
- PopClip 拡張機能要件

## Files
- `https://www.popclip.app/dev/api/interfaces/Action.html`
- `https://www.popclip.app/dev/api/interfaces/Extension.html`

_Importance: 5 · Confidence: 1_

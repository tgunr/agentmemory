---
type: discovery
title: Read PopClip requirements array documentation
description: Fetched https://www.popclip.app/dev/actions via browser_exec
resource: agentmemory://observation/obs_mxubg9pu_5e0b8ecd9181
tags: ["PopClip actions", "requirements array", "URL/email/path requirements", "regex filtering", "script environment variables", "JavaScript input API", "discovery"]
timestamp: 2026-12-19T11:10:47.346859+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 2
confidence: 1
---
# Summary

The agent read PopClip action documentation to understand how the requirements array filters and narrows selected text before an action runs. These details are useful for implementing and debugging PopClip actions that depend on URL, email, path, or option-based requirements.

## Facts
- PopClip requirements values include text, copy as a synonym for text, cut, paste, url, isurl, urls, email, emails, path, and formatting.
- Options can gate actions with option-foo=bar; boolean option values map to strings 1 and 0.
- Requirements are evaluated before regex; url, isurl, email, and path requirements narrow working text by keeping the matched URL, email, or path.
- url and isurl expand URLs to a full form with https:// if no scheme is present; email keeps only the matching address; path standardizes ~ and .. by expanding them.
- A regex is applied to the narrowed text; if it matches, the regex match is passed to the action, otherwise the action is hidden.
- Shell/AppleScript expose POPCLIP_TEXT/{popclip text} for narrowed text and POPCLIP_FULL_TEXT/{popclip full text} for the full selection.
- JavaScript exposes popclip.input.matchedText for narrowed text, popclip.input.regexResult for the match array with capture components, and popclip.input.text for the full string.
- Before strings can be cut, copy, paste, or paste-plain; all values can be used as after strings.
- After values include copy-result, paste-result, and preview-result; copy-result copies script text to the clipboard and shows a Copied notification, while paste-result pastes if Paste is available and otherwise copies.

## Concepts
- PopClip actions
- requirements array
- URL/email/path requirements
- regex filtering
- script environment variables
- JavaScript input API

_Importance: 2 · Confidence: 1_

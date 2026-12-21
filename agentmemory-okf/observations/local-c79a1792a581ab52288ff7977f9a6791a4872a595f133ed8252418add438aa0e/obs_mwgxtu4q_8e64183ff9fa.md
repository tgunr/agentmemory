---
type: discovery
title: image_urls parameter added to display_projection
description: Compared working tree vs committed version b0b1ff2e6d in gateway/session_controls.py
resource: agentmemory://observation/obs_mwgxtu4q_8e64183ff9fa
tags: ["function parameter addition", "image_urls", "git diff working tree vs commit", "discovery"]
timestamp: 2026-11-14T21:48:43.079649+00:00
source: agentmemory
session_id: local-c79a1792a581ab52288ff7977f9a6791a4872a595f133ed8252418add438aa0e
importance: 5
confidence: 1
---
# Summary

A terminal grep and git show comparison revealed that the image_urls parameter was added to display_projection between the committed version b0b1ff2e6d and the current working tree. The committed version had the signature (history, profile_home) while the working version has (history, profile_home, image_urls=True) and passes it through to _history_to_messages.

## Facts
- Working tree line 106: def display_projection(history, profile_home, image_urls=True)
- Committed version b0b1ff2e6d line 151: def display_projection(history, profile_home) with no image_urls parameter
- Working tree lines 160 and 164 reference and pass the image_urls parameter to _history_to_messages
- File path: /Users/davec/.hermes/hermes-agent/gateway/session_controls.py

## Concepts
- function parameter addition
- image_urls
- git diff working tree vs commit

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/session_controls.py`

_Importance: 5 · Confidence: 1_

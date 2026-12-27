---
type: discovery
title: drive_preview tool specification retrieved via tool_describe
description: post_tool_call hook output describing desktop preview-pane automation capabilities
resource: agentmemory://observation/obs_mxyp5wzu_955ffb89737c
tags: ["drive_preview", "desktop preview pane automation", "UI element refs", "delta inventory", "browser_vault", "desktop_preview", "discovery"]
timestamp: 2026-12-22T12:45:43.626393+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 3
confidence: 1
---
# Summary

A tool_describe call returned the full specification for drive_preview, a desktop preview-pane automation tool. It defines a ref-based interaction model where elements are inventoried once and subsequent actions return deltas, with strict security rules prohibiting sensitive input and directing vault use for authentication forms. This matters because it governs how the agent must drive the desktop_preview page safely and efficiently.

## Facts
- Tool name: drive_preview, described through tool_describe call
- Always start with action='elements' to inventory clickable/typable items as refs (e.g., 'btn-sign-in') with role/label/value
- Refs survive re-renders and only die on navigation; after first inventory, actions return DELTA (added/changed/removed/rebound)
- Supported actions: elements, click, hover, type (submit=true presses Enter), scroll, press, strobe, back, forward, reload
- Never type passwords, card numbers, CVC, or codes with this tool; use browser_vault for login/checkout/2FA forms
- For in-app page pass target=preview (default); page text only via desktop_preview action=read
- Printable press on body/html is refused unless allow_shortcut=true

## Concepts
- drive_preview
- desktop preview pane automation
- UI element refs
- delta inventory
- browser_vault
- desktop_preview

_Importance: 3 · Confidence: 1_

---
type: WebFetch
title: Inspected PopClip TypeScript API definitions
description: Checked feedback and status methods in popclip.d.ts
resource: agentmemory://observation/obs_mxubb7on_6d365f44261f
tags: ["PopClip extension API", "TypeScript definitions", "User feedback methods", "webfetch"]
timestamp: 2026-12-19T11:06:51.431814+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 4
confidence: 1
---
# Summary

Browser automation fetched the PopClip type definitions and searched for feedback-related APIs. The definitions expose methods for showing success/failure indicators, displaying text, opening settings, and returning a sign-in-required error.

## Facts
- Retrieved https://www.popclip.app/dev/popclip.d.ts successfully.
- Found showSuccess(): void and showFailure(): void for success/failure indicators.
- Found showText(text, options?) for displaying text to the user.
- Found showSettings(): void to open extension settings.
- Found signInRequiredError(message?): Error for invalid stored credentials.

## Concepts
- PopClip extension API
- TypeScript definitions
- User feedback methods

_Importance: 4 · Confidence: 1_

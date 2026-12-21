---
type: discovery
title: Loaded macos-computer-use skill for background GUI automation
description: Skill docs for driving the macOS desktop via computer_use without disturbing the user
resource: agentmemory://observation/obs_mt7hiehv_80efd6b39f6d
tags: ["macOS computer use", "GUI automation", "accessibility tree (AX)", "screenshot object markup (SOM)", "background automation", "discovery"]
timestamp: 2026-08-24T17:02:53.152407+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 3
confidence: 1
---
# Summary

The agent loaded the macos-computer-use skill to learn how to automate the macOS GUI through the computer_use tool. The skill defines a background workflow of capture, click-by-element-index, and verify-by-recapture so desktop automation does not interrupt the user. This matters because any model can use the same tool without a provider-specific schema.

## Facts
- The computer_use tool drives the macOS desktop in the background, leaving the user's cursor, keyboard focus, and Spaces untouched.
- Canonical workflow: capture first with mode="som" and an app name, then click by element index (element=N) rather than pixel coordinates; re-capture or set capture_after=True to verify state-changing actions.
- Capture modes: som (screenshot plus numbered overlays and AX index), vision (plain screenshot), ax (AX tree only, no image).
- Actions include capture, click, double_click, right_click, middle_click, drag, scroll, type, key, wait, list_apps, and focus_app; element actions accept modifiers and optional capture_after.
- Background rules: never set raise_window=True unless the user explicitly asks, and scope captures to an app to keep results clean.

## Concepts
- macOS computer use
- GUI automation
- accessibility tree (AX)
- screenshot object markup (SOM)
- background automation

_Importance: 3 · Confidence: 1_

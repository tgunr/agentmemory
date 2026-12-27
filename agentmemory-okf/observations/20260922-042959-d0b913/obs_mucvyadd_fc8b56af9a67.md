---
type: CommandRun
title: Verified Hermes app accessibility attributes via Swift AX script
description: Ran /tmp/hermes-verify-ax.swift to inspect window attributes of running macOS apps
resource: agentmemory://observation/obs_mucvyadd_fc8b56af9a67
tags: ["macOS Accessibility API", "AXUIElement", "ApplicationServices framework", "window attribute verification", "commandrun"]
timestamp: 2026-09-22T16:25:42.142769+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

A Swift script was executed to verify macOS Accessibility (AX) attributes for running applications, specifically targeting Hermes. The output confirms Hermes is running (pid 48133) with an AXStandardWindow titled "Hermes", but AXResizeable and AXGrowArea attributes are unsupported or invalid across all inspected windows, indicating those attributes cannot be relied upon for window resize detection in Hermes.

## Facts
- Swift script written to /tmp/hermes-verify-ax.swift using ApplicationServices and AppKit frameworks
- Hermes app found running with pid=48133
- Hermes window title: Optional(Hermes)
- Hermes window subrole: Optional(AXStandardWindow)
- AXResizeable and AXGrowArea attributes returned errors (-25205, -25200) for all inspected windows
- Script iterates CGWindowListCopyWindowInfo and queries AXUIElement attributes per unique app owner

## Concepts
- macOS Accessibility API
- AXUIElement
- ApplicationServices framework
- window attribute verification

## Files
- `/tmp/hermes-verify-ax.swift`

_Importance: 5 · Confidence: 1_

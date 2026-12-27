---
type: Error
title: Swift AX script fails due to undefined kAXResizeableAttribute
description: Compilation error when verifying macOS Accessibility window attributes
resource: agentmemory://observation/obs_mucvxcdl_397c9123de8a
tags: ["macOS Accessibility API", "AXUIElement", "ApplicationServices framework", "kAXResizableAttribute", "CGWindowListCopyWindowInfo", "error"]
timestamp: 2026-09-22T16:24:58.087932+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

A Swift script intended to verify macOS Accessibility window attributes failed to compile because kAXResizeableAttribute is not a valid constant in the ApplicationServices framework. The script enumerates on-screen windows, retrieves their AXUIElement representations, and attempts to print attributes including resizeability, subrole, and title. The likely fix is to replace kAXResizeableAttribute with kAXResizableAttribute.

## Facts
- Script written to /tmp/hermes-verify-ax.swift using ApplicationServices and AppKit frameworks
- Compilation error: cannot find 'kAXResizeableAttribute' in scope at line 24
- kAXResizeableAttribute does not exist in the ApplicationServices framework; likely intended constant is kAXResizableAttribute
- Script enumerates on-screen windows via CGWindowListCopyWindowInfo, maps to AXUIElement windows, and prints title, subrole, and resizeability
- Exit code was 0 because output was piped through head despite the compilation error

## Concepts
- macOS Accessibility API
- AXUIElement
- ApplicationServices framework
- kAXResizableAttribute
- CGWindowListCopyWindowInfo

## Files
- `/tmp/hermes-verify-ax.swift`

_Importance: 4 · Confidence: 1_

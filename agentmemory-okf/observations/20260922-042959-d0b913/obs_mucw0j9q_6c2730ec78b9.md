---
type: CommandRun
title: Swift AX write script fails to compile due to CGFloat String conversion
description: Testing macOS Accessibility API window positioning on OpenWarp pid 86074
resource: agentmemory://observation/obs_mucw0j9q_6c2730ec78b9
tags: ["macOS Accessibility API", "AXUIElement AXPosition AXSize", "Swift String to CGFloat conversion", "commandrun"]
timestamp: 2026-09-22T16:27:26.986351+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

A Swift script was written to verify whether macOS Accessibility API can reposition and resize windows, targeting OpenWarp pid 86074. It failed to compile because CGFloat() cannot be initialized directly from String values sourced from CommandLine.arguments. The arguments must first be converted to Double (or Float) before casting to CGFloat. No AX write test was actually performed against OpenWarp or Safari.

## Facts
- Created /tmp/hermes-verify-axwrite.swift via heredoc importing AppKit and ApplicationServices
- Script uses AXUIElementCreateApplication, AXUIElementCopyAttributeValue, AXUIElementSetAttributeValue to read/write AXPosition and AXSize
- Takes pid, x, y, w, h from CommandLine.arguments; attempted target OpenWarp pid 86074 at position 1700,200 size 1400x800
- Compilation failed: CGFloat has no initializer accepting String; CommandLine.arguments are Strings, must convert via Double() first
- Errors occurred for x, y, w, h argument parsing on line 5 of the script
- Control case planned: Safari window obtained via osascript unix id, but not reached due to compile failure
- Script prints before/after size and position, sleeps 700ms between write and read

## Concepts
- macOS Accessibility API
- AXUIElement AXPosition AXSize
- Swift String to CGFloat conversion

## Files
- `/tmp/hermes-verify-axwrite.swift`

_Importance: 5 · Confidence: 1_

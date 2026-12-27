---
type: CommandRun
title: Failed to write Swift size-test script to read-only root filesystem
description: Terminal command attempted to create /size-test.swift but filesystem is read-only
resource: agentmemory://observation/obs_mucw02df_3be17e9f9c04
tags: ["file system permissions", "Swift", "ApplicationServices", "CGWindowListCopyWindowInfo", "shell heredoc", "commandrun"]
timestamp: 2026-09-22T16:27:05.089426+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

A terminal command tried to create a Swift sizetest utility at /size-test.swift but failed because the root filesystem is read-only. The command included an || fallback to write to /tmp/hermes-verify-sizetest.swift, but only the read-only error appeared in the captured output. The Swift code was designed to take a process ID and query window information using ApplicationServices and Core Graphics APIs.

## Facts
- Command attempted to write Swift source code to /size-test.swift
- Shell reported "Read-only file system" when trying to open /size-test.swift for writing
- Fallback target path was /tmp/hermes-verify-sizetest.swift via heredoc
- Swift script imports AppKit and ApplicationServices frameworks
- Script accepts a PID argument and calls CGWindowListCopyWindowInfo to inspect on-screen windows
- Command exit code was 0 despite the write failure

## Concepts
- file system permissions
- Swift
- ApplicationServices
- CGWindowListCopyWindowInfo
- shell heredoc

## Files
- `/size-test.swift`
- `/tmp/hermes-verify-sizetest.swift`

_Importance: 3 · Confidence: 1_

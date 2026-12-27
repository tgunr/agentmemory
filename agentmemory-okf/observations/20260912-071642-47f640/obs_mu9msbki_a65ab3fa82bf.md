---
type: FileRead
title: React JSX null-props behavior in debug log
description: Read /tmp/kilo_jsx.txt showing React 19.2.7 jsx() edge cases
resource: agentmemory://observation/obs_mu9msbki_a65ab3fa82bf
tags: ["React JSX transform", "React 19.2.7", "jsx() runtime function", "fileread"]
timestamp: 2026-09-20T09:45:48.686973+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

Read a debug output file revealing that React 19.2.7's jsx() transform throws a TypeError when invoked without a props argument, specifically failing to read 'children' from undefined. Passing an explicit empty object jsx(C, {}) works correctly, producing a React element with null key and empty props. This indicates the JSX runtime requires a defined props object even when no props are intended.

## Facts
- React version is 19.2.7
- Calling jsx(C) with no props throws: Cannot read properties of undefined (reading 'children')
- Calling jsx(C, {}) succeeds with key=null and props={}
- File has 6 lines, 165 bytes, not truncated or binary

## Concepts
- React JSX transform
- React 19.2.7
- jsx() runtime function

## Files
- `/tmp/kilo_jsx.txt`

_Importance: 3 · Confidence: 1_

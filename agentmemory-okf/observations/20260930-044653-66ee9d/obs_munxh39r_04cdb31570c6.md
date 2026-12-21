---
type: CommandRun
title: Inspected cached CLI help for branch, compress, and fork
description: Python regex scan of a spillover skill/help file
resource: agentmemory://observation/obs_munxh39r_04cdb31570c6
tags: ["CLI utility commands", "session branching", "context compression", "regex text search", "Hermes CLI", "commandrun"]
timestamp: 2026-09-30T09:53:46.956015+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 2
confidence: 1
---
# Summary

A Python script inspected a local spillover cache file containing skill/help text to locate documentation for session and context commands. It found that /branch is aliased to /fork for branching the current session and that /compress manually compresses context. This clarifies command behavior for the CLI without modifying any files.

## Facts
- Executed Python code that opened /Users/davec/.hermes/cache/spillover/chatcmpl-tool-96d1a9b537544b40.txt and searched it for /branch, /compress, and fork
- Found /branch (/fork) documented as Branch the current session in a Utility commands section
- Found /compress documented as Manually compress context
- Execution succeeded with exit_code 0 and captured stdout of 1267 bytes

## Concepts
- CLI utility commands
- session branching
- context compression
- regex text search
- Hermes CLI

## Files
- `/Users/davec/.hermes/cache/spillover/chatcmpl-tool-96d1a9b537544b40.txt`

_Importance: 2 · Confidence: 1_

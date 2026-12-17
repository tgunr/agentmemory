---
type: CommandRun
title: Test basic-memory indexing and coexistence
description: Verify if basic-memory detects new files in its project directory
resource: agentmemory://observation/obs_mt4er0o4_392cab3fb8b7
tags: ["MCP providers", "file indexing", "agentmemory", "basic-memory", "commandrun"]
timestamp: 2026-08-22T13:22:17.760644+00:00
source: agentmemory
session_id: 20260822_074946_306990
importance: 5
confidence: 1
---
# Summary

The agent attempted to verify the coexistence of Hermes and basic-memory by creating a note within the basic-memory project directory. Although the file was successfully written, basic-memory status reported no changes, suggesting a potential delay or issue in the indexing process.

## Facts
- basic-memory project path is /Users/davec/basic-memory
- Created a test markdown file: /Users/davec/basic-memory/hermes-dual-test.md
- basic-memory status command returned "No changes" after file creation
- Hermes (agentmemory) and basic-memory are intended to coexist as separate MCP providers

## Concepts
- MCP providers
- file indexing
- agentmemory
- basic-memory

## Files
- `/Users/davec/basic-memory/hermes-dual-test.md`
- `/Users/davec/.basic-memory/config.json`

_Importance: 5 · Confidence: 1_

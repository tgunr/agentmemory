---
type: FileRead
title: Read logger.ts implementation
description: Analyzing the logging shim for agentmemory
resource: agentmemory://observation/obs_mshitr25_93b722902ed6
tags: ["logging shim", "singleton pattern", "OTEL (OpenTelemetry)", "stderr logging", "boot buffering", "fileread"]
timestamp: 2026-08-06T12:57:41.689299+00:00
source: agentmemory
session_id: 20260806_075424_18b5b4
importance: 5
confidence: 1
---
# Summary

The file implements a thin logging wrapper to prevent a massive refactor following the removal of `getContext()` in iii-sdk v0.11. It abstracts the new OTEL-based logging API into a familiar interface and manages startup noise via a buffering system.

## Facts
- The logger is a shim designed to decouple the codebase from iii-sdk v0.11 changes.
- It provides a singleton `logger` with `.info`, `.warn`, and `.error` methods to maintain compatibility with the old `getContext().logger` API.
- Logs are written to `stderr` in the format: `[agentmemory] <level> <msg> <json-fields>`.
- Includes a `bootLog` mechanism that buffers startup messages unless `AGENTMEMORY_VERBOSE` is enabled.
- The module handles circular references or BigInts in fields by falling back to plain message logging.

## Concepts
- logging shim
- singleton pattern
- OTEL (OpenTelemetry)
- stderr logging
- boot buffering

## Files
- `/Volumes/AI/agentmemory/src/logger.ts`

_Importance: 5 · Confidence: 1_

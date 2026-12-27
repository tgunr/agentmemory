---
type: CommandRun
title: Inspected compressed recovery module exports
description: grep on /opt/mcp/agentmemory/dist/compression-recovery-BAXxGCnA.mjs
resource: agentmemory://observation/obs_mxugrynk_155ea870066f
tags: ["module exports", "code minification / bundling", "compression-recovery module", "commandrun"]
timestamp: 2026-12-19T13:39:50.960161+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

A terminal grep was run against a minified compression-recovery module to identify its public exports, particularly compression-related functions. The command succeeded and revealed a set of single-letter export aliases used by the module's bundle.

## Facts
- Command exited 0 with no error; duration 158ms
- File inspected: /opt/mcp/agentmemory/dist/compression-recovery-BAXxGCnA.mjs
- Export aliases found include emptyAccessLog as $, getSearchIndex as A, SHUTDOWN_FLUSH_TIMEOUT_MS as At, stripPrivateData as Dt, scrubRecord as Et
- Search targeted parseCompressionXml and compress-related function exports

## Concepts
- module exports
- code minification / bundling
- compression-recovery module

## Files
- `/opt/mcp/agentmemory/dist/compression-recovery-BAXxGCnA.mjs`

_Importance: 4 · Confidence: 1_

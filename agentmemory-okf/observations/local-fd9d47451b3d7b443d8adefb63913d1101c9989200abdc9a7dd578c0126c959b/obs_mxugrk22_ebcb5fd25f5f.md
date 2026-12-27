---
type: CommandRun
title: Listed .mjs files in agentmemory dist directory
description: Searched for compression engine strings and listed bundled modules
resource: agentmemory://observation/obs_mxugrk22_ebcb5fd25f5f
tags: ["memory compression engine", "agent memory", "MJS modules", "commandrun"]
timestamp: 2026-12-19T13:39:32.042077+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 3
confidence: 1
---
# Summary

A terminal command searched the agentmemory dist directory for .mjs files containing compression engine marker strings ('parseCompressionXml' and 'You are a memory compression engine') and then listed all .mjs files. No files matched the grep patterns, but the directory listing revealed bundled modules including entry points (index.mjs, cli.mjs, standalone.mjs) and feature modules for images, sessions, secrets, and config.

## Facts
- Command ran in /opt/mcp/agentmemory/dist
- grep for 'parseCompressionXml' and 'You are a memory compression engine' found no matches
- ls revealed 14 .mjs files: index.mjs, cli.mjs, compression-recovery-BAXxGCnA.mjs, standalone.mjs, standalone-Bgz8jDYK.mjs, config-O331hYC1.mjs, connect-B0AcLUBw.mjs, image-refs-BaT-9oMU.mjs, image-refs-t7On_QU6.mjs, image-store-_3_Jvx12.mjs, keyed-mutex-DCUh7PG-.mjs, secret-store-BTOdAMGi.mjs, session-arguments-DktpqF22.mjs, src-B6Iknke5.mjs
- Exit code 0, status ok

## Concepts
- memory compression engine
- agent memory
- MJS modules

## Files
- `/opt/mcp/agentmemory/dist/index.mjs`
- `/opt/mcp/agentmemory/dist/cli.mjs`
- `/opt/mcp/agentmemory/dist/standalone.mjs`
- `/opt/mcp/agentmemory/dist/compression-recovery-BAXxGCnA.mjs`
- `/opt/mcp/agentmemory/dist/image-store-_3_Jvx12.mjs`
- `/opt/mcp/agentmemory/dist/session-arguments-DktpqF22.mjs`
- `/opt/mcp/agentmemory/dist/secret-store-BTOdAMGi.mjs`

_Importance: 3 · Confidence: 1_

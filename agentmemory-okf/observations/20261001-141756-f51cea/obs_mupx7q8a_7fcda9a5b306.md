---
type: Error
title: execute_code blocked in single-query mode
description: Attempted DXF file copy via Python in unattended session
resource: agentmemory://observation/obs_mupx7q8a_7fcda9a5b306
tags: ["execute_code", "single-query mode", "security policy", "DXF files", "file copying", "error"]
timestamp: 2026-10-01T19:22:02.502844+00:00
source: agentmemory
session_id: 20261001_141756_f51cea
importance: 3
confidence: 1
---
# Summary

An attempt to run Python code via execute_code was blocked by the security policy for unattended single-query sessions. The code intended to copy two DXF fixture files from an image-classifier project sample directory to an imgtagplus-fork test fixtures directory. No files were modified because the code did not execute.

## Facts
- Tool execute_code attempted to run Python copying 13.dxf and 2-line.dxf from image-classifier/public/samples to imgtagplus-fork/tests/fixtures
- Source: /Users/davec/Desktop/DXF/image-classifier/public/samples, Destination: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/fixtures
- Execution blocked: BLOCKED - execute_code runs arbitrary local Python, not allowed in unattended single-query mode without user approval
- Duration: 0 seconds, 0 tool calls made, status: error

## Concepts
- execute_code
- single-query mode
- security policy
- DXF files
- file copying

## Files
- `/Users/davec/Desktop/DXF/image-classifier/public/samples/13.dxf`
- `/Users/davec/Desktop/DXF/image-classifier/public/samples/2-line.dxf`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/fixtures/13.dxf`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/fixtures/2-line.dxf`

_Importance: 3 · Confidence: 1_

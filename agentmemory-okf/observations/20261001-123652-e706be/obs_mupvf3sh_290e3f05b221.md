---
type: FileRead
title: Read SPEC.md error handling and operational behavior sections
description: Lines 64-73 of /Users/davec/Desktop/DXF/imgtagplus-fork/SPEC.md
resource: agentmemory://observation/obs_mupvf3sh_290e3f05b221
tags: ["error handling", "CLI exit codes", "health check endpoint", "fileread"]
timestamp: 2026-10-01T18:31:47.438718+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

Read the tail of SPEC.md covering error handling and operational behavior. The spec defines CLI exit codes, per-image failure policies, server error responses for path/sandbox issues, and a /health readiness endpoint.

## Facts
- Headless CLI returns non-zero exit code when scanning or model loading fails
- Per-image processing failures can continue or abort depending on CLI flags and interactive choices
- Web server returns explicit error responses for invalid paths or sandbox violations
- Server exposes /health endpoint for readiness checks

## Concepts
- error handling
- CLI exit codes
- health check endpoint

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/SPEC.md`

_Importance: 4 · Confidence: 1_

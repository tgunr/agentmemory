---
type: CommandRun
title: Checked HTTP status codes for abacus.ai hosts
description: Verified root endpoints for api.abacus.ai, abacus.ai, and api.abacus.co via curl
resource: agentmemory://observation/obs_mthgz8b7_0ad441e30ebf
tags: ["HTTP status codes", "curl health check", "host connectivity verification", "commandrun"]
timestamp: 2026-08-31T16:45:40.431069+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 3
confidence: 1
---
# Summary

A shell loop used curl to probe the root path of three abacus.ai-related hosts, recording HTTP status codes. Two hosts returned 200 OK while api.abacus.co returned 302 redirect, indicating it is reachable but redirects traffic elsewhere.

## Facts
- api.abacus.ai returned HTTP 200
- abacus.ai returned HTTP 200
- api.abacus.co returned HTTP 302
- All hosts responded within the 10-second max-time limit
- Command exit code was 0 with no errors

## Concepts
- HTTP status codes
- curl health check
- host connectivity verification

_Importance: 3 · Confidence: 1_

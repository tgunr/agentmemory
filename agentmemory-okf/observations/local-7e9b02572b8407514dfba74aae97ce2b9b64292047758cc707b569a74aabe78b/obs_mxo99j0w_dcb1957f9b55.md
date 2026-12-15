---
type: file_edit
title: Fix timestamp offset in hermes-verify-mdsql.js
description: Removed 978307200 second epoch offset
resource: agentmemory://observation/obs_mxo99j0w_dcb1957f9b55
tags: ["timestamp offset", "epoch conversion", "ISO date string", "file_edit"]
timestamp: 2026-12-15T05:22:56.528053+00:00
source: agentmemory
session_id: local-7e9b02572b8407514dfba74aae97ce2b9b64292047758cc707b569a74aabe78b
importance: 5
confidence: 1
---
# Summary

The patch corrects a hardcoded epoch offset in a verification script. This ensures that the 'drecv' timestamps are processed correctly without an arbitrary time shift.

## Facts
- Modified /tmp/hermes-verify-mdsql.js
- Removed constant offset 978307200 from drecv timestamp calculation
- The change uses the raw r.drecv value multiplied by 1000 for ISO string conversion

## Concepts
- timestamp offset
- epoch conversion
- ISO date string

## Files
- `/tmp/hermes-verify-mdsql.js`

_Importance: 5 · Confidence: 1_

---
type: file_edit
title: Patch Unix timestamp offset in verification script
description: Updating /tmp/hermes-verify-mdsql.js to align with V10 schema
resource: agentmemory://observation/obs_mxo99gn3_81fcad2fd425
tags: ["Unix timestamp", "Schema migration", "V10 schema", "file_edit"]
timestamp: 2026-12-15T05:22:53.439079+00:00
source: agentmemory
session_id: local-7e9b02572b8407514dfba74aae97ce2b9b64292047758cc707b569a74aabe78b
importance: 5
confidence: 1
---
# Summary

Modified the Hermes MSDSQL verification script to stop subtracting a large constant from Unix timestamps. This adjustment aligns the script with the V10 schema which uses standard Unix seconds instead of an offset-based format.

## Facts
- Removed the 978307200 second offset from appleLast and appleNow calculations.
- V10 schema stores Unix seconds directly (max date_received ~1.797e9).
- The change ensures timestamp comparison is correct for the current schema version.

## Concepts
- Unix timestamp
- Schema migration
- V10 schema

## Files
- `/tmp/hermes-verify-mdsql.js`

_Importance: 5 · Confidence: 1_

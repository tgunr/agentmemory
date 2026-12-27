---
type: Search
title: Locate compressWithRetry import and usage in compress.ts
description: Grep for compressWithRetry in ~/MCP_Local/agentmemory/src/functions/compress.ts
resource: agentmemory://observation/obs_mwus4pax_afebe93118ed
tags: ["compressWithRetry", "self-correction / retry helper", "ES module import", "grep search", "search"]
timestamp: 2026-11-24T14:17:58.809997+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 2
confidence: 1
---
# Summary

A grep search was run to locate where the compressWithRetry helper is defined and used in the compression pipeline. Results show it is imported from the sibling eval/self-correct.js module and called once in compress.ts, pointing the definition there for further inspection.

## Facts
- grep found compressWithRetry referenced at line 14 of ~/MCP_Local/agentmemory/src/functions/compress.ts as an import from "../eval/self-correct.js"
- compressWithRetry is invoked at line 166 via: const result = await compressWithRetry({
- Command used: grep -n "compressWithRetry\|async function compressWithRetry" .../src/functions/compress.ts | head -5, exit code 0, no errors

## Concepts
- compressWithRetry
- self-correction / retry helper
- ES module import
- grep search

## Files
- `~/MCP_Local/agentmemory/src/functions/compress.ts`

_Importance: 2 · Confidence: 1_

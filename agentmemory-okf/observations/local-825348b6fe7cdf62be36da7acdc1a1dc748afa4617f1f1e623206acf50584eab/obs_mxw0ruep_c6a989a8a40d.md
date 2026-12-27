---
type: CommandRun
title: Searched repository for "vercel" references
description: Ran recursive grep in /Users/davec/Work/freefall excluding build artifacts
resource: agentmemory://observation/obs_mxw0ruep_c6a989a8a40d
tags: ["code search / grep", "Vercel provider mapping", "disclosure.rs", "commandrun"]
timestamp: 2026-12-20T15:47:23.953120+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 3
confidence: 1
---
# Summary

A terminal command searched the freefall repository for all case-insensitive "vercel" references, skipping documentation files and build directories. The search completed successfully, revealing a provider name mapping in disclosure.rs ("vercel" => "Vercel") and references in gate test fixtures. This indicates Vercel is a recognized provider/disclosure target in the codebase.

## Facts
- Command completed successfully with status "ok" and no error message
- Duration: 4129ms
- Task ID: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
- Match found in ./clients/core/src/disclosure.rs:40: "\"vercel\" => \"Vercel\""
- Match found in ./clients/brain/gate/tests/fixtures/gate_cases.json (test fixture data)
- Search excluded .venv, .git, build, .build, node_modules directories

## Concepts
- code search / grep
- Vercel provider mapping
- disclosure.rs

## Files
- `./clients/core/src/disclosure.rs`
- `./clients/brain/gate/tests/fixtures/gate_cases.json`

_Importance: 3 · Confidence: 1_

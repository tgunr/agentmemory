---
type: CommandRun
title: fm_router CLI binary found and probed
description: Post-tool-call terminal observation
resource: agentmemory://observation/obs_mxvvwobn_8ead7eaf4ded
tags: ["CLI tool", "foundation model router", "fm_router", "JSON API", "commandrun"]
timestamp: 2026-12-20T13:31:11.265672+00:00
source: agentmemory
session_id: local-4fc0a22c307bd4ef14c6b4d0d8fe263b183b310fb4b05956a1b341bd7cac57e5
importance: 4
confidence: 1
---
# Summary

The terminal command listed ~/.kilo/bin/ and found the fm_router binary. Invoking it with --help did not produce usage text; instead it returned a JSON error indicating the tool expects a JSON object with a "prompt" field. This suggests fm_router is a foundation model router CLI driven by JSON input rather than conventional command-line arguments.

## Facts
- ~/.kilo/bin/ contains a binary named fm_router
- Running fm_router --help returns JSON error: {"ok":false,"error":"invalid request — expected JSON {"prompt": ...}"}
- fm_router expects JSON input with a "prompt" field rather than traditional CLI flags
- Command exited with code 0 despite the JSON error response

## Concepts
- CLI tool
- foundation model router
- fm_router
- JSON API

## Files
- `~/.kilo/bin/fm_router`

_Importance: 4 · Confidence: 1_

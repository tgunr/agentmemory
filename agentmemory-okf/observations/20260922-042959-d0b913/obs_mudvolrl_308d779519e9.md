---
type: Error
title: Background cargo build failed: invalid notify parameter
description: Terminal tool rejected command because notify was "True" string instead of boolean or list
resource: agentmemory://observation/obs_mudvolrl_308d779519e9
tags: ["cargo build", "background process", "terminal tool parameters", "Rust build", "error"]
timestamp: 2026-09-23T09:05:56.526242+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

The terminal tool rejected the launch command because the notify field was passed as the string "True" rather than a boolean true or a list of strings. The intended operation was a background release build of the warp-oss binary with ai and team features, using the classic macOS linker, with output logged to /tmp/hermes-b3.txt.

## Facts
- Command intended to build warp-oss binary in release profile with features "ai,team" using RUSTFLAGS="-C link-arg=-ld_classic"
- Working directory: /Users/davec/Work/openwarp
- Build output was to be redirected to /tmp/hermes-b3.txt via nohup background process
- Error: notify must be true/false (notify on exit) or a list of strings (notify on output pattern match); received string "True"

## Concepts
- cargo build
- background process
- terminal tool parameters
- Rust build

## Files
- `/tmp/hermes-b3.txt`
- `/Users/davec/Work/openwarp`

_Importance: 4 · Confidence: 1_

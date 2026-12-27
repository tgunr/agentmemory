---
type: Search
title: Search for "open_secure_storage" in Rust files (excluding mod.rs)
description: git grep across HEAD for open_secure_storage in *.rs files
resource: agentmemory://observation/obs_mudw14d9_6b931c64e4d8
tags: ["code search", "grep", "secure storage", "search"]
timestamp: 2026-09-23T09:15:40.503955+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 2
confidence: 1
---
# Summary

A grep search for "open_secure_storage" across all Rust source files (excluding mod.rs) in the openwarp repository returned no results. This indicates the symbol is either defined only in mod.rs re-exports, named differently, or not present in the current HEAD.

## Facts
- Command: git grep -rn "open_secure_storage" HEAD -- '*.rs' excluding mod.rs files
- Result: no matches found (empty output)
- Working directory: /Users/davec/Work/openwarp

## Concepts
- code search
- grep
- secure storage

_Importance: 2 · Confidence: 1_

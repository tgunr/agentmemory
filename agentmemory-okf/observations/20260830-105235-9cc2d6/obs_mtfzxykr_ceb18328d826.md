---
type: FileRead
title: Read Hermes CLI configuration logic
description: Inspecting config.py implementation details
resource: agentmemory://observation/obs_mtfzxykr_ceb18328d826
tags: ["defensive deepcopy", "cache invalidation", "performance optimization", "GC pressure", "fast-path implementation", "fileread"]
timestamp: 2026-08-30T16:01:01.510669+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

The user examined the configuration loading mechanism in the Hermes CLI. The implementation distinguishes between a safe, deep-copied load and a high-performance, read-only variant to optimize the agent loop's execution speed and reduce memory allocation.

## Facts
- The config system uses a cache keyed on (mtime_ns, size) and the config path.
- load_config() returns a deepcopy to prevent cache corruption during mutation.
- load_config_readonly() provides a fast-path by skipping deepcopy, reducing cost from ~265us to ~130us.
- load_config_readonly() returns a plain dict rather than MappingProxyType for compatibility.
- The agent loop calls config reads 20-50x per conversation, making the deepcopy cost significant for GC pressure.

## Concepts
- defensive deepcopy
- cache invalidation
- performance optimization
- GC pressure
- fast-path implementation

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`

_Importance: 5 · Confidence: 1_

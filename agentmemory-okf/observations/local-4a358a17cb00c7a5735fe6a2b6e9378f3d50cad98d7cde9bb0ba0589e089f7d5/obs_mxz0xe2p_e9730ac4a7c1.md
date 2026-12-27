---
type: Error
title: Failed read of spectre-not-here cache file
description: Attempted to read a non-existent cache file
resource: agentmemory://observation/obs_mxz0xe2p_e9730ac4a7c1
tags: ["file not found", "cache file", "error"]
timestamp: 2026-12-22T18:15:01.249452+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 1
confidence: 1
---
# Summary

A read_file call attempted to open /home/davec/.hermes/cache/spectre-not-here, but the file does not exist. The operation returned an empty result with a not_found error. This is a routine failed read with no data retrieved.

## Facts
- Tool: read_file
- Path: /home/davec/.hermes/cache/spectre-not-here
- Error: File not found
- Duration: 1431ms

## Concepts
- file not found
- cache file

## Files
- `/home/davec/.hermes/cache/spectre-not-here`

_Importance: 1 · Confidence: 1_

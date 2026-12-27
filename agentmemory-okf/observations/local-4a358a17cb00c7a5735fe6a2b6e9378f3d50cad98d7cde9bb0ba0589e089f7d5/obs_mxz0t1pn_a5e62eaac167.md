---
type: CommandRun
title: Search home directory for playlist files
description: Ran ls on home plus find for *playlist* within depth 4
resource: agentmemory://observation/obs_mxz0t1pn_a5e62eaac167
tags: ["filesystem search", "playlist files", "commandrun"]
timestamp: 2026-12-22T18:11:38.603873+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 2
confidence: 1
---
# Summary

Executed a listing of the home directory and a case-insensitive glob search for any files or directories named playlist within four levels. The output was truncated, so specific matches (if any) are not fully captured in this observation.

## Facts
- Command: ls -la ~/ and find ~ -maxdepth 4 -name '*playlist*' | head -40
- Status: ok, no error, duration 729ms
- Home directory listing shown; find results truncated in captured output

## Concepts
- filesystem search
- playlist files

_Importance: 2 · Confidence: 1_

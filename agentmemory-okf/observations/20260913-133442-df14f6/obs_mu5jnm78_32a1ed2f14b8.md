---
type: CommandRun
title: Move eviction case files into Eviction folder failed
description: mv of ~18 case documents into /Users/davec/Downloads/Eviction/ exited with code 1
resource: agentmemory://observation/obs_mu5jnm78_32a1ed2f14b8
tags: ["file organization", "eviction case management", "commandrun"]
timestamp: 2026-09-17T13:07:05.633932+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 3
confidence: 1
---
# Summary

A bulk mv command attempted to relocate eviction-case documents into a dedicated Eviction subfolder but failed with exit code 1. The most likely cause is that the destination directory does not exist; creating it (mkdir -p) before retrying should resolve the failure.

## Facts
- Command attempted to move 18 files (notices, petitions, evidence summaries, contact lists, message logs, invoices, HTML exports) into /Users/davec/Downloads/Eviction/
- Exit code was 1, indicating the move failed
- Output included an SSH known-hosts warning for 192.168.88.7 (likely unrelated shell hook)
- Target directory /Users/davec/Downloads/Eviction/ may not exist, or one or more source files may be missing

## Concepts
- file organization
- eviction case management

## Files
- `/Users/davec/Downloads/Eviction/`

_Importance: 3 · Confidence: 1_

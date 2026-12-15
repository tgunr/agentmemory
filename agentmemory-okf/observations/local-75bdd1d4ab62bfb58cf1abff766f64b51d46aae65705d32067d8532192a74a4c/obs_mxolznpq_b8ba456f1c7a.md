---
type: file_write
title: Create file-probing script for EDEADLK debugging
description: Investigating git mmap/read failures
resource: agentmemory://observation/obs_mxolznpq_b8ba456f1c7a
tags: ["file system deadlock", "mmap", "EDEADLK", "SIGALRM timeout", "Python signal handling", "file_write"]
timestamp: 2026-12-15T11:19:11.054647+00:00
source: agentmemory
session_id: local-75bdd1d4ab62bfb58cf1abff766f64b51d46aae65705d32067d8532192a74a4c
importance: 5
confidence: 1
---
# Summary

A Python diagnostic script was written to investigate file system issues where git failed to mmap or read files due to EDEADLK errors. The script will test whether standard reads or memory mapping operations hang or error out on the problematic files.

## Facts
- The script probes specific files that caused git to report EDEADLK during indexing.
- It performs stat, plain read, and mmap operations on a target list of files.
- Each operation is bounded by a 5-second SIGALRM timeout to prevent hanging on blocked files.
- Target files include Rust source files in app/src/search/.

## Concepts
- file system deadlock
- mmap
- EDEADLK
- SIGALRM timeout
- Python signal handling

## Files
- `/Users/davec/.hermes/profiles/free/cache/scratch/probe_edeadlk_files.py`

_Importance: 5 · Confidence: 1_

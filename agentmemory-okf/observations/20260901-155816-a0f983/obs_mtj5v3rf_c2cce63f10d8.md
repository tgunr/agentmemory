---
type: file_edit
title: Update source directory detection logic
description: Refactor chatgpt_to_okf.py to use SRC_CANDIDATES
resource: agentmemory://observation/obs_mtj5v3rf_c2cce63f10d8
tags: ["dynamic directory detection", "error handling", "python glob", "file_edit"]
timestamp: 2026-09-01T21:10:04.487262+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 5
confidence: 1
---
# Summary

The script was modified to stop relying on a single SRC constant and instead iterate through a list of potential source candidates. This improves robustness by allowing the script to find the conversation JSON files even if the directory path varies.

## Facts
- Replaced hardcoded SRC usage with a dynamic lookup from SRC_CANDIDATES
- Added logic to find the first existing directory in SRC_CANDIDATES
- Added error handling/graceful exit if no source directory is found

## Concepts
- dynamic directory detection
- error handling
- python glob

## Files
- `/Users/davec/.hermes/scripts/chatgpt_to_okf.py`

_Importance: 5 · Confidence: 1_

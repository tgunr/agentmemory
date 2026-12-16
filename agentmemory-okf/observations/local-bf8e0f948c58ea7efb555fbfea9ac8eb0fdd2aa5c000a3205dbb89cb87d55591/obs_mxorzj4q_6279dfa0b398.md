---
type: CommandRun
title: Extract call graph from logs
description: Reading specific lines from warp-oss-sample.txt
resource: agentmemory://observation/obs_mxorzj4q_6279dfa0b398
tags: ["call graph", "Rust backtrace", "anyhow error handling", "objc2", "NSApplication", "macOS AppKit", "commandrun"]
timestamp: 2026-12-15T14:07:02.810489+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 4
confidence: 1
---
# Summary

The user extracted a segment of the call graph from a log file to analyze the execution flow. The trace reveals the application's transition from Rust's main function through the warp runtime and into the macOS AppKit/objc2 event loop.

## Facts
- Command executed: sed -n '23,90p' ~/Library/Logs/warp-oss-sample.txt
- Output contains a Rust call graph originating from the main thread
- The trace shows a path through anyhow::Error, backtrace, and warp::run
- Execution involves objc2 and NSApplication for macOS app lifecycle

## Concepts
- call graph
- Rust backtrace
- anyhow error handling
- objc2
- NSApplication
- macOS AppKit

## Files
- `~/Library/Logs/warp-oss-sample.txt`

_Importance: 4 · Confidence: 1_

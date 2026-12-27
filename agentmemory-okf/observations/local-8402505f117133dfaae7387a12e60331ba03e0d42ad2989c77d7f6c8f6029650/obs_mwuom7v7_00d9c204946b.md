---
type: Error
title: Terminal command failed: scan_failed.py returned exit code 1
description: post_tool_call hook observation
resource: agentmemory://observation/obs_mwuom7v7_00d9c204946b
tags: ["terminal command error", "Python script execution", "post_tool_call hook", "memory compression scanning", "error"]
timestamp: 2026-11-24T12:39:37.555660+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 4
confidence: 1
---
# Summary

A terminal command ran python3 /tmp/scan_failed.py piped through grep to extract compression statistics, but the script exited with code 1 and produced no output. The post_tool_call hook recorded the failure after 1449 ms, suggesting the scan script crashed or yielded no results to report.

## Facts
- Command: python3 /tmp/scan_failed.py 2&>1 | grep -E "Total observations|Failed compressions|Pending compressions"
- Exit code: 1; duration: 1449 ms
- Tool output was empty; no matching lines found
- Task ID: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650

## Concepts
- terminal command error
- Python script execution
- post_tool_call hook
- memory compression scanning

## Files
- `/tmp/scan_failed.py`

_Importance: 4 · Confidence: 1_

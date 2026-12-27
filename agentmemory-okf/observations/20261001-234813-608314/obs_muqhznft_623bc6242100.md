---
type: file_write
title: Wrote mutation testing script to /tmp/mutation_check.py
description: post_tool_call hook recorded creation of a Python mutation check script
resource: agentmemory://observation/obs_muqhznft_623bc6242100
tags: ["mutation testing", "pytest regression testing", "file_write"]
timestamp: 2026-10-02T05:03:37.574989+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

A mutation testing script was written to /tmp/mutation_check.py. It injects three specific bug regressions into an imgtagplus fork, runs the test suite after each injection to verify tests catch the reintroduced bugs, restores original files, and reports results. This is a verification artifact for confirming regression test effectiveness.

## Facts
- Tool: write_file; path: /tmp/mutation_check.py (resolved: /private/tmp/mutation_check.py on macOS)
- Bytes written: 2403; directories created: true; verified: true; lint status: ok
- Script reintroduces pre-fix bugs into /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus to confirm new tests catch them
- Mutations target tags.py (axis key normalization), metadata.py (_get_image_lock symbol), and server.py (feedback artifact on save)
- Runs pytest against tests/test_tag_crud.py for each mutation, restores originals afterward, then runs full suite

## Concepts
- mutation testing
- pytest regression testing

## Files
- `/tmp/mutation_check.py`

_Importance: 5 · Confidence: 1_

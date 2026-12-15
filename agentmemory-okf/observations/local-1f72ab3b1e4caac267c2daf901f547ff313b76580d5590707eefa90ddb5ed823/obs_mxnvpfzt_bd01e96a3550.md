---
type: Error
title: browser_exec script failure
description: Failed to execute complex JS probing script on carltoncrafted.com
resource: agentmemory://observation/obs_mxnvpfzt_bd01e96a3550
tags: ["browser automation", "DOM probing", "JavaScript injection", "integration testing", "error"]
timestamp: 2026-12-14T23:03:24.473957+00:00
source: agentmemory
session_id: local-1f72ab3b1e4caac267c2daf901f547ff313b76580d5590707eefa90ddb5ed823
importance: 4
confidence: 1
---
# Summary

A browser automation script designed to probe pricing and configuration logic (sizes, finishes, processes) on the Carlton Crafted website failed during execution. The traceback suggests an issue within the browser harness environment or the script's structure rather than a simple DOM mismatch.

## Facts
- The script attempted to automate testing of grouped sizes, epoxy finishes, and color-count rules on a product page.
- The script used multiple `js()` calls to probe DOM elements like `#estSize`, `#estMaterial`, `#estFinish`, and `#estResult`.
- The execution failed with an exit code 1 and a Python traceback during the `browser_harness` run.
- The error occurred within the `runpy.run_module` sequence while attempting to import `browser_harness.h`.

## Concepts
- browser automation
- DOM probing
- JavaScript injection
- integration testing

## Files
- `/Users/davec/.hermes/profiles/free/cache/browser-use/workspace/local-1f72ab3b1e4caac267c2daf901f547ff313b76580d5590707eefa90ddb5ed823`

_Importance: 4 · Confidence: 1_

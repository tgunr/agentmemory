---
type: CommandRun
title: Unittest discovery found two failing Reddit tests
description: Ran python3 -m unittest discover in kanban workspace
resource: agentmemory://observation/obs_mxw26lrm_c13a968e6dc5
tags: ["Python unittest", "test failure", "unit testing", "commandrun"]
timestamp: 2026-12-20T16:26:52.210260+00:00
source: agentmemory
session_id: local-0362aa14a05beb2bd39dcd2cf062472dcf67ec92db1e124bae806ffdbfa4b09e
importance: 5
confidence: 1
---
# Summary

A terminal command ran Python unittest discovery filtered for failures and errors. Two Reddit-related tests failed: test_listing_urls in CollectTests and test_real_http_two_runs_no_duplicates in EndToEndTests. The exit code was 0 because the grep filter itself succeeded, masking the underlying test failures.

## Facts
- Command executed: cd /home/davec/.hermes/kanban/workspaces/t_c9a13b5c && python3 -m unittest discover -s tests 2&>1 | grep -E '^(FAIL|ERROR):'
- Two tests failed: test_listing_urls (test_reddit.CollectTests) and test_real_http_two_runs_no_duplicates (test_reddit.EndToEndTests)
- Exit code was 0 despite test failures because the grep filter command itself succeeded
- Command duration was 1335 ms
- Task ID: 9273a8a5-96c7-40d8-b696-41a70bc0fc68

## Concepts
- Python unittest
- test failure
- unit testing

## Files
- `/home/davec/.hermes/kanban/workspaces/t_c9a13b5c/tests`

_Importance: 5 · Confidence: 1_

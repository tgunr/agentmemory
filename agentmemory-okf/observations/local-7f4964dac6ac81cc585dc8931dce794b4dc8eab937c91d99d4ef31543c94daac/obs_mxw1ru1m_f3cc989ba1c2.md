---
type: CommandRun
title: Unit tests pass and opportunity_scanner config validation catches 3 errors
description: Ran unittest discover then validated a bad YAML config with opportunity_scanner
resource: agentmemory://observation/obs_mxw1ru1m_f3cc989ba1c2
tags: ["configuration validation", "YAML schema validation", "opportunity_scanner", "unit testing", "commandrun"]
timestamp: 2026-12-20T16:15:23.098979+00:00
source: agentmemory
session_id: local-7f4964dac6ac81cc585dc8931dce794b4dc8eab937c91d99d4ef31543c94daac
importance: 5
confidence: 1
---
# Summary

Ran the project's unit tests which passed, then created an invalid YAML configuration to test opportunity_scanner's config validation. The scanner correctly identified three problems: run_hour exceeding the maximum of 23, a reddit source lacking a subreddit or URL, and a missing required topics field. This confirms the configuration schema enforcement works as intended before any data loading occurs.

## Facts
- python3 -m unittest discover -s tests completed successfully with OK output
- config.example.yaml loads with 8 sources (5 enabled), 8 topics, runs at 07:00 America/Chicago, output /home/davec/opportunities
- Created temporary bad.yaml with run_hour: 99, reddit source missing subreddit/url, and missing topics field
- opportunity_scanner rejected bad.yaml with 3 validation errors: run_hour must be <= 23 (got 99), reddit source needs subreddit or url, topics field is required
- Nothing was loaded due to validation failures; docs/CONFIG.md documents all fields

## Concepts
- configuration validation
- YAML schema validation
- opportunity_scanner
- unit testing

## Files
- `/home/davec/.hermes/kanban/workspaces/t_5539956c/config.example.yaml`
- `/home/davec/.hermes/cache/scratch/osc-demo2.TgsxRd/bad.yaml`

_Importance: 5 · Confidence: 1_

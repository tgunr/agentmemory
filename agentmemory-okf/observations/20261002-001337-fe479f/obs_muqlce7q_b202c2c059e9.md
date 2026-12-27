---
type: CommandRun
title: E2E test failures detected in imgtagplus scan pipeline
description: grep of /tmp/imgtagplus-e2e/e2e_stdout.log shows multiple FAIL cases across scan, sidecar, and tag API checks
resource: agentmemory://observation/obs_muqlce7q_b202c2c059e9
tags: ["e2e testing", "imgtagplus scan pipeline", "sidecar files", "category tags", "API tag override/delete", "temp directory cleanup", "commandrun"]
timestamp: 2026-10-02T06:37:30.993496+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

A terminal command inspected e2e test output from /tmp/imgtagplus-e2e/e2e_stdout.log, revealing systematic failures across the imgtagplus e2e pipeline. Scan jobs fail, sidecar files are not written correctly, category tags report zero axes, and tag override/delete API endpoints report that axes have no current values. The only passing check confirms no new leftover temporary conversion directories remain, with one baseline dxf dir retained.

## Facts
- Command: grep -E 'FAIL' /tmp/imgtagplus-e2e/e2e_stdout.log | head -20; then temp-phase grep for leftover conversion dirs
- 12 FAIL entries found including: scan job completes — failed; sidecar written for panel.png/svg/dxf/panel_similar.dxf
- Category tag check failed: 0 axes with keys: {} for panel files despite expecting >=1 axis
- PUT /api/tags/override returned {"detail":"axis geometry_kind has no current value to override"}
- PUT /api/tags/delete returned {"detail":"axis output_intent has no current value to delete"}
- Override applied, override persisted after restart, feedback artifact present, and re-scan completes all failed
- Temp phase PASS: no new leftover imgtagplus-* conversion temp dirs (new: [], baseline kept: ['imgtagplus-dxf-5x155ct1'])
- Command exit_code: 0

## Concepts
- e2e testing
- imgtagplus scan pipeline
- sidecar files
- category tags
- API tag override/delete
- temp directory cleanup

## Files
- `/tmp/imgtagplus-e2e/e2e_stdout.log`

_Importance: 5 · Confidence: 1_

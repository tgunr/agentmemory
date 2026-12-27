---
type: CommandRun
title: Inspect e2e results.json summary
description: Checked /tmp/imgtagplus-e2e/results.json after test run
resource: agentmemory://observation/obs_muql2cyc_7c6464b83f7e
tags: ["e2e test results", "scan job failure", "XMP sidecar", "commandrun"]
timestamp: 2026-10-02T06:29:42.802321+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 6
confidence: 1
---
# Summary

The e2e result file shows the initial scan job failed with exit code 2, while panel tag artifacts were generated with stable hashes and a shared XMP sidecar. The edit verification passed and exposed process tag data, but the displayed output was truncated.

## Facts
- results.json is a dict with keys: scan_final, tags_panel.png, tags_panel.svg, tags_panel.dxf, tags_after_edit, sidecar_before_restart, dxf_view_after_restart, dxf_feedback
- scan_final status failed: "Job exited with code 2. Check terminal output for details.", runtime_seconds 2
- tags_panel.png hash 94ed97bd47a5f60a4be6f77fb7bbc28222f50685b171d0cc55fb4f0296f7e076; sidecar /private/tmp/imgtagplus-e2e/assets/panel.xmp
- tags_panel.svg hash 05bad02805dd6bb0bc540803a6fbf10a3e7ce0178a9b8650ee7e433b642bea6d; same sidecar
- tags_panel.dxf hash 03686ff1c221b4f4681ec5ec28520e04354b73e486811c35245e5a62261d4fc; same sidecar
- tags_after_edit ok true; includes tags.axes.process with key beginning "PROFI" (output truncated)

## Concepts
- e2e test results
- scan job failure
- XMP sidecar

## Files
- `/tmp/imgtagplus-e2e/results.json`

_Importance: 6 · Confidence: 1_

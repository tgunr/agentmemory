---
type: discovery
title: Verify artwork prototype performance
description: Running browser-based tests on synthetic and real artwork data
resource: agentmemory://observation/obs_mx9f5o9u_dfecdc14ebea
tags: ["performance profiling", "synthetic data testing", "artwork processing", "computer vision metrics", "discovery"]
timestamp: 2026-12-04T20:11:21.762633+00:00
source: agentmemory
session_id: 20261204_141004_a2547f
importance: 4
confidence: 1
---
# Summary

The user executed a browser script to inspect the results of an artwork prototype. The output provides a comparison of processing metrics (time, color count, changed areas) between synthetic and real datasets, confirming the application is functioning as expected.

## Facts
- Page title: '🐴 Flat epoxy partition prototype'
- Synthetic data: 512x512, ms: 71.3, colors: 8, areas: 152796
- Real data: 400x933, ms: 63.3, colors: 8, areas: 138831
- The application exposes performance metrics via `window.report`

## Concepts
- performance profiling
- synthetic data testing
- artwork processing
- computer vision metrics

## Files
- `http://127.0.0.1:18765/`

_Importance: 4 · Confidence: 1_

---
type: file_edit
title: Patch browser_algorithm.cjs: add includeMask support and guard CLI entry point
description: Modified analyze() to optionally return pixel mask and labels; wrapped CLI block in require.main check
resource: agentmemory://observation/obs_mx9am2qo_27074e9988ef
tags: ["conditional mask export", "require.main module guard", "inlay detection algorithm", "file_edit"]
timestamp: 2026-12-04T18:04:08.928100+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 5
confidence: 1
---
# Summary

The patch refactored the success return path to build a result object and conditionally populate mask/whiteLabels/selectedIds when includeMask is set, enabling programmatic inspection of inlay selections. It also guarded the top-level CLI execution behind require.main so the module can be imported by other code without triggering file reads.

## Facts
- File: /Users/davec/.hermes/cache/scratch/inlay_investigation/browser_algorithm.cjs
- analyze() now accepts includeMask flag; when true, returns mask (Uint8Array), whiteLabels (white), selectedIds (array of selected region ids)
- mask is built by marking pixels whose white-label region is selected
- CLI entry point (entries loop reading argv[2]) wrapped in if(require.main===module) so module can be required without side effects
- module.exports={analyze} preserved

## Concepts
- conditional mask export
- require.main module guard
- inlay detection algorithm

## Files
- `/Users/davec/.hermes/cache/scratch/inlay_investigation/browser_algorithm.cjs`

_Importance: 5 · Confidence: 1_

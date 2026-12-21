---
type: file_edit
title: Patched SVG audit script to fail closed on XML entities
description: Edit in /Users/davec/.hermes/cache/scratch/panel_other_audit.py, task sa-1-fa14f4a4
resource: agentmemory://observation/obs_mx9j1dcw_00cef0e5c2b6
tags: ["XML external entity (XXE) protection", "fail-closed validation", "Python ElementTree ET.fromstring", "security audit script", "SVG parsing", "file_edit"]
timestamp: 2026-12-04T21:59:59.456648+00:00
source: agentmemory
session_id: 20261204_155029_df98ae
importance: 7
confidence: 1
---
# Summary

A security-hardening patch to an SVG/XML audit script made entity-containing files fail fast with a red verdict instead of merely logging a warning and still parsing them. This prevents external entity expansion / XXE-style attacks and malformed entity usage from reaching the parser. The change is small but alters validation semantics for untrusted SVG input.

## Facts
- Patch to /Users/davec/.hermes/cache/scratch/panel_other_audit.py changed handling of input containing <!ENTITY: previously it called add('xml_entity_unverified') and continued to root=ET.fromstring(data); now it immediately returns 'red',['xml_entity_unverified'],metrics.
- Detection is case-insensitive via b'<!ENTITY' in data.upper().
- Patch applied successfully, lint status ok, duration 1540ms, no error.
- The script parses XML/SVG input and computes reasons/metrics (e.g. physical_clearance unverified when final panel size unknown, adaptive curves approximation) after parsing.

## Concepts
- XML external entity (XXE) protection
- fail-closed validation
- Python ElementTree ET.fromstring
- security audit script
- SVG parsing

## Files
- `/Users/davec/.hermes/cache/scratch/panel_other_audit.py`

_Importance: 7 · Confidence: 1_

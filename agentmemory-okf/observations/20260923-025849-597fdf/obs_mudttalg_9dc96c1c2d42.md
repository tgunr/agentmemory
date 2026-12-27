---
type: CommandRun
title: Extracted NodeID and NodeDesc from HTML via regex
description: Python script parsed /tmp/ody_s200.html for form field values
resource: agentmemory://observation/obs_mudttalg_9dc96c1c2d42
tags: ["HTML form parsing", "regex attribute extraction", "NodeID / NodeDesc", "commandrun"]
timestamp: 2026-09-23T08:13:36.095379+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 3
confidence: 1
---
# Summary

A Python one-liner read /tmp/ody_s200.html and used regex to extract the name="NodeID" value and name="NodeDesc" value attributes. The NodeID contains a comma-separated list of numeric codes, while NodeDesc is "All County Courts". This likely reveals court selection options from a web form.

## Facts
- NodeID: 100,105,110,120,130,140,150,160,180
- NodeDesc: All County Courts
- Source file: /tmp/ody_s200.html
- Command exited with code 0, no errors

## Concepts
- HTML form parsing
- regex attribute extraction
- NodeID / NodeDesc

## Files
- `/tmp/ody_s200.html`

_Importance: 3 · Confidence: 1_

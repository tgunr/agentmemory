---
type: CommandRun
title: Compared HTML search forms for unique input names
description: Python diff of /tmp/ody_s100b.html and /tmp/ody_s200.html found no field-name differences
resource: agentmemory://observation/obs_mudtwfsa_1f7ec2f1e77d
tags: ["Python regex", "HTML form field comparison", "set difference", "commandrun"]
timestamp: 2026-09-23T08:16:02.790248+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 2
confidence: 1
---
# Summary

A Python script diffed the input field names of two HTML search forms to determine whether one form contained fields absent from the other. The comparison found no unique names for either form under the applied regex, suggesting the captured field-name sets match.

## Facts
- Command extracted names matching name="([A-Za-z]+)" from both HTML files and printed set differences.
- Output reported only in county: [] and only in district: [].
- Command exited with code 0 and no error.

## Concepts
- Python regex
- HTML form field comparison
- set difference

## Files
- `/tmp/ody_s100b.html`
- `/tmp/ody_s200.html`

_Importance: 2 · Confidence: 1_

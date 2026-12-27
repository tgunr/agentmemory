---
type: CommandRun
title: Parsed case status radio inputs from HTML file
description: Inspected /tmp/ody_s100b.html for StatusType and CaseStatusType form elements
resource: agentmemory://observation/obs_mudtq3dm_fb7d1151def3
tags: ["HTML form parsing", "radio button inputs", "case status filtering", "Odyssey case management", "ODY_s100b", "commandrun"]
timestamp: 2026-09-23T08:11:06.775132+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

A Python script scanned /tmp/ody_s100b.html using regex to identify case status form controls. It confirmed StatusType is a hidden field while CaseStatusType is implemented as radio buttons for All/Open/Closed states, each triggering SwitchDateFiledType() on click. This matters for understanding how the Odyssey case search UI filters cases by status.

## Facts
- StatusType appears as a hidden input with empty value: name="StatusType" type="hidden" value="" />
- CaseStatusType radio buttons found: value 0 (AllOption), value 1 (OpenOption), value 2 (ClosedOption)
- All CaseStatusType radios use onclick="SwitchDateFiledType()" and have LabelName attributes
- No select element containing StatusType was found in the HTML
- Command exit code was 0 with no error

## Concepts
- HTML form parsing
- radio button inputs
- case status filtering
- Odyssey case management
- ODY_s100b

## Files
- `/tmp/ody_s100b.html`

_Importance: 4 · Confidence: 1_

---
type: file_edit
title: Add instant estimate UI component
description: Updating index.php with new estimate controls
resource: agentmemory://observation/obs_mxnubsoj_a5bbe78bfd9f
tags: ["HTML forms", "Accessibility aria-live", "PHP template", "UI components", "file_edit"]
timestamp: 2026-12-14T22:24:48.115103+00:00
source: agentmemory
session_id: local-1f72ab3b1e4caac267c2daf901f547ff313b76580d5590707eefa90ddb5ed823
importance: 5
confidence: 1
---
# Summary

Modified index.php to insert a new HTML block for an instant estimator. This component allows users to select manufacturing parameters to see ballpark quotes before final confirmation.

## Facts
- Added an "Instant estimate" container with ID #estimateBox
- Included dropdowns for Material (#estMaterial), Finished size (#estSize), and Process (#estProcess)
- Process options include "Laser — XTool P3" and "CNC — Onefinity"
- Added aria-live="polite" to #estResult for accessibility
- Estimation logic note: material + machine time + labor + 35%

## Concepts
- HTML forms
- Accessibility aria-live
- PHP template
- UI components

## Files
- `/Volumes/alpha/sites/cc/designs/index.php`

_Importance: 5 · Confidence: 1_

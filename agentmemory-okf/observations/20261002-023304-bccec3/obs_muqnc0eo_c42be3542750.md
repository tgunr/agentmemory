---
type: task
title: Task Overview: Create category tags for image files
description: Kanban task details for imgtagplus automation
resource: agentmemory://observation/obs_muqnc0eo_c42be3542750
tags: ["image classification", "metadata sidecar", "tagging precedence", "XMP metadata", "automated classification", "task"]
timestamp: 2026-10-02T07:33:12.332026+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 7
confidence: 1
---
# Summary

The user is working on a project to automate image/vector file categorization. A key requirement is implementing the persistence of 'derived_tags' into a JSON sidecar so that user modifications can influence future scans. There is a known dependency on fixing a defect in the feedback loop where confirmed tags were being demoted to unvetted.

## Facts
- Goal: Automate classification/tagging for PNG, SVG, and DXF files.
- Workspace: /Users/davec/Desktop/DXF/imgtagplus-fork
- Implementation Detail: DXF and SVG may need conversion for image analysis.
- Architecture: Sidecar JSON keys include derived_tags, user_tags, user_overrides, user_deletions, and feedback_for_future_scans.
- Precedence logic: user_confirmed > user_override > user_unvetted > derived.
- Current Defect: app.run does not yet persist derived_tags into the sidecar, making feedback mechanisms inert.

## Concepts
- image classification
- metadata sidecar
- tagging precedence
- XMP metadata
- automated classification

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork`
- `/Users/davec/Desktop/DXF/image-classifier`

_Importance: 7 · Confidence: 1_

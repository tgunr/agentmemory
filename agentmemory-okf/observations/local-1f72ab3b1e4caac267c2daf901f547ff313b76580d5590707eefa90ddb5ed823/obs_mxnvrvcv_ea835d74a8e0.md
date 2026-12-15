---
type: file_edit
title: Update design dialog estimation and quote logic documentation
description: Patching documentation for estimator logic and contact form integration
resource: agentmemory://observation/obs_mxnvrvcv_ea835d74a8e0
tags: ["cost estimation logic", "epoxy inlay pricing", "GET parameter passing", "CNC/Laser specifications", "file_edit"]
timestamp: 2026-12-14T23:05:17.695731+00:00
source: agentmemory
session_id: local-1f72ab3b1e4caac267c2daf901f547ff313b76580d5590707eefa90ddb5ed823
importance: 5
confidence: 1
---
# Summary

Updated the project documentation/description to reflect significant changes in the estimation engine and epoxy inlay pricing. Also updated the specification for how the design dialog passes parameters to the contact page via GET requests.

## Facts
- Estimator logic mirrors `/Users/davec/Desktop/DXF/cost/estimator.py`
- Rates: laser $25/hr, CNC $45/hr, labor $65/hr, 35% markup, range 0.85x-1.25x
- CNC max size: 48x96; Laser max size: 24x96
- Epoxy pricing: resin $6/sqft + pigment $1.50/color + 15 min labor/color
- Request-a-quote link now includes finish, colors, and inlaycolors as GET params
- `pages/contact.php` is updated to handle these new parameters

## Concepts
- cost estimation logic
- epoxy inlay pricing
- GET parameter passing
- CNC/Laser specifications

## Files
- `pages/contact.php`

_Importance: 5 · Confidence: 1_

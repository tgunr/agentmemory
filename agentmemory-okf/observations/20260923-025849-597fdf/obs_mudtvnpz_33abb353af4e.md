---
type: CommandRun
title: Extracted dropdown options from ODY S900 HTML
description: Parsed /tmp/ody_s900.html for Location and Case Manager option values
resource: agentmemory://observation/obs_mudtvnpz_33abb353af4e
tags: ["HTML parsing", "ODY S900", "case manager dropdown", "jurisdiction codes", "commandrun"]
timestamp: 2026-09-23T08:15:26.419599+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

The command parsed the saved ODY S900 HTML and extracted all select option values. The output reveals the available jurisdiction/location codes, case manager IDs and names, and search field options. This is useful for mapping form fields and valid dropdown values in the ODY S900 interface.

## Facts
- Location dropdown includes US state and territory codes from AA through WY.
- Case Manager dropdown includes named users with numeric IDs, such as 25438 => Baker, Jennifer and 20267 => Grant, Phil.
- Additional option values include casenumber, fileddate, fileddaterev, and status.
- The command read /tmp/ody_s900.html and printed all matching option value/label pairs.

## Concepts
- HTML parsing
- ODY S900
- case manager dropdown
- jurisdiction codes

## Files
- `/tmp/ody_s900.html`

_Importance: 4 · Confidence: 1_

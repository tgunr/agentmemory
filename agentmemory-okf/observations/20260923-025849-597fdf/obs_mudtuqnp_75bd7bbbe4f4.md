---
type: CommandRun
title: Odyssey court system returns Public Access Error
description: Parsed /tmp/ody_res201.html; no exception detail found but access error present
resource: agentmemory://observation/obs_mudtuqnp_75bd7bbbe4f4
tags: ["Odyssey court portal", "Public Access Error", "ISAPI mode", "commandrun"]
timestamp: 2026-09-23T08:14:43.571338+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

A Python script stripped tags from the Odyssey response HTML and searched for exception details. No exception text was found, but the page indicates a Public Access Error while processing the request, instructing the user to contact the system administrator. This suggests the requested record or document is not publicly accessible through the Odyssey public portal.

## Facts
- HTML response from Odyssey (ODY2023PROD) contains "Public Access Error" message
- Error text: "An error occurred while processing your request. Please contact your system administrator."
- SiteID configured as PROD2023, Mode ISAPI, Location ODY2023PROD
- Redaction set to "Show All"; all documents available regardless of redaction status
- No exception detail string found in the page

## Concepts
- Odyssey court portal
- Public Access Error
- ISAPI mode

## Files
- `/tmp/ody_res201.html`

_Importance: 4 · Confidence: 1_

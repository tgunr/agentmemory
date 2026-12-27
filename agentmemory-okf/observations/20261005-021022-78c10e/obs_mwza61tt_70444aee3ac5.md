---
type: CommandRun
title: Local API returns HTTP 500 with JSON instead of PNG image
description: curl request to localhost:5002 for DXF image conversion failed server-side
resource: agentmemory://observation/obs_mwza61tt_70444aee3ac5
tags: ["HTTP API error handling", "DXF image conversion", "localhost API debugging", "commandrun"]
timestamp: 2026-11-27T17:53:59.489194+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

A terminal curl command requested an image from a local API on port 5002 for a DXF file. The server returned HTTP 500 with 129 bytes of JSON instead of the expected PNG output, indicating a server-side failure in the image conversion endpoint.

## Facts
- HTTP status 500 returned from http://127.0.0.1:5002/api/image
- Response body was 129 bytes of JSON data
- /tmp/111_test.png contains JSON, not a PNG image
- Source DXF path: /Users/davec/Desktop/DXF/Samples/111.dxf
- Command completed in 199ms with shell exit code 0

## Concepts
- HTTP API error handling
- DXF image conversion
- localhost API debugging

## Files
- `/tmp/111_test.png`
- `/Users/davec/Desktop/DXF/Samples/111.dxf`

_Importance: 4 · Confidence: 1_

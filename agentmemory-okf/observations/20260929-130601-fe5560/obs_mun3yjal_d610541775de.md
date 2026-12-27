---
type: FileRead
title: prompt.submit RPC return shape and gateway methods inspection
description: Read tui_gateway/methods_prompt.py lines 700-790 and searched server.py for _emit signature
resource: agentmemory://observation/obs_mun3yjal_d610541775de
tags: ["RPC method handler", "streaming response", "image attachment", "TUI gateway", "fileread"]
timestamp: 2026-09-29T20:07:32.395410+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Inspected the tail of methods_prompt.py to understand the RPC return shape of prompt.submit and surrounding gateway methods. prompt.submit returns a streaming status response with survivor fields. The _emit signature lookup output was cut off and did not surface in the captured result.

## Facts
- prompt.submit returns _ok(rid, {"status": "streaming", **survivor_fields})
- clipboard.paste method exists: saves clipboard image, returns attached result or failure message
- image.attach method resolves file paths, validates extension, appends to session attached_images
- image.attach_bytes method decodes base64 image, sniffs extension, queues attached image
- _emit signature search in server.py was truncated/not visible in captured output

## Concepts
- RPC method handler
- streaming response
- image attachment
- TUI gateway

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 4 · Confidence: 1_

---
type: discovery
title: Described ComfyUI image viewer and computer_use desktop control tools
description: Tool schema lookup for a ComfyUI image inspector, a desktop computer-use controller, and a video analyzer
resource: agentmemory://observation/obs_mx99otk1_01214e7d5ef8
tags: ["ComfyUI workflow asset inspection", "cua-driver computer use automation", "tool schema discovery", "screenshot object model (SOM) element indexing", "discovery"]
timestamp: 2026-12-04T17:38:17.377350+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 3
confidence: 1
---
# Summary

The agent invoked tool_describe to learn the schemas of three tools: a ComfyUI image viewer, a desktop computer-use controller, and a video analyzer. The output documents how to inspect generated ComfyUI assets and how to drive the desktop safely, including capture-then-verify workflows. This discovery informs subsequent tool selection and correct usage of asset IDs and computer-control parameters.

## Facts
- mcp__comfyui__view_image takes an asset_id and returns the asset as an inline image; it supports only PNG/JPEG/WebP, and audio/video assets must be saved to disk via get_image instead.
- view_image is intended to be used after enqueue_workflow completes, using the asset_id from the completion notification, to inspect, critique, or compare generated images.
- computer_use drives the desktop via cua-driver on macOS, Windows, and Linux, with background-first input delivery and a verdict field that indicates the next step; results should be followed or re-captured to verify.
- computer_use actions include capture, click, double_click, right_click, middle_click, drag, scroll, type, key, set_value, wait, list_apps, list_windows, and focus_app; capture modes are som (default, numbered element overlays plus AX tree), vision (plain screenshot), and ax (accessibility tree only).
- computer_use supports targeting by 1-based element index, pixel coordinate [x,y], app name or bundle ID, pid, and window_id; set_value selects the matching option directly without opening a native menu.
- Captures can include a shareable screenshot_path deliverable via the platform's MEDIA syntax when the user asks to see it; capture is side-effect free, while other actions require approval unless auto-approved.
- The tool_describe call also listed video_analyze, but its schema description was truncated in the observed output.

## Concepts
- ComfyUI workflow asset inspection
- cua-driver computer use automation
- tool schema discovery
- screenshot object model (SOM) element indexing

_Importance: 3 · Confidence: 1_

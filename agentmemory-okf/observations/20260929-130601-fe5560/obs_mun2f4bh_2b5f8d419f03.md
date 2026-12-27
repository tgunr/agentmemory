---
type: FileRead
title: Read TUI gateway methods_prompt.py request handlers
description: Inspected lines 680 onward of the Hermes TUI gateway prompt/method implementation
resource: agentmemory://observation/obs_mun2f4bh_2b5f8d419f03
tags: ["TUI gateway", "Python method handlers", "agent build lifecycle", "clipboard image attachment", "daemon thread session lifecycle", "fileread"]
timestamp: 2026-09-29T19:24:26.903327+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

This read exposed how the Hermes TUI gateway implements request methods for submitting agent turns, restoring builds, and attaching clipboard or file images. The details are useful for understanding session state, worker thread lifecycle, and image attachment behavior in the gateway.

## Facts
- Read file /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py with offset 680 and limit 110; output was truncated before the full range was shown.
- The code includes compute-host dispatch failure handling: logs a warning, falls back inline, persists a session row for submit, captures the staged user row id before starting a worker, restarts a completed failed agent build when possible, otherwise starts a new agent build.
- It starts a daemon thread targeting _run_after_agent_ready and stores it on the session as _run_thread, then returns status streaming with survivor_fields.
- The clipboard.paste method imports has_clipboard_image and save_clipboard_image, increments image_counter, creates a clip_YYYYMMDD_HHMMSS_counter.png file in the session images directory, saves before appending to attached_images, and returns 5027 if the clipboard module is unavailable.
- The image.attach method validates a supplied path or dropped file, resolves attachment paths, checks the suffix against _IMAGE_EXTENSIONS, appends the image path to attached_images, and returns _attached_image_result; it returns errors 4015 for a missing path and 4016 for an unsupported or missing image.

## Concepts
- TUI gateway
- Python method handlers
- agent build lifecycle
- clipboard image attachment
- daemon thread session lifecycle

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 3 · Confidence: 1_

---
type: CommandRun
title: Searched README for pause/yield and guide mode details
description: Ran grep on README.md to document pause triggers and Guide mode semantics
resource: agentmemory://observation/obs_mxw5gugz_0d562c88406d
tags: ["Freefall pause behavior", "Guide mode", "input modes dry-run background drive guide", "Freefall companion states", "commandrun"]
timestamp: 2026-12-20T17:58:48.899454+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal grep searched README.md and docs/llms.txt for pause/yield/guide references to understand Freefall's pause behavior and Guide mode. The output confirmed that mouse/keyboard interaction pauses the agent, Esc twice stops it, and Guide mode is an explain-only mode that never acts. This documents key UX and mode semantics for the Freefall macOS app.

## Facts
- Touching the mouse or keyboard pauses the Freefall agent; Esc twice within one second stops everything
- Freefall has seven companion states including Paused (amber and still) and Error (shakes once)
- Four input modes exist: Dry-run, Background, Drive, and Guide
- Guide mode answers how-to questions, flies the companion to a spot with label/circle/highlight/arrow, but never clicks or types
- The freefall_set_mode command switches between dry-run, background, drive, and guide while idle
- Guide mode scales pen/marker strokes to screenshot on 0-1000 grid models and clips bounds to frame

## Concepts
- Freefall pause behavior
- Guide mode
- input modes dry-run background drive guide
- Freefall companion states

## Files
- `README.md`
- `docs/llms.txt`

_Importance: 5 · Confidence: 1_

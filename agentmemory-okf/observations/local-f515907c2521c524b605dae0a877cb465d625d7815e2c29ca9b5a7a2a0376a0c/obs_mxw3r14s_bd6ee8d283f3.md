---
type: file_edit
title: Disabled LightBurn vendor blog feed in config.yaml
description: post_tool_call hook output from patch tool
resource: agentmemory://observation/obs_mxw3r14s_bd6ee8d283f3
tags: ["YAML configuration editing", "vendor feed disabling", "offline heuristic lead filtering", "Atom RSS feed source config", "file_edit"]
timestamp: 2026-12-20T17:10:44.860130+00:00
source: agentmemory
session_id: local-f515907c2521c524b605dae0a877cb465d625d7815e2c29ca9b5a7a2a0376a0c
importance: 5
confidence: 1
---
# Summary

The patch tool disabled the LightBurn vendor blog Atom feed in config.yaml, switching enabled from true to false and updating notes/comments to reflect that vendor announcements are not customer demand signals. The change was justified by an offline heuristic that flagged 18 of 25 vendor blog posts as false-positive leads. The edit applied cleanly with no lint errors.

## Facts
- Path edited: /home/davec/.hermes/cache/scratch/js-verify/config.yaml
- Change: web-lightburn-blog enabled flipped from true to false
- Added comments: vendor blog posts are release news, not customer problems; offline heuristic flagged 18/25 as leads, so OFF by default
- Notes updated: "LightBurn vendor blog (Atom). Off: vendor announcements, not customer demand."
- Patch succeeded, lint status ok, duration 1219 ms

## Concepts
- YAML configuration editing
- vendor feed disabling
- offline heuristic lead filtering
- Atom RSS feed source config

## Files
- `/home/davec/.hermes/cache/scratch/js-verify/config.yaml`

_Importance: 5 · Confidence: 1_

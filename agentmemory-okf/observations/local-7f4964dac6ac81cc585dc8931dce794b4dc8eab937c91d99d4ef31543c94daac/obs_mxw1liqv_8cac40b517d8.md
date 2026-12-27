---
type: CommandRun
title: Terminal command listed Work directory and queried Hermes projects database
description: post_tool_call hook output from terminal tool
resource: agentmemory://observation/obs_mxw1liqv_8cac40b517d8
tags: ["terminal command", "SQLite database query", "Hermes project database", "directory listing", "commandrun"]
timestamp: 2026-12-20T16:10:28.519084+00:00
source: agentmemory
session_id: local-7f4964dac6ac81cc585dc8931dce794b4dc8eab937c91d99d4ef31543c94daac
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to explore the user's workspace: it listed the first 70 entries of /home/davec/Work and queried the Hermes projects SQLite database for up to 40 project records. The command completed successfully, revealing a mix of development directories, CAD files, and a project catalog with paths, timestamps, and hierarchy information relevant to the user's file organization.

## Facts
- Command: ls /home/davec/Work | head -70; echo ---; sqlite3 /home/davec/.hermes/projects.db "select * from projects limit 40;"
- Exit code: 0, status: ok, duration: 101ms, no error
- Directory listing showed 70 entries including adaptre.scad, AlignmentTool.playground, AppExpose, Openwarp, GCodeGen, LinuxCNC, SwiftUIView.swift, node_modules, package.json, and more
- SQLite query returned 40 project records from /home/davec/.hermes/projects.db
- Notable projects: website (/Volumes/www), OpenWarp (/Users/davec/Work/openwarp), DXF (/Users/davec/Work/spotlights/DXF), Hermes (/Users/davec/.hermes), Home Directory (/Users/davec), Ideas (/Volumes/projects/Ideas), Onefinity (/Volumes/projects/Equipment/Onefinity), Laser (/Volumes/projects/Designs/Laser), HermesAgent (/Users/davec/.hermes/hermes-agent)
- Some projects have parent relationships (e.g., P3 and Onefinity parented to Equipment; LaserUV parented to Products; Xtool Studio parented to Software)

## Concepts
- terminal command
- SQLite database query
- Hermes project database
- directory listing

## Files
- `/home/davec/.hermes/projects.db`
- `/home/davec/Work`

_Importance: 5 · Confidence: 1_

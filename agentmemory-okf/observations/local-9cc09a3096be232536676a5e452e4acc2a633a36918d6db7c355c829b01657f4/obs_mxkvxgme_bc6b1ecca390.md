---
type: CommandRun
title: Grep route/tab enum constants in atomm JS
description: Found minified enum-like objects containing PROJECTS
resource: agentmemory://observation/obs_mxkvxgme_bc6b1ecca390
tags: ["minified JavaScript", "route constants", "enum-like object", "commandrun"]
timestamp: 2026-12-12T20:46:20.006797+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 4
confidence: 1
---
# Summary

Searched the minified JavaScript files in /tmp/atomm for route/tab-style enum constants. The results reveal several minified identifier maps that include a projects route/tab value, useful for tracing where project-related views are referenced.

## Facts
- Command searched /tmp/atomm/*.js for patterns related to PROJECT/PRINT and PROJECTS:projects.
- Found Sm={ALL:`all`,PROJECTS:`projects`,DESIGNS:`designs`}.
- Found Cm={USERS:`users`,PROJECTS:`projects`,DESIGNS:`designs`,MATERIALS:`materials`,CUSTOMIZE:`customize`}.
- Found wm={GENERATOR:`generator`,DESIGNS:`designs`,PROJECTS:`projects`,TEMPLATES:`templates`,MATERIALS:`materials`,HUB:`hub`,COLLECTION:`collection`,CONTEST:`contest`,CREATOR_TASK:`creator_task`,USERS:`users`,BLOG:`blog`}.
- The literal PROJECTS:`projects` occurs 4 times in the searched files.

## Concepts
- minified JavaScript
- route constants
- enum-like object

_Importance: 4 · Confidence: 1_

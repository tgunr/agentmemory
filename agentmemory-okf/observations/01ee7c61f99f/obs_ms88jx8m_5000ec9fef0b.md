---
type: Search
title: Search for project list rendering symbols in webui JS
description: Located _allProjects cache and project-rendering references in sessions.js
resource: agentmemory://observation/obs_ms88jx8m_5000ec9fef0b
tags: ["project list cache", "sessions.js project rendering", "PROJECT_COLORS assignment", "project_id lookup", "webui static JS", "search"]
timestamp: 2026-07-31T01:00:11.392353+00:00
source: agentmemory
session_id: 01ee7c61f99f
importance: 3
confidence: 1
---
# Summary

A search for project-list rendering/nodes in the webui static JS found no matches for those symbol names; instead the project feature is driven by a module-level cache `_allProjects` in sessions.js. That cache is populated from project data (line 5388), mutated on project creation (9132), used for color assignment via PROJECT_COLORS, and consumed by filtering/rendering loops (7633–7654, 8041, 9088). Any project UI work should target sessions.js around these lines rather than a separate project tree/node class.

## Facts
- Search in /Users/davec/hermes-webui/static for *.js (limit 40) returned 12 matches, all in sessions.js
- No matches for renderProjectsList(, _renderProjects, class ProjectNode, function.*Project.*Node, projectTree, or buildProject — project UI logic is not named with those patterns
- sessions.js:3874 declares `let _allProjects = [];  // cached project list`
- sessions.js:5388 assigns `_allProjects = projData.projects||[];` (loads project list from data)
- sessions.js:5628 returns `{projects:_allProjects||[]}` from a getter-like function
- sessions.js:5316 exposes `_allProjects` in an object/state structure
- sessions.js:7633 conditions rendering on `_allProjects.length>0||hasUnprojected`, then 7654 iterates `for(const p of _allProjects)`
- sessions.js:8041 looks up a session's project via `_allProjects.find(p=>p.project_id===s.project_id)`
- PROJECT_COLORS array used with index `_allProjects.length%PROJECT_COLORS.length` for new project color assignment (lines 9128, 9201)
- sessions.js:9132 pushes newly created project via `_allProjects.push(res.project)`
- Other iterators over _allProjects at lines 4298 and 9088

## Concepts
- project list cache
- sessions.js project rendering
- PROJECT_COLORS assignment
- project_id lookup
- webui static JS

## Files
- `/Users/davec/hermes-webui/static/sessions.js`

_Importance: 3 · Confidence: 1_

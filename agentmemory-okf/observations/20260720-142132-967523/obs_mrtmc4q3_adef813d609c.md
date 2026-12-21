---
type: Search
title: Grep agentmemory viewer for tab/session init functions
description: Mapping viewer/index.html architecture: switchTab, loadTab, session selection and route handling
resource: agentmemory://observation/obs_mrtmc4q3_adef813d609c
tags: ["JavaScript tab switching", "agentmemory viewer", "state.activeTab pattern", "single-page app route handling", "session selection", "search"]
timestamp: 2026-07-20T19:29:29.831202+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 3
confidence: 1
---
# Summary

Explored the agentmemory viewer source to understand how tabs are switched, loaded, and how session selection is wired. This mapping is needed to safely modify viewer UI behavior and avoid breaking tab/route state transitions.

## Facts
- switchTab(tab, opts) defined at line 1310; stops replay timer when leaving replay tab (line 1313), sets state.activeTab (1319), calls loadTab(tab) (1333)
- Async loadTab(tab) defined at line 1336; later resets per-tab state (loaded=false) and re-invokes loadTab(state.activeTab) at lines 3936-3939
- initGraph() defined at line 1829
- Session list items rendered with data-action="select-session" and data-session-id attribute (line 2931); handler at line 3952
- state.activeTab branches: dashboard -> refreshDashboard (3529), memories (3532), sessions (3535), activity (3538); timeline observation handling at 3683, dashboard at 3694, activity at 3698
- Tab buttons call switchTab(btn.dataset.tab) (3706); route links call switchTab(link.dataset.tabLink) (3713); route change calls switchTab(tabFromRoute(), {replaceRoute:true}) (3718 and 4205)
- Filter at line 3744: ignores messages if active tab not in tabsAffected and not dashboard
- Replay-only logic guarded at line 4198 (returns early if state.activeTab !== 'replay')

## Concepts
- JavaScript tab switching
- agentmemory viewer
- state.activeTab pattern
- single-page app route handling
- session selection

## Files
- `/Volumes/AI/agentmemory/src/viewer/index.html`

_Importance: 3 · Confidence: 1_

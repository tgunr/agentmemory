---
type: FileRead
title: Read use-statusbar-items.tsx lines 130-189
description: Routine read of status bar items hook in Hermes desktop app
resource: agentmemory://observation/obs_mxaeoiin_07f11b177809
tags: ["status bar items hook", "React hooks", "store selectors", "pane visibility", "Codicon icons", "i18n translation keys", "free tier trial model", "project hierarchy menu", "fileread"]
timestamp: 2026-12-05T12:45:47.327571+00:00
source: agentmemory
session_id: local-fb26e7290401df67aa3558aeea6e9355faf74ba95c487ef01d820b32cbb282c9
importance: 2
confidence: 1
---
# Summary

Partial read of the desktop status bar items hook file, covering helper functions (freeTierTrialModel, buildProjectHierarchyMenuItems) and the start of the useStatusbarItems hook signature. It reveals the hook's option shape, store selectors for session/gateway/pane visibility, and a health-check allowance comment about a usage-window status-bar gauge item. The file has 920 lines total and was truncated at line 189.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx (920 total lines, 37961 bytes)
- Read window offset=130, limit=60; output truncated at line 189 with a hint to continue at offset=190
- freeTierTrialModel(status) returns status?.available ? status.model || FREE_TIER_MODEL : null
- buildProjectHierarchyMenuItems(projectTree, currentProjectId, enterProject) flattens nestProjects(projectTree) into menu items, indenting labels by depth with non-breaking spaces ('\u00A0\u00A0'.repeat(depth))
- Project menu icons use Codicon: 'check' when project.id === currentProjectId, 'home' when project.isNoProject, else 'root-folder'
- Code comment notes a health check allowance: "allow CC FUNC_LINES -- usage-window plans: one status-bar gauge item, hidden for every other account; this hook was over both targets on main"
- The exported hook useStatusbarItems takes options: agentsOpen, changeSessionCwd, chatOpen, commandCenterOpen, extraLeftItems, extraRightItems, gatewayState, inferenceStatus, openAgents, openCommandCenterSection, requestGateway, statusSnapshot, toggleCommandCenter
- Hook pulls i18n copy from t.shell.statusbar, t.freeTier, and t.fileMenu via useI18n()
- Store selectors used: useStore($activeSessionId), useStore($activeGatewayProfile), useStore($paneVisible('terminal')), useStore($paneVisible('sessions'))
- Comment explains terminalShowing reflects visibility on-screen via $paneVisible('terminal') rather than the takeover store, which stays true behind stacked sibling tabs or minimized zones

## Concepts
- status bar items hook
- React hooks
- store selectors
- pane visibility
- Codicon icons
- i18n translation keys
- free tier trial model
- project hierarchy menu

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 2 · Confidence: 1_

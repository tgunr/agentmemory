---
type: CommandRun
title: Explored projects sidebar overview-row label usage
description: Listed app/chat/sidebar/projects/ and grepped overview-row.tsx for label/translate/onSelect patterns
resource: agentmemory://observation/obs_mxw01dhq_69a4ac9710d6
tags: ["React component props", "sidebar row labels", "project overview row", "internationalization strings", "プロジェクトサイドバー", "commandrun"]
timestamp: 2026-12-20T15:26:48.974197+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 4
confidence: 1
---
# Summary

A terminal command enumerated the projects sidebar directory and searched overview-row.tsx for label-related patterns. The grep revealed how project labels are rendered throughout the component, including sidebar row labels, reorder/enter/new-session/toggle/show-more labels, and auto-discovered project tips, all using translation strings from s.projects. This establishes the label architecture for the projects overview row.

## Facts
- Command ran in ~/.hermes/hermes-agent/apps/desktop/src, duration 98ms, exit code 0, no error
- Directory listing includes overview-row.tsx, overview-row.test.tsx, project-menu.tsx, workspace-groups.ts, worktree-dialog.tsx, and other project sidebar files
- overview-row.tsx exports ProjectBackRow component accepting { label: string; onClick: () => void } props at line 66
- Label usages found: SidebarRowLabel rendering (line 78), loadingMore/loadOlderLabel (line 182), reorder ariaLabel (line 248), labelLink with enter/autoDiscovered strings (lines 259-266), project.label rendering (line 271), newSessionIn labels (lines 286, 304), Tip with autoDiscovered label (line 315), toggle ariaLabel (line 339), showAllCount/showMoreIn labels (lines 375, 378)

## Concepts
- React component props
- sidebar row labels
- project overview row
- internationalization strings
- プロジェクトサイドバー

## Files
- `app/chat/sidebar/projects/overview-row.tsx`
- `app/chat/sidebar/projects/overview-row.test.tsx`
- `app/chat/sidebar/projects/project-menu.tsx`
- `app/chat/sidebar/projects/workspace-groups.ts`

_Importance: 4 · Confidence: 1_

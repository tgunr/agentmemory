---
type: Search
title: Sidebar component exports in desktop chat sidebar
description: Search of the desktop chat sidebar directory for exported Sidebar variants
resource: agentmemory://observation/obs_mtd88964_557a3cfafb8e
tags: ["React TSX sidebar components", "component exports", "sidebar UI primitives", "search_files", "search"]
timestamp: 2026-08-28T17:29:40.201796+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 3
confidence: 1
---
# Summary

A search for exported sidebar components across the desktop chat sidebar directory returned 150 matches, but only a truncated preview was provided. The first file, chrome.tsx, contains a collection of reusable sidebar primitives such as row stacks, dividers, shells, clusters, bodies, and links. This helps map the shared sidebar component API before narrowing the search.

## Facts
- Search targeted /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar with pattern export (default |function |const )?(Sidebar|ChatSidebar|SessionSidebar), context 3, and output_mode content.
- total_count was 150, but the output was truncated and suggested using offset=50 or narrowing the pattern or file_glob.
- The first matching file was chrome.tsx, which exports SidebarSectionMeta at line 17 as a muted slot beside a section label.
- chrome.tsx also exports SIDEBAR_LEAD_ICON_SIZE at line 53, SidebarRowStack at line 56, SidebarRowNest at line 61, SidebarDateDivider at line 70, SidebarRowShell at line 94, SidebarRowCluster at line 117, SidebarRowBody at line 122, and SidebarRowLink at line 127.
- Comments describe SidebarRowStack as a vertical gap-px grid, SidebarRowNest for nested rows such as session previews and worktree bodies, SidebarRowShell as a stretching row shell that excludes grab surface, SidebarRowBody as the session row main tap target, and SidebarRowLink as a tappable label with underline and truncation on the inner span.

## Concepts
- React TSX sidebar components
- component exports
- sidebar UI primitives
- search_files

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/chrome.tsx`

_Importance: 3 · Confidence: 1_

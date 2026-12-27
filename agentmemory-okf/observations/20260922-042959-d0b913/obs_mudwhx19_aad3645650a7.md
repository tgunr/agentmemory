---
type: FileRead
title: Read Cargo.toml feature flags section
description: Lines 500-521 of /Users/davec/Work/openwarp/app/Cargo.toml
resource: agentmemory://observation/obs_mudwhx19_aad3645650a7
tags: ["Cargo.toml", "Rust feature flags", "feature gates", "fileread"]
timestamp: 2026-09-23T09:28:44.155128+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 2
confidence: 1
---
# Summary

Read a section of Cargo.toml showing the default feature flags for a Rust project. The file contains feature gating configuration with well_known_mcp_ids and factory_mcp arrays, plus an extensive default feature list covering AI, UI, sharing, and workflow capabilities. More content remains beyond line 521.

## Facts
- Read Cargo.toml with offset=500, limit=22
- File is 1083 lines total, 33994 bytes
- Lines 500-501 show well_known_mcp_ids=[] and factory_mcp=[]
- Lines 502-521 define default feature list including agent_mode, osc_hyperlinks, viewing_shared_sessions, render_continuous_block_selections_with_single_border, shared_with_me, session_sharing_acls, external_agent_mode_context, shell_selector, minimalist_ui, avatar_in_tab_bar, full_screen_zen_mode, workflow_aliases, ligatures, dynamic_workflow_enums, rect_selection, reload_stale_conversation_files, loginless_conversion, warp_packs, ai_rules
- Output truncated; hint suggests using offset=522 to continue reading

## Concepts
- Cargo.toml
- Rust feature flags
- feature gates

## Files
- `/Users/davec/Work/openwarp/app/Cargo.toml`

_Importance: 2 · Confidence: 1_

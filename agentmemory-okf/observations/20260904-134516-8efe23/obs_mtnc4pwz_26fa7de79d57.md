---
type: Search
title: Tool search for background process/terminal management tools
description: Queried "process manage poll wait background terminal" across 73 available tools
resource: agentmemory://observation/obs_mtnc4pwz_26fa7de79d57
tags: ["background process management", "terminal tools", "tool discovery", "process polling and wait", "cron scheduling", "desktop GUI panes", "search"]
timestamp: 2026-09-04T19:16:35.504846+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 3
confidence: 1
---
# Summary

The agent searched the tool catalog for capabilities to manage and poll background terminal processes. The search surfaced process_manage as the primary tool for polling, waiting on, writing to, and killing background processes, plus desktop_ui tools (close_terminal, read_terminal, focus_pane) for viewing terminal panes and cronjob_manage for scheduled jobs. This established the available tool surface before attempting background process interaction.

## Facts
- Search returned 5 matching tools: process_manage, close_terminal, cronjob_manage, read_terminal, focus_pane
- process_manage (plugin: terminal) polls, waits on, logs, or kills background processes launched via terminal(background=true); actions include poll, log, wait, write, submit, close, kill
- process_manage write sends raw bytes with no newline; submit appends Enter (for answering prompts); close sends EOF to stdin; wait blocks until exit or timeout with partial output on timeout
- close_terminal (plugin: desktop_ui) only hides a background process's terminal tab in the Hermes desktop GUI; it does NOT kill the process
- read_terminal (plugin: desktop_ui) reads the in-app terminal pane; no args returns visible screen + total_lines, scrollback paged via start_line (0 = oldest) + count; JSON fields: total_lines, start, end, viewport_rows, cursor_row, text
- focus_pane (plugin: desktop_ui) reveals/focuses chat, files, terminal, review (git diff), or sessions panes; use desktop_preview for URLs/files
- cronjob_manage (plugin: cronjob) manages scheduled jobs with actions create, list, update, pause, resume, remove, run; always list first to get job IDs; run fires in background and outcome re-enters conversation
- 73 tools total were available to search

## Concepts
- background process management
- terminal tools
- tool discovery
- process polling and wait
- cron scheduling
- desktop GUI panes

_Importance: 3 · Confidence: 1_

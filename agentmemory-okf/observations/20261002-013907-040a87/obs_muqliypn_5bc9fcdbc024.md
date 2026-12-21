---
type: Search
title: Found session search and related agent tools
description: tool_search for "session search conversations" listed 212 available tools
resource: agentmemory://observation/obs_muqliypn_5bc9fcdbc024
tags: ["session_search", "FTS5", "Hermes sessions", "terminal process management", "cronjob scheduling", "tool_search", "search"]
timestamp: 2026-10-02T06:42:37.497695+00:00
source: agentmemory
session_id: 20261002_013907_040a87
importance: 3
confidence: 1
---
# Summary

The agent searched for session search conversations and discovered session_search plus process_manage and cronjob_manage. These tools enable recalling past FTS5 sessions, managing background terminal processes, and scheduling cron jobs. This is useful for resuming prior work and automating scheduled tasks.

## Facts
- tool_search query "session search conversations" returned total_available 212 and matched tools session_search, process_manage, and cronjob_manage.
- session_search is a plugin tool for recalling past conversations using FTS5; it supports four argument shapes: query for top-N matching sessions with top result fully hydrated, session_id plus around_message_id for a window around an anchor, session_id alone to read a whole session, and no args to browse recent sessions.
- A whole-session read resolves an @session profile/id link by splitting on "/" into profile and id.
- session_search results are actual database messages, not LLM-generated text.
- process_manage is a plugin tool named terminal for polling, waiting on, or killing background terminal processes started with terminal background true.
- Completed process results remain retrievable by session_id when resuming the owning conversation, up to 7 days, newest 64 results per profile, with rolling output tail.
- process_manage actions include poll for status plus new output, log for full paged output, wait to block until exit or timeout with partial output on timeout, write for raw bytes without newline, submit to append Enter and answer prompts, close to send EOF on stdin, and kill to terminate.
- cronjob_manage is a plugin tool for managing scheduled cron jobs; action create schedules a job from a prompt and/or skills, list inspects jobs, and update pause resume remove manage one job by job_id after always listing first and never guessing job IDs.
- cronjob_manage action run fires a job immediately in the background, returns a handle at once, does not wait or poll, and delivers the outcome back into the conversation when done; optional prompt adds transient context for that fire only.
- Cron jobs run on the main agent model set by hermes model when they fire.

## Concepts
- session_search
- FTS5
- Hermes sessions
- terminal process management
- cronjob scheduling
- tool_search

_Importance: 3 · Confidence: 1_

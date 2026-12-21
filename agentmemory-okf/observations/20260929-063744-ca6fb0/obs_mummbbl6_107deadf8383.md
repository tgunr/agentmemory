---
type: Search
title: Found process polling and cron job management tools
description: Tool search for "process poll background session output"
resource: agentmemory://observation/obs_mummbbl6_107deadf8383
tags: ["background process polling", "cron job management", "session-scoped output retrieval", "search"]
timestamp: 2026-09-29T11:53:35.849419+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 4
confidence: 1
---
# Summary

A tool search for background session output polling identified two relevant plugins: process_manage for polling/waiting/killing terminal background processes with session-scoped result retrieval, and cronjob_manage for scheduling and firing background cron jobs. This matters for choosing how to run and monitor long-running or scheduled operations in this environment.

## Facts
- Search returned 273 total available tools; matched process_manage and cronjob_manage
- process_manage (plugin: terminal) polls, waits on, or kills background terminal processes; results retrievable by session_id up to 7 days, newest 64 per profile, rolling output tail; actions: poll, log, wait, write, submit, close, kill
- cronjob_manage (plugin: cronjob) manages scheduled jobs; actions: create, list, update, pause, resume, remove, run; run fires immediately in BACKGROUND and returns a handle at once
- cronjob jobs run on the main agent model (current `hermes model` setting when they fire)

## Concepts
- background process polling
- cron job management
- session-scoped output retrieval

_Importance: 4 · Confidence: 1_

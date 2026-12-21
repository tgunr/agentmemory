---
type: CommandRun
title: Queried Hermes session DBs for sessions with no ended_at
description: Python sqlite3 script listed up to 3 most recent open sessions per Hermes state database
resource: agentmemory://observation/obs_mtcmxku6_ecfa4811b953
tags: ["sqlite3 queries", "Hermes session state database", "profiles directory layout", "session lifecycle (ended_at NULL)", "session 会话状态", "commandrun"]
timestamp: 2026-08-28T07:33:30.162774+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 4
confidence: 1
---
# Summary

A one-off sqlite3 Python script inspected all Hermes state databases (main plus six profile DBs) to find sessions still marked open (ended_at IS NULL), sorted newest-first. Every DB returned at least one open session, including several untitled entries and a cron-generated session in the systems profile, which matters for understanding session lifecycle/cleanup behavior and locating recent conversation context across profiles.

## Facts
- Script iterated over ~/.hermes/state.db plus ~/.hermes/profiles/*/state.db
- Query: SELECT id, title, started_at FROM sessions WHERE ended_at IS NULL ORDER BY started_at DESC, showing top 3 per DB
- Main DB ~/.hermes/state.db: (20260828_023019_aa3940, "do you have a file/folder organization skill"), (20260827_150001_a33599, "Review /session-transfer skill"), (20260827_101104_eb3618, "Find project folder location")
- Profile DBs present: ai, cc, develop, ollama, personal, systems
- profiles/ai: a9f0b22bda1a (no title), 20260729_175210_e08bb1 ("Hermes Agent Repository Inspection"), 20260727_115553_960968 ("Setting Hermes Profile Root Folder")
- profiles/cc: epoxy-coating topics (acetone mist on EPOXY flood coat, preventing epoxy sticking to standoff support, epoxy blemishes)
- profiles/develop: (20260827_145023_812f79, "Combine Project Leveler into TiltPal project"), 180d00109d43 (no title)
- profiles/ollama: three untitled sessions from 2026-08-17; profiles/personal: "Download USAA banking data for AI analysis" plus two untitled; profiles/systems: cron session cron_90fe00e4e84b_20260816_061358 plus two untitled
- Command exited with code 0, no errors; all DBs were readable

## Concepts
- sqlite3 queries
- Hermes session state database
- profiles directory layout
- session lifecycle (ended_at NULL)
- session 会话状态

## Files
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/profiles/ai/state.db`
- `/Users/davec/.hermes/profiles/cc/state.db`
- `/Users/davec/.hermes/profiles/develop/state.db`
- `/Users/davec/.hermes/profiles/ollama/state.db`
- `/Users/davec/.hermes/profiles/personal/state.db`
- `/Users/davec/.hermes/profiles/systems/state.db`

_Importance: 4 · Confidence: 1_

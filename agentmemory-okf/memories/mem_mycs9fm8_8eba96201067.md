---
type: Fact
title: # Define URL memory data model and recall interface

source: hermes
session_id: 
description: # Define URL memory data model and recall interface

source: hermes
session_id: local-f3416734a780aa9ce8a2026fb949e54bd0007293c83de2c6e09d3b016871f312
resource: hermes://session/local-f3416734a780aa9c
resource: agentmemory://memory/mem_mycs9fm8_8eba96201067
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_f7614c78"]
timestamp: 2027-01-01T09:21:08.684Z
source: agentmemory
strength: 7
---
# Content

# Define URL memory data model and recall interface

source: hermes
session_id: local-f3416734a780aa9ce8a2026fb949e54bd0007293c83de2c6e09d3b016871f312
resource: hermes://session/local-f3416734a780aa9ce8a2026fb949e54bd0007293c83de2c6e09d3b016871f312

# Conversation

- **Session ID:** `local-f3416734a780aa9ce8a2026fb949e54bd0007293c83de2c6e09d3b016871f312`
- **Source:** kanban
- **Model:** kilo-auto/efficient
- **Started:** 2026-12-31T09:35:06Z
- **Ended:** 2026-12-31T09:42:48Z
- **Messages:** 28
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_f7614c78`
- **Tokens:** 48592 in / 12071 out

---

### 👤 User — 2026-12-31T09:35:52Z

# Kanban task t_f7614c78: Define URL memory data model and recall interface

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_f7614c78

## Body
Goal: produce a short written spec that every other task in this effort builds against.

Deliverable: a markdown spec file (e.g. ~/notes/url-memory-spec.md) covering:
1. Record schema for a saved URL: id, url (normalized: scheme added, trailing slash stripped, lowercase host), title (fetched or user-supplied), tags (list of lowercase strings, e.g. ['marketing']), note (free text, optional), created_at (ISO 8601), source ('safari-shortcut' | 'cli' | 'manual').
2. Storage location and format: a single local JSONL or SQLite file under ~/.local/share/url-memory/ — pick one and justify briefly. Must be append-friendly and greppable, no cloud dependency.
3. Capture interface contract: the exact command or HTTP endpoint a capture client calls, its arguments (url, tag, optional note), and its success/error output shape. Assume a local CLI entrypoint named `urlmem` on PATH.
4. Recall interface contract: `urlmem recall <query>` where query matches against tags, title, note, and URL host; returns a ranked plain-text list of url + title + tags + date. Define ranking (exact tag match first, then substring match on title/note/host, newest first within a tier).
5. Deduplication rule: re-saving the same normalized URL merges tags rather than creating a duplicate row.

Acceptance: spec is concrete enough that a worker can implement capture and recall independently without asking questions; every field and command argument is named explicitly.

## Recent work by @default
- t_ce3b03dd — Kilo Usage Check (2026-12-30 11:36, 15h ago): Verified live on mini.local: the menu-bar Kilo meter is updating again — unattended refreshes moved it $129.34 (11:29:43) → $129.29 (11:35:43) with pass_used 18.25 → 18.29 and fresh cache timestamps, 
- t_b8ca3fdd — Reconcile findings and restore Kilo usage display (2026-12-30 11:31, 16h ago): Root cause is case (a): Kilo usage is recording (Hermes state.db has 40+ Kilo-gateway rows today), but the menu-bar meter was frozen on a 2026-12-26 cache ($132.74) because KILOCODE_API_KEY — a kilo_p
- t_920eb8e8 — Diagnose menu bar Kilo usage refresh path (2026-12-30 11:15, 16h ago): Menu bar value is rendered by ~/.hermes/scripts/KiloUsageBar (Swift, LaunchAgent com.davec.kilousagebar, PID 21479) polling kilo_usage_status.json every 15s and spawning kilo_usage.py when the status 
- t_772ef533 — Verify Kilo is recording usage locally (2026-12-30 11:15, 16h ago): Kilo's own local usage store is NOT recording: ~/.local/share/kilo/kilo.db's newest record is 2026-12-18 07:02:55 CST, and a fresh `kilo -a` probe returned 401 "authentication token is invalid" and ad
- t_88f1e873 — Daily job scanner (2026-12-20 11:12, 10d ago): Daily opportunity-scanner routine is assembled and runs end to end: a configurable source list (config.yaml, 11 entries, 8 enabled), scan → dedupe → classify → dated MD/JSON/CSV report. Verified here:


work kanban task t_f7614c78

### 🤖 Assistant — 2026-12-31T09:36:01Z

<details><summary>Reasoning</summary>

Let me orient with kanban_show and then write the spec. The deliverable: a markdown spec file at ~/notes/url-memory-spec.md. Let me check the workspace and the notes dir.

Let me also load the kanban-worker skill? The lifecycle is already injected. But skills rule says scan and load relevant. kanban-worker is relevant. Let me load it quickly along with kanban_show.

</details>

**Tool call: kanban_show**

```json
{}
```

**Tool call: ski

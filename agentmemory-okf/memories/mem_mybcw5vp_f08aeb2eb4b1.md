---
type: Fact
title: # Reset Docmost passwords for davec and admin on pve.local

source: hermes
sessi
description: # Reset Docmost passwords for davec and admin on pve.local

source: hermes
session_id: local-e61c8037aa26c49e91e313d45533203652655c7b34f08529c6588d2b99706e81
resource: hermes://session/local-e61c8037a
resource: agentmemory://memory/mem_mybcw5vp_f08aeb2eb4b1
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/projects/Develop"]
timestamp: 2026-12-31T09:23:08.946Z
source: agentmemory
strength: 7
---
# Content

# Reset Docmost passwords for davec and admin on pve.local

source: hermes
session_id: local-e61c8037aa26c49e91e313d45533203652655c7b34f08529c6588d2b99706e81
resource: hermes://session/local-e61c8037aa26c49e91e313d45533203652655c7b34f08529c6588d2b99706e81

# Conversation

- **Session ID:** `local-e61c8037aa26c49e91e313d45533203652655c7b34f08529c6588d2b99706e81`
- **Source:** kanban
- **Model:** kilo-auto/efficient
- **Started:** 2026-12-30T10:45:29Z
- **Ended:** 2026-12-30T10:58:11Z
- **Messages:** 87
- **CWD:** `/Users/davec/projects/Develop`
- **Tokens:** 53787 in / 15853 out

---

### 👤 User — 2026-12-30T10:46:16Z

# Kanban task t_80d22153: Reset Docmost passwords for davec and admin on pve.local

Assignee: default
Status:   running
Workspace: dir @ /Users/davec/projects/Develop

## Body
Goal: set the password for the Docmost users `davec` and `admin` to `PMN222130pmn!` on the self-hosted instance at https://docmost.polymicro.net, which runs on the host pve.local.

Context: Docmost is a self-hosted wiki/knowledge-base app. Password resets are typically done either through the admin UI (Settings -> Members -> user -> reset password) or, if UI access is unavailable, directly against the Docmost database/container on pve.local (e.g. exec into the Docmost container or connect to its Postgres instance and update the user's password hash using the app's own hashing routine, or use the app's CLI/admin recovery command).

Approach:
1. SSH to pve.local and confirm how Docmost is deployed (LXC/VM/container, compose stack, database backend) before changing anything.
2. Prefer the application-supported path (admin UI or official CLI) over hand-editing the database. If you must touch the DB, back up the relevant table/row first and use the same hash format the app expects.
3. Reset the password for `davec`, then for `admin`, to `PMN222130pmn!`.
4. Verify by logging in as each user at https://docmost.polymicro.net with the new password (use a private/incognito session or API login call so you don't clobber an existing session).

Acceptance criteria:
- Both `davec` and `admin` authenticate successfully at https://docmost.polymicro.net with password `PMN222130pmn!`.
- No other users, workspaces, or content are modified.
- Any backup taken before a direct DB change is left in place and its path reported.
- Report back: deployment layout found, method used, verification result for each account, and any follow-up concerns (e.g. shared/weak password policy, MFA state).

Do not paste the plaintext password into logs, tickets, or chat beyond what is required to complete and verify the reset.

## Recent work by @default
- t_d9843ae4 — Restore Docmost service at https://docmost.polymicro.net on pve.local (2026-12-30 04:03, 42m ago): Root cause: the Docmost container stack was never running on pve — Apache proxied docmost.polymicro.net to localhost:4000 where nothing listened (503), because the only Docmost containers present were
- t_75628d99 — Hermes profile movement (2026-12-30 03:21, 1h ago): Move to profile is back: a "Move to profile" submenu in the chat actions menu (classic + Portal) lists the other profiles on the same connection, then "Profile default" / "No project (infer from folde
- t_dbd7d134 — Add end-to-end tests for cross-profile chat moves (2026-12-30 03:15, 1h ago): Added end-to-end coverage for Move to Profile: 9 HTTP journeys over the real FastAPI app and two real profile stores (default-project landing, explicit project, auto fallback, invalid profile/project 
- t_e1644a13 — Restore Move to Profile menu with profile and project picker (2026-12-30 02:48, 1h ago): Move to profile is back in the chat actions menu: a "Move to profile" submenu (classic + Portal) lists the other profiles on the same connection, then offers "Profile default" / "No project (infer fro
- t_4e0fb6ea — Implement backend API for moving chats across profiles (2026-12-30 02:27, 2h ago): Implemented the backend Move-to-Profile API per MOVE-TO-PROFILE-CONTRACT.md: new authority-agnostic hermes_cli/session_move.py (plan/execute: target-project default ladder, zero-write validation in co

## Comment thread
comment from worker `auto-decomposer` at 2026-12-30 04:45, just now:
Specified — updated title, body and prom

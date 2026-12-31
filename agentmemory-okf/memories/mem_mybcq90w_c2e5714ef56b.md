---
type: Fact
title: # Restore Docmost service at https://docmost.polymicro.net on pve.local

source:
description: # Restore Docmost service at https://docmost.polymicro.net on pve.local

source: hermes
session_id: local-15f93473c833398777198bdb3379104c4a966df8d82b785dd0745dca084cf48c
resource: hermes://session/lo
resource: agentmemory://memory/mem_mybcq90w_c2e5714ef56b
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/projects/Develop"]
timestamp: 2026-12-31T09:18:32.796Z
source: agentmemory
strength: 7
---
# Content

# Restore Docmost service at https://docmost.polymicro.net on pve.local

source: hermes
session_id: local-15f93473c833398777198bdb3379104c4a966df8d82b785dd0745dca084cf48c
resource: hermes://session/local-15f93473c833398777198bdb3379104c4a966df8d82b785dd0745dca084cf48c

# Conversation

- **Session ID:** `local-15f93473c833398777198bdb3379104c4a966df8d82b785dd0745dca084cf48c`
- **Source:** kanban
- **Model:** kilo-auto/efficient
- **Started:** 2026-12-30T09:45:21Z
- **Ended:** 2026-12-30T10:08:18Z
- **Messages:** 98
- **CWD:** `/Users/davec/projects/Develop`
- **Tokens:** 64379 in / 21417 out

---

### 👤 User — 2026-12-30T09:46:00Z

# Kanban task t_d9843ae4: Restore Docmost service at https://docmost.polymicro.net on pve.local

Assignee: default
Status:   running
Workspace: dir @ /Users/davec/projects/Develop

## Body
Goal: https://docmost.polymicro.net must respond successfully again. The Docmost instance runs on pve.local and is currently not answering requests.

Investigate in this order, recording findings as you go:
1. Confirm the failure mode from outside: `curl -sv https://docmost.polymicro.net` (note DNS resolution, TCP connect, TLS handshake, HTTP status, and any proxy error page). Also test from pve.local itself to separate DNS/network issues from application issues.
2. Verify DNS: does docmost.polymicro.net resolve to the expected address (pve.local / its LAN IP)? Check both public and local resolver behavior.
3. Check the reverse proxy on pve.local (nginx / Caddy / Traefik — whichever fronts the domain): is the vhost present and enabled, does the upstream target match the actual Docmost container/port, are TLS certs valid and unexpired, and are there errors in the proxy error log?
4. Check the Docmost stack itself: container/VM/service status (`docker ps -a`, `docker compose ps`, or systemctl status for the relevant unit), recent logs (`docker logs --tail 200 <docmost>`), and whether it is listening on the expected port (`ss -ltnp`). Look for crash loops, OOM kills, failed DB/Redis connections, disk-full conditions, or expired volumes.
5. Check host health: disk space (`df -h`), memory, and recent journal entries around the time the outage started.

Remediate the root cause you find — restart the failing component, fix the proxy upstream/config, renew certs, free disk space, or repair the DB connection as appropriate. Prefer the least invasive fix that restores service, and avoid destructive actions on the Docmost data volume.

Acceptance criteria:
- `curl -sS -o /dev/null -w '%{http_code}' https://docmost.polymicro.net` returns a 2xx/3xx response (e.g. 200 or a redirect to the login page).
- The Docmost container/service is running and stable (no restart loop) for at least a few minutes after the fix.
- TLS certificate is valid and not near expiry.
- You report back: the root cause, the exact change made, and the verification output.

## Recent work by @default
- t_75628d99 — Hermes profile movement (2026-12-30 03:21, 23m ago): Move to profile is back: a "Move to profile" submenu in the chat actions menu (classic + Portal) lists the other profiles on the same connection, then "Profile default" / "No project (infer from folde
- t_dbd7d134 — Add end-to-end tests for cross-profile chat moves (2026-12-30 03:15, 29m ago): Added end-to-end coverage for Move to Profile: 9 HTTP journeys over the real FastAPI app and two real profile stores (default-project landing, explicit project, auto fallback, invalid profile/project 
- t_e1644a13 — Restore Move to Profile menu with profile and project picker (2026-12-30 02:48, 56m ago): Move to profile is back in the chat actions menu: a "Move to profile" submenu (classic + Portal) lists the other profiles on the same connection, then offers "Profile default" / "No project (infer fro
- t_4e0fb6ea — Implement backend API for moving chats across profiles (2026-12-30 02:27, 1h ago): Implemented the backend Move-to-Profile API per MOVE-TO-PROFILE-CONTRACT.md: new authority-agnostic hermes_cli/session_move.py (plan/execute: target-project default ladder, zero-write validation in co
- t_7f205532 — Investigate Move to Project flow and define profile-move contract (2026-12-30 02:02, 1h ago): Investigation done and contract written: `/Users/davec/projects/Dev

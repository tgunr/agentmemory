---
type: Fact
title: # Kill stale ai.hermes.gateway processes (PIDs 20842/20875)

source: hermes
sess
description: # Kill stale ai.hermes.gateway processes (PIDs 20842/20875)

source: hermes
session_id: local-871414aa84b23fd5ad95d0329c02fdbf0a959b20fdddeb632b6686aa3eddde8a
resource: hermes://session/local-871414aa
resource: agentmemory://memory/mem_mxub1u6c_d34ce1e351af
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_9055f7da"]
timestamp: 2026-12-19T10:59:32.220Z
source: agentmemory
strength: 7
---
# Content

# Kill stale ai.hermes.gateway processes (PIDs 20842/20875)

source: hermes
session_id: local-871414aa84b23fd5ad95d0329c02fdbf0a959b20fdddeb632b6686aa3eddde8a
resource: hermes://session/local-871414aa84b23fd5ad95d0329c02fdbf0a959b20fdddeb632b6686aa3eddde8a

# Conversation

- **Session ID:** `local-871414aa84b23fd5ad95d0329c02fdbf0a959b20fdddeb632b6686aa3eddde8a`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-19T06:11:21Z
- **Ended:** 2026-12-19T06:19:10Z
- **Messages:** 16
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_9055f7da`
- **Tokens:** 49380 in / 5690 out

---

### 👤 User — 2026-12-19T06:12:00Z

# Kanban task t_9055f7da: Kill stale ai.hermes.gateway processes (PIDs 20842/20875)

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_9055f7da

## Body
Goal: stop Mini's leftover Hermes gateway if it is still running.

Steps:
1. Inspect each PID: `ps -p 20842,20875 -o pid=,ppid=,comm=,args=` (also `pgrep -fl ai.hermes.gateway`).
2. Safety check: only act on a PID if its command/args actually reference ai.hermes.gateway or the Hermes gateway binary. PIDs can be recycled by the OS — if the PID now belongs to an unrelated process, do NOT kill it; report the mismatch instead.
3. If it matches, send SIGTERM first: `kill -TERM <pid>`, wait up to ~10s, re-check with `ps -p <pid>`.
4. If still alive after the grace period, escalate: `kill -KILL <pid>`.
5. Also catch any child/duplicate gateway processes found via pgrep, applying the same verification.

Acceptance criteria:
- No process matching ai.hermes.gateway remains (verified with `pgrep -fl ai.hermes.gateway` returning nothing).
- Report back: which PIDs existed, whether each was actually the gateway, how each was terminated (TERM vs KILL), and any PIDs skipped because they were unrelated processes.
- Do not touch other Hermes processes (kanban dispatcher, agent workers) unless they are children of the killed gateway.

## Recent work by @default
- t_f621ea90 — Outbound caller ID still 7269991835 on voipms trunk/route (and leftover CARLTON TC test context) (2026-12-18 19:14, 4h ago): Outbound caller ID now presents 9365043330 end to end. On the FreePBX VM: voipms trunk outcid, voipms-out route outcid and extensions 100/101 outbound CID all set to 9365043330 (plus the live astDB AM
- t_c0664614 — Fix dead inbound route for 7269991835 (TC1 points at nonexistent 'ivr' context) (2026-12-18 18:51, 5h ago): Fixed the dead 7269991835 inbound route: time condition 1's true destination was the legacy 'ivr,1,1' (no such context) and now points at IVR 1 ('ivr-1,s,1') like TC2 does for ivr-2; reloaded FreePBX.
- t_4a108917 — Enable ollama-router in Hermes once Ollama runs on pve (2026-12-18 18:40, 5h ago): Enabled ollama-router end to end on pve: added a user-level ollama.service (Ollama 0.9.6 on 127.0.0.1:11434, enabled + lingering, system unit stays masked), set HF_HUB_OFFLINE=1/OLLAMA_HOST/PYTHONPATH
- t_8bf46ced — Deploy Docmost app on pve (:4000) so docmost-mcp tools work (2026-12-18 18:14, 5h ago): Deployed Docmost on pve with rootful Podman (docmost + postgres:18 + redis:8 on a dedicated network, :4000 published) and created the first workspace/owner account. Fixed the real MCP bug too: DOCMOST
- t_32793af7 — Chage phone number (2026-12-18 17:38, 6h ago): Root ask is done and verified: carltoncrafted.com shows only 936-504-3330 (tel:9365043330 on contact.php, zero occurrences of the old numbers across 120 crawled URLs, desktop DOM and 390px mobile view

## Comment thread
comment from worker `auto-decomposer` at 2026-12-19 00:11, just now:
Specified — updated title, body and promoted to todo.


work kanban task t_9055f7da

### 🤖 Assistant — 2026-12-19T06:12:10Z

<details><summary>Reasoning</summary>

rt1.prd1.E8Tk6qkXQg5e9JaSt+zk0TGCE/XAR9I5CriwyTu7fuUCKH6tYfeRCnmEsZQjoWBL9Sru+xqKV3YRLdjQh3sa982Ufv1FrAmZPVwjgXjbpKABDxMdTMUIpQS4QwNI9QFJXmhkn8j2bY6NA42VNaemm0tzBU5HByoAfja/2DqH4NBLCn6YwEvBnhltlAo4fFHhIQfjl9WvUz6Lcq6WxGSd0040ue04E8T0cGZZj1PE4b+uAVG6Q7ox+rMRKebGYsYpBn2FgVBUWxairfodPFQe8szeRmVdW5u4kSvMk0Px21aezVa4H0BjrinDCd0cqr8u7/lRkavHhijY6sqbeoFncp+kD9hPl2PQAIobY8ELXs4v4FG6/whnQy3dKfuZLXhsaLxcE1gj+ddNcxYRzKxfAL98vs7JV5jBUlP2R8Oq9nkoPlYO9JEHYUEs2wDBmhuhZF

---
type: Fact
title: # Research local marketplace channels and requirements

source: hermes
session_i
description: # Research local marketplace channels and requirements

source: hermes
session_id: local-30172f8c132de26eb9b5f601cc3debee00b6abccdcd0034c4b5975cbb5bb14bd
resource: hermes://session/local-30172f8c132de
resource: agentmemory://memory/mem_mxpysjxm_732ba9d7e0f3
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes/kanban/workspaces/t_010f80ff"]
timestamp: 2026-12-16T10:05:35.757Z
source: agentmemory
strength: 7
---
# Content

# Research local marketplace channels and requirements

source: hermes
session_id: local-30172f8c132de26eb9b5f601cc3debee00b6abccdcd0034c4b5975cbb5bb14bd
resource: hermes://session/local-30172f8c132de26eb9b5f601cc3debee00b6abccdcd0034c4b5975cbb5bb14bd

# Conversation

- **Session ID:** `local-30172f8c132de26eb9b5f601cc3debee00b6abccdcd0034c4b5975cbb5bb14bd`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-15T14:31:33Z
- **Ended:** 2026-12-15T14:41:02Z
- **Messages:** 68
- **CWD:** `/Users/davec/.hermes/kanban/workspaces/t_010f80ff`
- **Tokens:** 114136 in / 16559 out

---

### 👤 User — 2026-12-15T14:31:59Z

# Kanban task t_010f80ff: Research local marketplace channels and requirements

Assignee: default
Status:   running
Workspace: scratch @ /Users/davec/.hermes/kanban/workspaces/t_010f80ff

## Body
Investigate each named venue (Nextdoor, Facebook Marketplace, Amazon, and the venue the user called 'Willis Patch'—verify whether they mean Patch.com, Willits Patch, or another local outlet) plus any other relevant local marketplaces or classifieds for a small business. For each channel capture: eligibility and location constraints, listing or product formats, fees, approval or account requirements, audience/reach, posting cadence, rules that could get a listing removed, and how orders or leads are received. Prefer primary sources and official help pages; note open questions. Deliverable: a structured comparison table or bullet list with source links and a short note on fit for the website's likely offer.

## Recent work by @default
- t_439f5073 — Launch OpenWarp and resolve runtime failures (2026-12-15 08:31, just now): OpenWarp launched and stayed up: WarpOss GUI window is on screen, the zsh shell bootstrapped successfully, and the process has been running 11+ minutes with no crash or panic. The startup blocker was 
- t_3060a0ca — Send admin reset email with link to set a new password (2026-12-15 08:25, 5m ago): Built and deployed the reusable reset-email template + mail transport (auth/mail-lib.php) and wired it into cc_auth_send_reset_email(): subject 'Reset your Carlton TC password', plain-text and HTML bo
- t_11228515 — Configure, build, and run OpenWarp from ~/work/OpenWarp without /volumes (2026-12-15 08:22, 9m ago): ~/work/OpenWarp is now the only source/build location for OpenWarp. An exhaustive ripgrep (hidden + ignored files, excluding target/.git) finds zero references to /Volumes/sources/OpenWarp in the repo
- t_895d5f81 — Implement password reset token API endpoints (2026-12-15 07:53, 38m ago): Implemented and deployed the password reset API on the Carlton Crafted admin login: POST /auth/forgot-password (generic 200 for known/unknown emails, per-IP and per-email throttling, reset email) and 
- t_aa4dba71 — QA gold-on-black rendering across designs and breakpoints (2026-12-15 07:26, 1h ago): QA of carltoncrafted.com/designs/ complete: 238/242 cards render gold on black at 375/768/1440 px; 4 cards fail from 3 source assets (blank MonsteryPodkladki thumb → empty black card, high; Flow photo


work kanban task t_010f80ff

### 🤖 Assistant — 2026-12-15T14:32:10Z

**Tool call: kanban_show**

```json
{
  "task_id": "t_010f80ff"
}
```

**Tool call: kanban_attachments**

```json
{
  "task_id": "t_010f80ff"
}
```

### 🤖 Assistant — 2026-12-15T14:32:17Z

**Tool call: kanban_show**

```json
{
  "task_id": "t_168f9643"
}
```

**Tool call: kanban_show**

```json
{
  "task_id": "t_7027fb78"
}
```

**Tool call: kanban_show**

```json
{
  "task_id": "t_c99e3677"
}
```

### 🤖 Assistant — 2026-12-15T14:32:27Z

**Tool call: web_extract**

```json
{
  "urls": [
    "https://carltoncrafted.com"
  ]
}
```

**Tool call: web_search**

```json
{
  "query": "\"Willis Patch\" Texas Patch.com community news"
}
```

**Tool call: web_search**

```json
{
  "query": "Patch.com Willits California local news site"
}
```

### 🤖 Assistant — 2026-12-15T14:32:49Z

**Tool call: browser_exec**

```json
{
  "code": "# Checking what carltoncrafted.com sells\nnew_tab(\"https://carltoncrafted.com\")\nwait_for_load()\nprint(js(\"document.title\"))\nprint(js(\"document.body.innerText.slice(0, 2500)\"))",
  "timeout_s": 180
}
```

**Tool call: web_search**

```json
{
  "query"

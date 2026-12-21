---
type: Fact
title: # Verify website and phone system changes end to end

source: hermes
session_id:
description: # Verify website and phone system changes end to end

source: hermes
session_id: local-3951fcfc6fcdf640be3612c38a56554880dce9a151db4b02559326251878bfce
resource: hermes://session/local-3951fcfc6fcdf64
resource: agentmemory://memory/mem_mxuahpca_f0222159f102
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_9ed4c11f"]
timestamp: 2026-12-19T10:43:53.149Z
source: agentmemory
strength: 7
---
# Content

# Verify website and phone system changes end to end

source: hermes
session_id: local-3951fcfc6fcdf640be3612c38a56554880dce9a151db4b02559326251878bfce
resource: hermes://session/local-3951fcfc6fcdf640be3612c38a56554880dce9a151db4b02559326251878bfce

# Conversation

- **Session ID:** `local-3951fcfc6fcdf640be3612c38a56554880dce9a151db4b02559326251878bfce`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-18T23:02:58Z
- **Ended:** 2026-12-18T23:42:47Z
- **Messages:** 141
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_9ed4c11f`
- **Tokens:** 231511 in / 58200 out

---

### 👤 User — 2026-12-18T23:03:30Z

# Kanban task t_9ed4c11f: Verify website and phone system changes end to end

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_9ed4c11f

## Body
Goal: Independently confirm both changes are live and correct.

Approach:
1. Load https://carltoncrafted.com in a fresh browser session (and mobile view) and check every page for the old number; click tel: links and confirm they resolve to 9365043330.
2. Dial the main line and walk through every voice menu, noting what each prompt says and whether it says "Carlton Crafted" and the correct number.

Acceptance criteria:
- Zero old numbers found on the site; all tel: links correct.
- All voice menus audibly say "Carlton Crafted"; no broken menu options.
Produce a short pass/fail checklist with the exact page URLs and menu paths tested, and file follow-up items for anything that fails.

## Recent work by @default
- t_ffa2872e — Set VoIP/MS voice menus to announce "Carlton Crafted" (2026-12-18 17:02, just now): Rebranded every voice prompt on the VoIP/FreePBX system to "Carlton Crafted": regenerated and installed the main IVR menu, info line, after-hours greeting and both voicemail greetings (7 files, old ve
- t_9a871617 — Update phone number to 9365043330 on carltoncrafted.com (2026-12-18 16:25, 37m ago): Crawled the whole site (home, contact, about, coming-soon, designs, signs, wall, sitemap, admin login) plus the two Apache trees behind it and found every phone number: the live site already shows 936
- t_7af13b2d — Verify migrated MCP servers and Hermes connectivity end to end (2026-12-18 15:42, 1h ago): Verified all 4 migrated MCP servers run on pve and answer real MCP handshakes, and that Hermes can use 3 of the 4 end to end. agentmemory (54 tools, memory_profile PASS, livez ok), docmost-mcp (11 too
- t_144508f3 — Update Hermes MCP config to target pve.local (2026-12-18 15:36, 1h ago): Repointed the 4 migrated MCP servers (agentmemory, docmost, zen, ollama-router) at pve's /opt/mcp installs in all 5 Hermes configs (root + default/ctc/free/systems), keeping server names stable; every
- t_3acafcc6 — Rsync portable MCP servers to pve.local and install dependencies (2026-12-18 15:02, 2h ago): Migrated all 4 PORTABLE MCP servers from Mini.local to pve.local and made them runnable under systemd: agentmemory (:3111 MCP/REST, :3113 viewer, :49134 engine), docmost-mcp (:9701), mcp-ollama-router


work kanban task t_9ed4c11f

### 🤖 Assistant — 2026-12-18T23:03:57Z

<details><summary>Reasoning</summary>

rt1.prd1.w1w7/DN+y/BiZ9ma/eOe73dJOgo1EpbBJPYjRS4kOAXdYlXibKqfH51rOfha004NgkBIm5wPqqv8c0MYM7duXXtnpUhgHM2iBWeOaWfXyxseDggrWVHiNJHWwxM6R4wHu9Ec4HvGlKzkVn0IBomyWaSUQ4BS1cXYP81GAvW4WS3iKThNTvqelRQn7Ejg0Ydbx+NqMOm+8Aw65CzTlUAjNh5OJlEN23f1Z85MAR9ZttZJ9XJ+z/PeZ9kKm5sFM8o1hbk1+vrVDySOoMpHGcgG4px/hacr/s7138QqHuBNjTfMdiPvLIGPr8OxbFB26DK9UODwkcDLITyUTZroU3M48ARM+1hepe0NMBWNDYjYO5uoUplbZmpL6i5zrnbOa0wPvy8hgGlkodsoWsknNay1W6F29ddb8bGGiAtdWCVx7DrszLK5mzAXSob8x0KwhfsMulQvUblwUPeK/M5g30hYswtgP51xeNOOjv2bLRy0z0kw+dh1ZVOQedsT39ZppHcYSyHps45f2g9p4k1SLMAUEEzoxrJ2RO7NplJeiG4xOAsFpvGf3X5vz5M+qYqBnLplec9+Dx4/mcRJ6xQ81f29Q0VBQxQypTfo1SYMuQ7B9jesmcD0SOGz5Zz5jDfvIFx484SmDS8IJghvn9y9vHlMAjeQ5sBWf3ac6x+abL3BtmH3Ysw=

</details>

**Tool call: kanban_show**

```json
{}
```

**Tool call: skill_view**

```json
{
  "name": "carltoncrafted-website"
}
```

**Tool call: skill_view**

```json
{
  "name": "jpeng-voip-manager"
}
```

### 🤖 Assistant — 2026-12-18T23:04:05Z

<details><summary>Reasoning</summary>

rt1.prd1.VZZES9US2LoQrFlqWenfjkwv56+fYnzuvLAVQ1WJ4Ks2TXBlGKNnle/9PbDWpLlZXTGcpgSW6q2I

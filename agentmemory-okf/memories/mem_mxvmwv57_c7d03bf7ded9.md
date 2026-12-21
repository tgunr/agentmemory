---
type: Fact
title: # Implement read-only Amazon order-history lookup

source: hermes
session_id: lo
description: # Implement read-only Amazon order-history lookup

source: hermes
session_id: local-8e515e798b966dfb409efc00c88a1d094f575fbd671a2d00cdc3f55d0d059a1e
resource: hermes://session/local-8e515e798b966dfb40
resource: agentmemory://memory/mem_mxvmwv57_c7d03bf7ded9
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_e9953b8d"]
timestamp: 2026-12-20T09:19:20.846Z
source: agentmemory
strength: 7
---
# Content

# Implement read-only Amazon order-history lookup

source: hermes
session_id: local-8e515e798b966dfb409efc00c88a1d094f575fbd671a2d00cdc3f55d0d059a1e
resource: hermes://session/local-8e515e798b966dfb409efc00c88a1d094f575fbd671a2d00cdc3f55d0d059a1e

# Conversation

- **Session ID:** `local-8e515e798b966dfb409efc00c88a1d094f575fbd671a2d00cdc3f55d0d059a1e`
- **Source:** kanban
- **Model:** subq-savant-latest
- **Started:** 2026-12-19T12:30:35Z
- **Ended:** 2026-12-19T12:58:58Z
- **Messages:** 90
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_e9953b8d`
- **Tokens:** 240209 in / 94507 out

---

### 👤 User — 2026-12-19T12:31:34Z

# Kanban task t_e9953b8d: Implement read-only Amazon order-history lookup

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_e9953b8d

## Body
Goal: build the read-only half of the Amazon tool: list recent orders and fetch details for a specific order.

Approach: follow the design docs from the research and credential tasks. Reuse the keychain-backed session helper; do not duplicate auth logic.

Scope:
- A function/tool to list the N most recent orders (order id, date, items, total, status) and one to fetch a single order's details (items, prices, shipping status, tracking if shown).
- Structured output (e.g. JSON) rather than scraped HTML blobs; handle pagination or 'show more' where needed.
- Robust failure handling: expired session -> clear error asking the user to re-authenticate; unexpected page layout -> log a screenshot path and fail loudly rather than returning wrong data.
- Tests against saved HTML fixtures or a mocked browser; no live account required to run the test suite.

Acceptance: documented CLI/tool entry point, passing tests, and a manual smoke-test checklist the user can run against their own account.

## Recent work by @default
- t_b686a659 — Reseach accessory for Newe Macbook Pro (2026-12-19 06:30, just now): All research is done and consolidated. The machine in your session history is the 16-inch MacBook Pro (2026), M5 Pro, 24GB/2TB: 3× Thunderbolt 5 (USB-C, DisplayPort 2.1), 1× HDMI 2.1-class (8K60/4K240
- t_965b505b — Synthesize final MacBook Pro accessory recommendation (2026-12-19 06:27, 2m ago): Wrote a one-page purchase recommendation combining the port fact sheet, 10GbE dock research and INNOCN connection plan. Primary pick is the Sonnet Echo 21 TB5 SuperDock (ECHO-DK21-T5, $499.99) - the o
- t_910c8483 — Implement selection/clipboard capture and Hermes send (2026-12-19 06:27, 3m ago): Implemented the PopClip→Hermes action end to end. hermes.js captures the selection (or the clipboard via pasteboard.text, read-only) with trimming, validates endpoint/API key, builds POST /v1/runs (se
- t_8c9c784f — Research viable Amazon account access approaches and recommend one (2026-12-19 06:26, 3m ago): Researched Amazon access paths and wrote RECOMMENDATION.md: no consumer order/checkout API exists (SP-API is seller-scoped, PA-API is dead → Creators API is catalog/affiliate only, Amazon Pay is merch
- t_b9482108 — Verify Innicon monitor inputs and required adapters (2026-12-19 06:24, 6m ago): Searched sessions and files for the monitor model: no reference exists, so the model is unknown and the report states exactly what to confirm (back-label model number, OSD input list, USB-C port role


work kanban task t_e9953b8d

### 🤖 Assistant — 2026-12-19T12:31:41Z

<details><summary>Reasoning</summary>

rt1.prd1.ELREtJA4YNM0ffj/fqQnoJ5eEWoBEhntEVmcgbdLz+QUbKbcgWkRkGLymVqgubS/l11N19nXUFmEaVDPWm3oKcxpGgXf2GYCn3SWEihV6HrdAPWacqM6UTx5IXPHqFUPd0TDM5cb/36ICYwRjVX5u+OYxb93a/zWKHv9vkgkTXBzJtM9C1gDhA0=

</details>

**Tool call: kanban_show**

```json
{}
```

### 🤖 Assistant — 2026-12-19T12:31:47Z

<details><summary>Reasoning</summary>

rt1.prd1.c5Sp71sO4/c2ksez+EYcUQEzKfzqKmC/N8k8esc9W7c8V4ydTZlZENxFy/5Y/QctaUBheD8XolGy00+Uzzoaojm8i7mYTFITQnK+oCKjqrOjnj5u3ppX7JV+ccn8fkE5fqPXFf7K6AiMa1FPagAUn258cjG1yUm86n6Q5mC8C6l2EDehY8hDxA0GYd3asN1lQfaC6/owjoMUbN4OdDcZrsM0ZR/TxyaaxGK+s5PWwgpV/PONdG2djEEKbajBgg58S0wd1nmS1iMKqUChT5Xn1K/lOUlCoolluZAoYt+QaX9q7A6e3/zVPtj5s67KNMJ/KT2qVHWnGvPXDX5VEuhuD77XzxN2u1tvAg34amzIAJIL7odmeWxwtzWlyqKQViilk0yn+8TeEwA0L7tpDqPJONFo1Wt2S61izyC+GDJkt2eDI6l3XOKr8JJJMlHKfOTMvbYWku2GxmHzhzI

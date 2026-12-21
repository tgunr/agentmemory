---
type: Fact
title: # Implement guarded Amazon ordering flow with confirmation

source: hermes
sessi
description: # Implement guarded Amazon ordering flow with confirmation

source: hermes
session_id: local-cbb07d8fd30f406d1e30500765c44ce2eb3f4119dd3837685186e8125ade9fe5
resource: hermes://session/local-cbb07d8fd
resource: agentmemory://memory/mem_mxvmx8u1_cb3b9d0163b7
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_f40bd249"]
timestamp: 2026-12-20T09:19:38.607Z
source: agentmemory
strength: 7
---
# Content

# Implement guarded Amazon ordering flow with confirmation

source: hermes
session_id: local-cbb07d8fd30f406d1e30500765c44ce2eb3f4119dd3837685186e8125ade9fe5
resource: hermes://session/local-cbb07d8fd30f406d1e30500765c44ce2eb3f4119dd3837685186e8125ade9fe5

# Conversation

- **Session ID:** `local-cbb07d8fd30f406d1e30500765c44ce2eb3f4119dd3837685186e8125ade9fe5`
- **Source:** kanban
- **Model:** subq-savant-latest
- **Started:** 2026-12-19T12:32:43Z
- **Ended:** 2026-12-19T12:56:47Z
- **Messages:** 133
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_f40bd249`
- **Tokens:** 198736 in / 72536 out

---

### 👤 User — 2026-12-19T12:33:35Z

# Kanban task t_f40bd249: Implement guarded Amazon ordering flow with confirmation

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_f40bd249

## Body
Goal: build the ordering half of the Amazon tool, with safety guardrails that make accidental purchases impossible.

Approach: reuse the shared auth/session helper and the guardrail spec from the design task.

Scope:
- Add-to-cart and checkout flows driven by an explicit request (ASIN or product URL, quantity, optional shipping option).
- Default behavior is a dry run: navigate to the checkout page, extract item, quantity, price, shipping address, and estimated total, and return them without placing the order.
- Real submission only when the caller passes an explicit confirm token that matches the extracted summary; refuse if price, quantity, or address changed since the dry run or if the total exceeds the configured cap.
- Idempotency: record placed order ids so a retry cannot double-order.
- Never bypass captchas/OTP silently; pause and ask the user.
- Tests with a mocked checkout page covering: happy path, price-changed refusal, cap exceeded, and double-submit prevention.

Acceptance: passing tests and a manual end-to-end dry run on the user's account documented in the README.

## Recent work by @default
- t_9f86a4a2 — Design credential, session, and safety guardrails for Amazon access (2026-12-19 06:31, just now): Wrote the Amazon credential/session/safety design doc (secret inventory with all 5 named secrets, exact macOS `security` commands, one-time headed login + MFA with ephemeral-profile cleanup, sliding s
- t_b686a659 — Reseach accessory for Newe Macbook Pro (2026-12-19 06:30, 2m ago): All research is done and consolidated. The machine in your session history is the 16-inch MacBook Pro (2026), M5 Pro, 24GB/2TB: 3× Thunderbolt 5 (USB-C, DisplayPort 2.1), 1× HDMI 2.1-class (8K60/4K240
- t_965b505b — Synthesize final MacBook Pro accessory recommendation (2026-12-19 06:27, 4m ago): Wrote a one-page purchase recommendation combining the port fact sheet, 10GbE dock research and INNOCN connection plan. Primary pick is the Sonnet Echo 21 TB5 SuperDock (ECHO-DK21-T5, $499.99) - the o
- t_910c8483 — Implement selection/clipboard capture and Hermes send (2026-12-19 06:27, 5m ago): Implemented the PopClip→Hermes action end to end. hermes.js captures the selection (or the clipboard via pasteboard.text, read-only) with trimming, validates endpoint/API key, builds POST /v1/runs (se
- t_8c9c784f — Research viable Amazon account access approaches and recommend one (2026-12-19 06:26, 6m ago): Researched Amazon access paths and wrote RECOMMENDATION.md: no consumer order/checkout API exists (SP-API is seller-scoped, PA-API is dead → Creators API is catalog/affiliate only, Amazon Pay is merch


work kanban task t_f40bd249

### 🤖 Assistant — 2026-12-19T12:33:40Z

<details><summary>Reasoning</summary>

rt1.prd1.46MsOuHuzLNx6t9d3NJmZsoWlncOSWLIrf7ZU0I1SkCa6puHWQwRoxhvBp0TSqnnjZbyqYsdVKlZ8FrabQcTDhTvq9bkGwfa4UFfzV22DWbi7tPQ4NDSvWv7c1f0xAhUcuvG/B75Tm6tL4Q39WETOe/9qmKZCczrYAydAhKiq2l43YBzX4Xn/r7rz5xv

</details>

**Tool call: kanban_show**

```json
{}
```

### 🤖 Assistant — 2026-12-19T12:33:45Z

<details><summary>Reasoning</summary>

rt1.prd1.gffEAwNL1i3EjFGaLhYF5jKCK8n+4zkl4bNAMs4xnn3hI2MAdNvXQw2EKCY48VS4n0CvqoSqsYbQN8TYVwrwiKxbZQnwlG0NtoIHDkEzmAZpXEAxccIDbO05JqUooYPlN+h9sMLJwFI9fa6wB6AJO0eXC3W/UBcIAYZN4962/XiqsARvUk8IpDTrGMI0i2KXEgdLhQI90wKpav2zbd+isGepBr4DfyCW+IkOHXzZR9yEyL6Ntgssu098KjfDEA/G5NWTbif86ay/K6Jf5ytI02z6PSnPYycHwETbDwSaK3pTb3mK/yUPeKV8V6dopaR5QRBeWF7Nu/

---
type: Fact
title: # Amazon access

source: hermes
session_id: local-28d62a0493360952c195567635a4c4
description: # Amazon access

source: hermes
session_id: local-28d62a0493360952c195567635a4c4bf83aa13e9460ea92f3cb235c5784b5890
resource: hermes://session/local-28d62a0493360952c195567635a4c4bf83aa13e9460ea92f3cb2
resource: agentmemory://memory/mem_mxvmw9q8_3d22bd672dd2
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_792c9df4"]
timestamp: 2026-12-20T09:18:53.062Z
source: agentmemory
strength: 7
---
# Content

# Amazon access

source: hermes
session_id: local-28d62a0493360952c195567635a4c4bf83aa13e9460ea92f3cb235c5784b5890
resource: hermes://session/local-28d62a0493360952c195567635a4c4bf83aa13e9460ea92f3cb235c5784b5890

# Conversation

- **Session ID:** `local-28d62a0493360952c195567635a4c4bf83aa13e9460ea92f3cb235c5784b5890`
- **Source:** kanban
- **Model:** subq-savant-latest
- **Started:** 2026-12-19T13:16:16Z
- **Ended:** 2026-12-19T13:23:02Z
- **Messages:** 16
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_792c9df4`
- **Tokens:** 41711 in / 2083 out

---

### 👤 User — 2026-12-19T13:17:08Z

# Kanban task t_792c9df4: Amazon access

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_792c9df4

## Body
I want a skill or tool to permit you to access my Amazon account for ordering and looking up previous orders

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_8c9c784f (completed 49m ago)
Researched Amazon access paths and wrote RECOMMENDATION.md: no consumer order/checkout API exists (SP-API is seller-scoped, PA-API is dead → Creators API is catalog/affiliate only, Amazon Pay is merchant-side), so the recommendation is deterministic headed Playwright on a dedicated persistent profile with human handoff for OTP/CAPTCHA and for the final Place Order click, plus Amazon's Privacy Central "Your Orders" ZIP as the read-only history backfill. Rejected alternatives, third-party repo maintenance status, the 2026 Conditions-of-Use Agent Terms (truthful Agent/[name] UA, no CAPTCHA solving or human-mimicking), dependencies, risk ranking and POC snippets are all in the doc.
_metadata_: `{"artifacts": ["/home/davec/.hermes/kanban/attachments/t_8c9c784f/RECOMMENDATION.md"], "chosen_approach": "Playwright headed persistent profile + human-in-the-loop checkout; Privacy Central export for history backfill", "deliverable": "RECOMMENDATION.md", "legal_basis": "Amazon.com Conditions of Use: License and Access + Agent Terms (Agent/[agent name] UA, no CAPTCHA circumvention, no human-mimicking)", "rejected": ["SP-API (seller-scoped, needs Seller Central creds)", "Creators API / PA-API (catalog only, PA-API 403 since 2026-08-10)", "Amazon Pay (merchant-side checkout for other sites)", "stealth/CAPTCHA-solving automation (ToS violation)", "third-party MCPs as core (archived or demo-only ordering)"], "third_party_status_checked": "2026-12-19 via GitHub API: madebydia archived; mikeharty experimental; rigwild ordering fake; marcusquinn active (29 stars, push 2026-12-19)", "verification": "POC snippets AST-parsed OK; export normalizer executed against a synthetic Retail.OrderHistory ZIP (1 row parsed). Playwright snippet not executed (no browser/profile on this host).", "worker_session_id": "local-dcd7d1fd31e7102b2430a704ec898eadc97eb1da843753758584f77d1ff7ea90"}`

### t_9f86a4a2 (completed 44m ago)
Wrote the Amazon credential/session/safety design doc (secret inventory with all 5 named secrets, exact macOS `security` commands, one-time headed login + MFA with ephemeral-profile cleanup, sliding session refresh/invalidation rules, 18 purchasing guardrails including summary-bound confirmation tokens, spend caps, TOCTOU re-verification and idempotency, read-only lookup guarantees, hash-chained audit log, 25 failure modes) plus a working skeleton: `secrets.py` (Keychain/Secret Service backends, closed SecretName enum, KeychainSecretStore) and `session.py` (cookie-jar persistence with amazon.*-only filtering, verification deadline, invalidate). 34 tests pass offline with mocked backends and an injected subprocess runner; nothing writes secrets to disk.
_metadata_: `{"artifacts": ["/home/davec/.hermes/kanban/attachments/t_9f86a4a2/DESIGN.md", "/home/davec/.hermes/kanban/attachments/t_9f86a4a2/amazon-access-skeleton.zip"], "backend_design": {"linux_dev": "secret-tool", "macos": "security CLI (add/find/delete-generic-password, dump-keychain)", "service": "hermes-amazon"}, "changed_files": ["amazon-a

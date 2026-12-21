---
type: Fact
title: # Provision new voip.ms number and route calls to 936-442-0811

source: hermes
s
description: # Provision new voip.ms number and route calls to 936-442-0811

source: hermes
session_id: local-4b2587510e609263d8c0bd5cd190863e835fce8ccbbaad5cabcd0ed960788b0c
resource: hermes://session/local-4b258
resource: agentmemory://memory/mem_mxualvat_65e1ec1b2dc3
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes/kanban/workspaces/t_fedb3653"]
timestamp: 2026-12-19T10:47:07.490Z
source: agentmemory
strength: 7
---
# Content

# Provision new voip.ms number and route calls to 936-442-0811

source: hermes
session_id: local-4b2587510e609263d8c0bd5cd190863e835fce8ccbbaad5cabcd0ed960788b0c
resource: hermes://session/local-4b2587510e609263d8c0bd5cd190863e835fce8ccbbaad5cabcd0ed960788b0c

# Conversation

- **Session ID:** `local-4b2587510e609263d8c0bd5cd190863e835fce8ccbbaad5cabcd0ed960788b0c`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-16T20:51:38Z
- **Ended:** 2026-12-16T21:25:06Z
- **Messages:** 100
- **CWD:** `/Users/davec/.hermes/kanban/workspaces/t_fedb3653`
- **Tokens:** 141766 in / 22367 out

---

### 👤 User — 2026-12-16T20:51:50Z

# Kanban task t_fedb3653: Provision new voip.ms number and route calls to 936-442-0811

Assignee: default
Status:   running
Workspace: scratch @ /Users/davec/.hermes/kanban/workspaces/t_fedb3653

## Body
Using the securely retrieved voip.ms credentials, log into voip.ms and create/order a new phone number intended for carltoncrafted.com. Configure inbound routing so calls ring the user's cell phone at 936-442-0811. Preserve the existing business-hours behavior and do not alter or delete the parent company's existing number 726-999-1830. Record the new number and relevant configuration IDs. Acceptance criteria: the new number is active, inbound calls route to 936-442-0811, and the old number remains unchanged.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_fc8bd9e6 (completed just now)
Retrieved the voip.ms credentials from the Apple Notes note without echoing them into output and stored them at ~/.hermes/secrets/voipms.env (0600, documented in a README there) for later tasks. Audited the account read-only via the voip.ms REST API: the only DID is 726-999-1835 (not 726-999-1830 as the card says), routed to the FreePBX sub-account 581289_fpbx with a 30s ring time, busy/no-answer failover to none:581289 and unreachable failover to ring group 151044 "CarltonCells"; voip.ms holds no IVR, schedules, time conditions or announcements, so business hours/after-hours/voice copy must be reproduced in FreePBX. Produced the secret-free audit summary (attached) with the routing, SMS, sub-account and POP (Dallas 1) details; no account settings were changed.
_metadata_: `{"account": {"api_user": "d***@carltontc.com", "balance_usd": 10.7325, "did_count": 1, "pop": "Dallas 1, TX (dallas1.voip.ms, id 31)"}, "artifacts": ["/Users/davec/.hermes/kanban/attachments/t_fc8bd9e6/SUMMARY-voipms-audit.md"], "audit_summary_file": "/Users/davec/.hermes/kanban/workspaces/t_fc8bd9e6/SUMMARY-voipms-audit.md", "changes_made_to_account": "none (read-only API calls only)", "credentials": {"env_file": "~/.hermes/secrets/voipms.env", "mode": "0600 (dir 0700)", "readme": "~/.hermes/secrets/README.md", "vars": ["VOIPMS_USERNAME", "VOIPMS_PASSWORD", "VOIPMS_API_PASSWORD", "VOIPMS_API_TOKEN", "VOIPMS_DID_NUMBER", "VOIPMS_API_USERNAME", "VOIPMS_API_PASSWORD"]}, "did_audited": "726-999-1835 (San Antonio, TX)", "did_routing": {"dialtime_s": 30, "failover_busy": "none:581289", "failover_noanswer": "none:581289", "failover_unreachable": "grp:151044", "primary": "account:581289_fpbx (FreePBX trunk)", "ring_group": "151044 CarltonCells (fwd:2647043 25s, fwd:2647044 25s)"}, "number_discrepancy": "Task/Notes say 726-999-1830; the only DID on the account is 726-999-1835 - confirm before provisioning", "secrets_leak_check": "workspace scanned for every stored secret: no occurrences (only the public DID phone number, expected)", "voice_layer": {"business_hours": "not in voip.ms - lives in FreePBX", "ivr": "none", "recordings_announcements": "none", "time_conditions": "none"}, "worker_session_id": "local-0c0dd12cf3af20d5b75c48dad967580f4b6d58810366048aa447f768ecc23287"}`

## Recent work by @default
- t_fc8bd9e6 — Retrieve voip.ms credentials and audit current configuration (2026-12-16 14:51, just now): Retrieved the voip.ms credentials from the Apple Notes note without echoing them into output and stored them at ~/.hermes/secrets/voipms.env (0600, documen

---
type: Fact
title: # Prepare carltoncrafted.com announcement copy and business-hours mapping

sourc
description: # Prepare carltoncrafted.com announcement copy and business-hours mapping

source: hermes
session_id: local-2f43f541aadf406ee7b0783171da784fbb5c9972e5f4887fb9b70ff9562e61e7
resource: hermes://session/
resource: agentmemory://memory/mem_mxuaewa6_62de3d57d765
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes/kanban/workspaces/t_ba24c27b"]
timestamp: 2026-12-19T10:41:41.939Z
source: agentmemory
strength: 7
---
# Content

# Prepare carltoncrafted.com announcement copy and business-hours mapping

source: hermes
session_id: local-2f43f541aadf406ee7b0783171da784fbb5c9972e5f4887fb9b70ff9562e61e7
resource: hermes://session/local-2f43f541aadf406ee7b0783171da784fbb5c9972e5f4887fb9b70ff9562e61e7

# Conversation

- **Session ID:** `local-2f43f541aadf406ee7b0783171da784fbb5c9972e5f4887fb9b70ff9562e61e7`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-16T21:19:50Z
- **Ended:** 2026-12-16T21:44:30Z
- **Messages:** 86
- **CWD:** `/Users/davec/.hermes/kanban/workspaces/t_ba24c27b`
- **Tokens:** 85050 in / 48439 out

---

### 👤 User — 2026-12-16T21:20:02Z

# Kanban task t_ba24c27b: Prepare carltoncrafted.com announcement copy and business-hours mapping

Assignee: default
Status:   running
Workspace: scratch @ /Users/davec/.hermes/kanban/workspaces/t_ba24c27b

## Body
Using the audit from the previous task, draft the voice announcement copy so it clearly reflects carltoncrafted.com / Carlton Crafted and does not mention Carlton Tech Consulting. Map the existing business-hours schedule to the new number's configuration so hours remain identical. Do not apply live changes yet. Acceptance criteria: announcement script is ready for review, business-hours mapping matches the existing number, and no parent-company branding remains in the copy.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_fc8bd9e6 (completed 28m ago)
Retrieved the voip.ms credentials from the Apple Notes note without echoing them into output and stored them at ~/.hermes/secrets/voipms.env (0600, documented in a README there) for later tasks. Audited the account read-only via the voip.ms REST API: the only DID is 726-999-1835 (not 726-999-1830 as the card says), routed to the FreePBX sub-account 581289_fpbx with a 30s ring time, busy/no-answer failover to none:581289 and unreachable failover to ring group 151044 "CarltonCells"; voip.ms holds no IVR, schedules, time conditions or announcements, so business hours/after-hours/voice copy must be reproduced in FreePBX. Produced the secret-free audit summary (attached) with the routing, SMS, sub-account and POP (Dallas 1) details; no account settings were changed.
_metadata_: `{"account": {"api_user": "d***@carltontc.com", "balance_usd": 10.7325, "did_count": 1, "pop": "Dallas 1, TX (dallas1.voip.ms, id 31)"}, "artifacts": ["/Users/davec/.hermes/kanban/attachments/t_fc8bd9e6/SUMMARY-voipms-audit.md"], "audit_summary_file": "/Users/davec/.hermes/kanban/workspaces/t_fc8bd9e6/SUMMARY-voipms-audit.md", "changes_made_to_account": "none (read-only API calls only)", "credentials": {"env_file": "~/.hermes/secrets/voipms.env", "mode": "0600 (dir 0700)", "readme": "~/.hermes/secrets/README.md", "vars": ["VOIPMS_USERNAME", "VOIPMS_PASSWORD", "VOIPMS_API_PASSWORD", "VOIPMS_API_TOKEN", "VOIPMS_DID_NUMBER", "VOIPMS_API_USERNAME", "VOIPMS_API_PASSWORD"]}, "did_audited": "726-999-1835 (San Antonio, TX)", "did_routing": {"dialtime_s": 30, "failover_busy": "none:581289", "failover_noanswer": "none:581289", "failover_unreachable": "grp:151044", "primary": "account:581289_fpbx (FreePBX trunk)", "ring_group": "151044 CarltonCells (fwd:2647043 25s, fwd:2647044 25s)"}, "number_discrepancy": "Task/Notes say 726-999-1830; the only DID on the account is 726-999-1835 - confirm before provisioning", "secrets_leak_check": "workspace scanned for every stored secret: no occurrences (only the public DID phone number, expected)", "voice_layer": {"business_hours": "not in voip.ms - lives in FreePBX", "ivr": "none", "recordings_announcements": "none", "time_conditions": "none"}, "worker_session_id": "local-0c0dd12cf3af20d5b75c48dad967580f4b6d58810366048aa447f768ecc23287"}`

## Recent work by @default
- t_fedb3653 — Provision new voip.ms number and route calls to 936-442-0811 (2026-12-16 15:19, just now): Provisioned a new voip.ms DID 936-504-3330 (DAYTON, TX rate center - the only 936 inventory voip.ms offers near Conroe; no CONROE/PORTER numbers exist) with POP Dallas 1, 30s ring tim

---
type: Fact
title: # New Phone number for https://carltoncrafted.com

source: hermes
session_id: lo
description: # New Phone number for https://carltoncrafted.com

source: hermes
session_id: local-b456e5e97b31d9f0f39611a5498d19b75e5cce45d41462f907c40d005ac10773
resource: hermes://session/local-b456e5e97b31d9f0f3
resource: agentmemory://memory/mem_mxube8lx_ad5b972d07ea
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes/kanban/workspaces/t_0c4ea34f"]
timestamp: 2026-12-19T11:09:10.928Z
source: agentmemory
strength: 7
---
# Content

# New Phone number for https://carltoncrafted.com

source: hermes
session_id: local-b456e5e97b31d9f0f39611a5498d19b75e5cce45d41462f907c40d005ac10773
resource: hermes://session/local-b456e5e97b31d9f0f39611a5498d19b75e5cce45d41462f907c40d005ac10773

# Conversation

- **Session ID:** `local-b456e5e97b31d9f0f39611a5498d19b75e5cce45d41462f907c40d005ac10773`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-16T22:16:11Z
- **Ended:** 2026-12-16T22:32:04Z
- **Messages:** 43
- **CWD:** `/Users/davec/.hermes/kanban/workspaces/t_0c4ea34f`
- **Tokens:** 177659 in / 12317 out

---

### 👤 User — 2026-12-16T22:16:24Z

# Kanban task t_0c4ea34f: New Phone number for https://carltoncrafted.com

Assignee: default
Status:   running
Workspace: scratch @ /Users/davec/.hermes/kanban/workspaces/t_0c4ea34f

## Body
The current phone number, 726-999-1830, belongs to the parent, Carlton Tech Consulting. Need to log into voip.ms and create a new phone number for carltoncrafted.com, which also routes to my cell phone at 936-442-0811. The business hours should stay the same.  The voice announcements should reflect carltoncrafted.com.  The credentials and API key for voip.ms can be found in my Apple Notes

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_8a444d78 (completed just now)
Applied Carlton Crafted business-hours parity and announcements: new voip.ms DID 936-504-3330 now routes to the FreePBX trunk (account:581289_fpbx) into new time condition 2 (identical 09:00-18:00 mon-fri hours), new IVR cc-main and CC-branded main/info/after-hours announcements; parent number untouched. Verified with live inbound calls in hours (Carlton Crafted greeting) and simulated after-hours (closed greeting -> voicemail), plus dialplan/DB parity checks; handoff note documents settings, tests, and open portal items.
_metadata_: `{"artifacts": ["/Users/davec/.hermes/kanban/attachments/t_8a444d78/HANDOFF-carltoncrafted-phone.md", "/Users/davec/.hermes/kanban/attachments/t_8a444d78/cc-inhours.wav", "/Users/davec/.hermes/kanban/attachments/t_8a444d78/cc-afterhours-2.wav"], "branding_check": "live-call and recording transcripts: zero mentions of Tech Consulting/CTC; info and after-hours say Carlton Crafted website", "business_hours_parity": "timegroups_details rows 1 and 2 byte-identical 09:00-18:00|mon-fri|*|*; both TCs emit GotoIfTime(09:00-18:00,mon-fri,*,*); timezone NULL on both", "cell_chain": "IVR 1->ext 100->followme 100 ringallv2 25s members 100-9364420811#->cell (verified in DB, not live-rung)", "deviation": "TC 2 truegoto = ivr-2,s,1 because context is ivr-<id>, not ivr,<id>; legacy TC 1 has same latent defect (verified by calling 726-999-1835)", "freepbx_changes": {"announcements": "4=CC Main, 5=CC Info, 6=CC After Hours", "incoming": "9365043330 -> timeconditions,2,1", "ivr": "2 cc-main, menu identical to IVR 1", "recordings": "6=cc-main, 7=cc-info, 8=cc-closed", "timecondition": "2 Business Hours (Carlton Crafted)", "timegroup": "2 with identical detail row"}, "legacy_did": "726-999-1835 re-read after change: routing account:581289_fpbx, pop 31, dialtime 30, billing 1, failovers and SMS unchanged", "new_did": "9365043330", "number_discrepancy": "card body says 726-999-1830; the only legacy DID on the account and on carltoncrafted.com is 726-999-1835", "open_items": ["E911 address unset for 9365043330 (portal)", "SMS forward toggle portal-only (sms_forward_enabled=0)", "voicemail 100 greeting still says Carlton Tech Consulting (shared mailbox)", "failovers none: on new DID vs legacy none:581289/none:581289/grp:151044", "TTS recordings are placeholders for user voice"], "recordings": "TTS Samantha 170wpm 8kHz mono; main regenerated to include Dave/Alan menu; after-hours names website", "secrets_leak_check": "workspace scanned against stored voip.ms credentials: no secret values (only public DID numbers)", "tests": "live inbound in-hours call 16:06 CST (TC2 TIMEMATCHED TRUE, cc-main greeting played); live after-hours call with TC/2=false over

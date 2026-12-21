---
type: Fact
title: # Apply announcement and business hours, then verify end-to-end

source: hermes

description: # Apply announcement and business hours, then verify end-to-end

source: hermes
session_id: local-eddcbedd2cb6b56a183c57d9bed6cbd1279a6bb9d8e233ef25ced3386f18365e
resource: hermes://session/local-eddc
resource: agentmemory://memory/mem_mxubvggj_eb8832596568
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes/kanban/workspaces/t_8a444d78"]
timestamp: 2026-12-19T11:22:34.322Z
source: agentmemory
strength: 7
---
# Content

# Apply announcement and business hours, then verify end-to-end

source: hermes
session_id: local-eddcbedd2cb6b56a183c57d9bed6cbd1279a6bb9d8e233ef25ced3386f18365e
resource: hermes://session/local-eddcbedd2cb6b56a183c57d9bed6cbd1279a6bb9d8e233ef25ced3386f18365e

# Conversation

- **Session ID:** `local-eddcbedd2cb6b56a183c57d9bed6cbd1279a6bb9d8e233ef25ced3386f18365e`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-16T21:39:57Z
- **Ended:** 2026-12-16T22:20:33Z
- **Messages:** 125
- **CWD:** `/Users/davec/.hermes/kanban/workspaces/t_8a444d78`
- **Tokens:** 254396 in / 52938 out

---

### 👤 User — 2026-12-16T21:40:08Z

# Kanban task t_8a444d78: Apply announcement and business hours, then verify end-to-end

Assignee: default
Status:   running
Workspace: scratch @ /Users/davec/.hermes/kanban/workspaces/t_8a444d78

## Body
Apply the prepared announcement copy and business-hours mapping to the newly provisioned voip.ms number. Verify: inbound test calls reach 936-442-0811 during business hours; after-hours behavior matches the existing 726-999-1830 configuration; the announcement references carltoncrafted.com and not Carlton Tech Consulting. Document the final number, settings changed, and test results without exposing credentials. Acceptance criteria: end-to-end routing and announcements are correct, business hours match the original setup, and a concise handoff note is produced.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_ba24c27b (completed just now)
Drafted the Carlton Crafted voice copy (main IVR greeting, press-3 hours/website info, after-hours, mailbox 100) with no Carlton Tech Consulting or CTC branding, transcribed the existing PBX recordings for comparison, and mapped business hours: the legacy number's schedule is Mon-Fri 09:00-18:00 America/Chicago in FreePBX (time group 1, time condition 1 -> IVR 1 open / after-hours announcement closed). Recommended a separate time group/condition with a byte-identical detail row for the new DID 936-504-3330 so hours match exactly while the parent number keeps its recordings. Nothing was applied to FreePBX or voip.ms; TTS drafts (8 kHz WAV) accompany the scripts for review.
_metadata_: `{"announcements": {"durations_s": {"closed": 11.8, "info": 12.0, "main": 9.6, "vm100": 5.6}, "existing_transcribed": ["CTC main greeting", "CTC info hours/location", "CTC after hours", "CTC vm100"], "proposed_rebranded": ["Carlton Crafted main greeting", "Carlton Crafted info hours/website", "Carlton Crafted after hours", "Carlton Crafted vm100"], "tts_drafts": "Samantha 170wpm, 8kHz mono PCM, band-limited 200-3400Hz"}, "artifacts": ["/Users/davec/.hermes/kanban/attachments/t_ba24c27b/ANNOUNCEMENT-AND-HOURS-PLAN.md", "/Users/davec/.hermes/kanban/attachments/t_ba24c27b/cc-announcement-and-hours-plan.json", "/Users/davec/.hermes/kanban/attachments/t_ba24c27b/draft-main.wav", "/Users/davec/.hermes/kanban/attachments/t_ba24c27b/draft-info.wav", "/Users/davec/.hermes/kanban/attachments/t_ba24c27b/draft-closed.wav", "/Users/davec/.hermes/kanban/attachments/t_ba24c27b/draft-vm100.wav"], "branding_check": "proposed copy grepped for 'tech consulting|ctc|carltontc.com': zero hits", "changes_made": "none - read-only audit of FreePBX 17.0.35 (192.168.88.230) and voip.ms; no config written", "existing_hours": {"detail": "09:00-18:00|mon-fri|*|*", "false_dest": "app-announcement-3,s,1", "time_condition_id": 1, "time_group": "Business Hours M-F 9-6", "time_group_id": 1, "timezone": "America/Chicago (US/Central)", "true_dest": "ivr,1,1"}, "mapping_decision": "option B - separate time group/condition for Carlton Crafted with identical detail row; sharing TC 1 would rebrand the parent DID's greetings", "new_did": "9365043330", "new_did_current_routing": "fwd:2647043 (cell), 24/7", "new_did_target_routing": "timeconditions,<new cc tc>,1", "open_items": ["final recordings not produced (user voice preferred)", "E911 address unset for 9365043330", "SMS forward toggle is portal-only", "PBX is still administra

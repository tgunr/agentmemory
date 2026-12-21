---
type: Fact
title: # Fix dead inbound route for 7269991835 (TC1 points at nonexistent 'ivr' context
description: # Fix dead inbound route for 7269991835 (TC1 points at nonexistent 'ivr' context)

source: hermes
session_id: local-a07a02cacd1645821b23ef5222d322dd5522bf7a8bb7ffefbe7579872282d836
resource: hermes://
resource: agentmemory://memory/mem_mxub8jcv_9dedbf9c188e
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_c0664614"]
timestamp: 2026-12-19T11:04:44.980Z
source: agentmemory
strength: 7
---
# Content

# Fix dead inbound route for 7269991835 (TC1 points at nonexistent 'ivr' context)

source: hermes
session_id: local-a07a02cacd1645821b23ef5222d322dd5522bf7a8bb7ffefbe7579872282d836
resource: hermes://session/local-a07a02cacd1645821b23ef5222d322dd5522bf7a8bb7ffefbe7579872282d836

# Conversation

- **Session ID:** `local-a07a02cacd1645821b23ef5222d322dd5522bf7a8bb7ffefbe7579872282d836`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-19T00:40:55Z
- **Ended:** 2026-12-19T00:57:03Z
- **Messages:** 95
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_c0664614`
- **Tokens:** 83543 in / 28985 out

---

### 👤 User — 2026-12-19T00:41:34Z

# Kanban task t_c0664614: Fix dead inbound route for 7269991835 (TC1 points at nonexistent 'ivr' context)

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_c0664614

## Body
Verification t_9ed4c11f found that inbound calls to the old CTC line **7269991835 are dropped with no audio**.

Evidence (PBX voip.carltontc.com, Asterisk 22 / FreePBX 17):
- DID 7269991835 → time condition 1 ("Business Hours") → true branch `Goto(ivr,1,1)`.
- There is no `ivr` context in the dialplan (`asterisk -rx "dialplan show ivr"` → "There is no existence of 'ivr' context").
- Log on a synthetic call: `WARNING pbx.c: Channel 'Local/7269991835@from-pstn-…;2' sent to invalid extension but no invalid handler: context,exten,priority=ivr,1,1` → the call ends in crm-hangup, caller hears silence.

Fix: in FreePBX, set time condition 1's true destination to IVR 1 (`ivr-1`) the way time condition 2 points at `ivr-2` (or point the DID somewhere intended if the old line is being retired). Then verify with a synthetic call: originate `Local/7269991835@from-pstn` and confirm the ctc-main menu plays.

Note: the after-hours branch of TC1 (app-announcement-3 → ctc-closed → vmu100) already works and says "Carlton Crafted".

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_9ed4c11f (completed 1h ago)
Website PASS: 120 crawled URLs plus desktop DOM and 390px mobile view show zero old numbers; the only tel: link is contact.php -> tel:9365043330. Phone system mostly PASS: real synthetic calls with DTMF, recorded and transcribed, prove both IVRs, every key path, invalid/timeout handling and both after-hours greetings say "Carlton Crafted"; but the old line 7269991835 is dead (time condition 1 points at a nonexistent 'ivr' context, caller hears silence). Filed follow-ups t_c0664614 (dead route) and t_f621ea90 (outbound CID still 7269991835). Real handset/PSTN calls and the Teams console were not testable from this machine.
_metadata_: `{"artifacts": ["/home/davec/.hermes/kanban/attachments/t_9ed4c11f/VERIFICATION.md"], "followups": ["t_c0664614: fix dead 7269991835 inbound route", "t_f621ea90: outbound CID still 7269991835 on voipms trunk/outbound route + leftover CARLTON TC test context"], "method": "fresh browser-use session (desktop DOM + 390px iframe mobile view), full-site crawl script, PBX AMI synthetic calls with DTMF + MixMonitor recording, faster-whisper transcription of installed prompts and captured audio", "not_testable": ["real handset/PSTN call to 936-504-3330 (trunk registered, PBX side exercised)", "Microsoft Teams Phone admin console - no tenant credentials", "Google Business Profile listing still shows (726) 999-1835 - outside site and phone system"], "phone_fail": "DID 7269991835 -> time condition 1 -> Goto(ivr,1,1) but no 'ivr' context exists: caller hears silence (pbx.c WARNING invalid extension, no invalid handler)", "phone_pass": "DID 9365043330 -> TC2 -> ivr-2; ivr-2 keys 0/1/2/3 + invalid + timeout; ivr-1 keys 0/1/3 + timeout; after-hours announcements 6 and 3 - all captured caller-side audio re-transcribed and every prompt says Carlton Crafted; all 10 installed greeting files say Carlton Crafted; only IVRs are 1 and 2 and every key target exists", "website_pass": "120 crawled URLs + 7 pages in fresh browser desktop DOM + 390px mobile view: zero old numbers (7269991835 / 936442081

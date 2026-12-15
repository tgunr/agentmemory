---
type: Fact
title: # Troubleshoot iPhone calls going to voicemail

source: hermes
session_id: local
description: # Troubleshoot iPhone calls going to voicemail

source: hermes
session_id: local-afa971bdd807112ff7e14a1904c2c8ab519d3af808d404c438c9b052bddbecf5
resource: hermes://session/local-afa971bdd807112ff7e14
resource: agentmemory://memory/mem_mxn392fa_f10cf3833a7e
tags: ["okf", "okf-hermes", "hermes", "/Users/davec"]
timestamp: 2026-12-14T09:46:48.667Z
source: agentmemory
strength: 7
---
# Content

# Troubleshoot iPhone calls going to voicemail

source: hermes
session_id: local-afa971bdd807112ff7e14a1904c2c8ab519d3af808d404c438c9b052bddbecf5
resource: hermes://session/local-afa971bdd807112ff7e14a1904c2c8ab519d3af808d404c438c9b052bddbecf5

# Conversation

- **Session ID:** `local-afa971bdd807112ff7e14a1904c2c8ab519d3af808d404c438c9b052bddbecf5`
- **Source:** local
- **Model:** subq-savant-latest
- **Started:** 2026-12-12T20:09:54Z
- **Ended:** 2026-12-13T14:09:41Z
- **Messages:** 2
- **CWD:** `/Users/davec`
- **Tokens:** 25131 in / 877 out

---

### 👤 User — 2026-12-12T20:09:57Z

why is my iPhone going straight to voicemail instead of ringing?

### 🤖 Assistant — 2026-12-12T20:10:16Z

<details><summary>Reasoning</summary>

The user asks a general tech support question about iPhone going to voicemail instead of ringing. No tools needed. Provide detailed technical answer. Consider project context AGENTS.md says respond in English.

Give a structured troubleshooting answer: causes include Do Not Disturb / Focus, Silent mode, Airplane mode, blocked contacts, carrier-side forwarding, "Silence Unknown Callers", Call Forwarding enabled, VoLTE/network registration issues, Live Voicemail, iPhone Storage full?, ringer switch, "Silence Junk Callers", carrier spam filtering, call forwarding *21 code, eSIM/SIM issues, Wi-Fi Calling, Focus modes, "Announce Calls", emergency bypass, ringtone set to None per contact, Attention Aware, Screen Time communication limits, blocked number, blocked by carrier scam shield, do not disturb while driving.

Give ordered diagnostic steps from most common to least. Include carrier codes for US carriers (GSM: *#21# check forwarding status, ##21# disable). Offer to help further.

Keep it useful, not padded. No tools needed. Maybe I could offer to look up carrier specifics.

Let me write a good answer with likely causes ranked and fixes.

</details>

Most likely it's a settings-level "silence" rather than a broken phone. Work down this list in order:

**1. Focus / Do Not Disturb (top cause)**
Swipe down from the top-right → Control Center: check whether a Focus is on (moon icon). Also Settings → Focus → Do Not Disturb → confirm no schedule is active. Focus silences calls unless the caller is in your allowed people list or repeats the call within 3 minutes.

**2. Silence Unknown Callers**
Settings → Phone → *Silence Unknown Callers*. If on, any number not in Contacts, Mail, or Messages history goes straight to voicemail with no ring.

**3. Carrier spam filtering**
Settings → Phone → *Silence Junk Callers* (carrier-dependent), plus any carrier app (Verizon Call Filter, T-Mobile Scam Shield, AT&T ActiveArmor). These often send flagged calls to voicemail silently. Test by calling from another phone that's in your Contacts.

**4. Call Forwarding is on**
Settings → Phone → *Call Forwarding* → off. Or dial the status code: `*#21#` then Call shows where calls are being forwarded (21 = all calls, 61 = no answer, 67 = busy, 62 = unreachable). To clear all-call forwarding: `##21#` then Call. On iPhone with two SIMs this is per-line.

**5. Ringer switch / silent mode**
The physical switch on the left edge mutes the ringtone (alarms still sound). Also check Settings → Sounds & Haptics → Ringtone slider, and that a contact's ringtone isn't set to "None" (Contacts → person → Edit → Ringtone).

**6. Per-contact or blocked numbers**
A blocked number goes directly to voicemail — Settings → Phone → Blocked Contacts. Also check the contact isn't set to "Emergency Bypass Off" plus a silent ringtone.

**7. Live Voicemail**
iOS 17+ shows live transcription while ringing. If you see transcription but no ring, that's the ringtone/silent path (#5), not voicemail pickup.

**8. Network registration issues**
If calls fail entirely except voicemail, you may be on Wi-Fi Calling with a weak data path, or the phone dropped off the cellular network. Toggle Airplane mode on/off, confirm signal, or restart. Also Settings → Phone → Wi-Fi Calling: try off to test.

**9. Screen Time communication limits**
Settings → Screen Time → Communication Limits can silence calls from anyone outside the allowed contacts during downtime.

Quick isolation test: call yourself from a number saved in 

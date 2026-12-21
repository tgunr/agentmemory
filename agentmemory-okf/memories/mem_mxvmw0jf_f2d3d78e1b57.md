---
type: Fact
title: # Reseach accessory for Newe Macbook Pro

source: hermes
session_id: local-087fa
description: # Reseach accessory for Newe Macbook Pro

source: hermes
session_id: local-087fac769c6a64e4aedf5e16f0875f9735d1b7b75fba45353145cff0fe2d8aad
resource: hermes://session/local-087fac769c6a64e4aedf5e16f08
resource: agentmemory://memory/mem_mxvmw0jf_f2d3d78e1b57
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_b686a659"]
timestamp: 2026-12-20T09:18:41.346Z
source: agentmemory
strength: 7
---
# Content

# Reseach accessory for Newe Macbook Pro

source: hermes
session_id: local-087fac769c6a64e4aedf5e16f0875f9735d1b7b75fba45353145cff0fe2d8aad
resource: hermes://session/local-087fac769c6a64e4aedf5e16f0875f9735d1b7b75fba45353145cff0fe2d8aad

# Conversation

- **Session ID:** `local-087fac769c6a64e4aedf5e16f0875f9735d1b7b75fba45353145cff0fe2d8aad`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-19T12:28:27Z
- **Ended:** 2026-12-19T12:35:14Z
- **Messages:** 9
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_b686a659`
- **Tokens:** 41908 in / 1444 out

---

### 👤 User — 2026-12-19T12:29:28Z

# Kanban task t_b686a659: Reseach accessory for Newe Macbook Pro

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_b686a659

## Body
Look up in the sessions for the reference to the new MacBook Pro for its specifications and features. I'm going to need, at minimum, a 10-gigabit Ethernet link and external USB ports and possibly HDMI or DisplayPort for my Innicon monitor if it does not accept USB-C.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_056e2400 (completed 5m ago)
Identified the machine from session history as the 16-inch MacBook Pro with M5 Pro (2026, 24GB/2TB, Space Black, nano-texture; session local-041f87…, corroborated by the 16-inch order in mail triage) and produced a port/display fact sheet: 3× Thunderbolt 5 (DP 2.1 speeds, up to 120Gb/s), HDMI (8K60/4K240), MagSafe 3, SDXC, headphone jack, no Ethernet/USB-A; up to 3 external displays with M5 Pro (all from a single TB port); 140W adapter, 94W minimum, fast charge at 140W+. No session reference exists for the "Innicon" monitor (likely INNOCN), so its exact model number is still needed to choose HDMI vs DisplayPort vs USB-C.
_metadata_: `{"artifacts": ["/home/davec/.hermes/kanban/attachments/t_056e2400/macbook-pro-port-factsheet.md"], "assumptions": ["'Innicon' monitor has no session reference; brand is likely INNOCN and exact model number is unknown", "HDMI version string not quoted by Apple in retrieved sections; 8K60/4K240 implies HDMI 2.1-class", "'6-inch' in the session message is a typo for 16-inch"], "charging": ["140W USB-C adapter + USB-C to MagSafe 3 cable included", "charges via MagSafe 3 or USB-C PD", "16-inch M5 Pro: 94W minimum recommended, fast charge at 140W+", "100Wh battery, up to 24h video streaming"], "display_limits": ["up to 3 external displays (M5 Pro) over any mix of TB and HDMI", "3 displays up to 6K60 or 4K144 (PROLED pages: 4K165)", "or 1 display up to 8K60/5K120/4K240 + a 2nd up to 5K120/4K200", "up to 3 external displays from a single Thunderbolt port", "TB5 USB-C ports carry native DisplayPort 2.1", "built-in display simultaneously at native resolution"], "factsheet_file": "/home/davec/.hermes/kanban/workspaces/t_056e2400/macbook-pro-port-factsheet.md", "model": "MacBook Pro 16-inch (2026), Apple M5 Pro, 24GB, 2TB, Space Black, nano-texture, 18-core CPU / 20-core GPU / 16-core NE", "model_source": "session local-041f87916285a14ac14d8deaadf652f5b65e71074a6b8b2c7f4f8ea252b2d261 (Dec 17 2026) + mail-triage order W1657508753 (16-inch MacBook Pro)", "ports": ["3x Thunderbolt 5 (USB-C): charging, DisplayPort, TB5/USB4 up to 120Gb/s", "1x HDMI (8K60 / 4K240 capable, multichannel audio)", "1x MagSafe 3", "1x SDXC", "1x 3.5mm headphone", "Wi-Fi 7 + Bluetooth 6; no Ethernet, no USB-A"], "worker_session_id": "local-68965a40e94fda081df73366856348ebf067ca72d4110c80764ac90a072ea0b6"}`

### t_307545a4 (completed 5m ago)
Researched 10GbE docks and modular 10GbE+hub combos for a MacBook Pro with an HDMI/DP-only Innicon monitor, writing a full comparison document. Five viable options with a must-have checklist: Sonnet Echo 21 TB5 SuperDock ($499.99, native HDMI+DP+10GbE+9 USB+140W), CalDigit TS5 Plus ($499.99, DP 2.1 only, needs active DP→HDMI), iVANKY FusionDock Ultra ($649.99, TB5-only), OWC Thunderbolt Pro Dock ($379.99, TB3/85W), and modular Sonnet Solo10G ($199.99 AQC-107S) + US

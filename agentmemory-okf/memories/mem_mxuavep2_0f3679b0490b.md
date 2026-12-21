---
type: Fact
title: # Inventory and back up Hermes state on the mini

source: hermes
session_id: loc
description: # Inventory and back up Hermes state on the mini

source: hermes
session_id: local-748d6efea767fb4a6ba5a747e3b6701a46832ef8923bdd76edae73be770357d7
resource: hermes://session/local-748d6efea767fb4a6ba
resource: agentmemory://memory/mem_mxuavep2_0f3679b0490b
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes/kanban/workspaces/t_d33a3091"]
timestamp: 2026-12-19T10:54:32.490Z
source: agentmemory
strength: 7
---
# Content

# Inventory and back up Hermes state on the mini

source: hermes
session_id: local-748d6efea767fb4a6ba5a747e3b6701a46832ef8923bdd76edae73be770357d7
resource: hermes://session/local-748d6efea767fb4a6ba5a747e3b6701a46832ef8923bdd76edae73be770357d7

# Conversation

- **Session ID:** `local-748d6efea767fb4a6ba5a747e3b6701a46832ef8923bdd76edae73be770357d7`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-18T11:26:52Z
- **Ended:** 2026-12-18T18:28:35Z
- **Messages:** 28
- **CWD:** `/Users/davec/.hermes/kanban/workspaces/t_d33a3091`
- **Tokens:** 61103 in / 14748 out

---

### 👤 User — 2026-12-18T11:27:05Z

# Kanban task t_d33a3091: Inventory and back up Hermes state on the mini

Assignee: default
Status:   running
Workspace: scratch @ /Users/davec/.hermes/kanban/workspaces/t_d33a3091

## Body
On the source Mac mini, locate the active Hermes installation and every piece of persistent state: session store/database, user data, configuration, credentials/secrets, webapp assets, and any scheduled jobs. Record versions, service definitions, environment variables, and data paths. Create a consistent, encrypted backup (stop or quiesce writers if needed) and verify it can be listed or restored to a scratch location. Do not modify or delete source data. Acceptance: an inventory manifest, a verified backup archive, and a short restore note are produced.

## Recent work by @default
- t_0c4ea34f — New Phone number for https://carltoncrafted.com (2026-12-16 16:26, 1d ago): New Carlton Crafted number 936-504-3330 is live: voip.ms DID routed through the FreePBX trunk into its own time condition (Mon-Fri 09:00-18:00, identical to the parent's) with Carlton Crafted IVR/anno
- t_8a444d78 — Apply announcement and business hours, then verify end-to-end (2026-12-16 16:15, 1d ago): Applied Carlton Crafted business-hours parity and announcements: new voip.ms DID 936-504-3330 now routes to the FreePBX trunk (account:581289_fpbx) into new time condition 2 (identical 09:00-18:00 mon
- t_ba24c27b — Prepare carltoncrafted.com announcement copy and business-hours mapping (2026-12-16 15:39, 1d ago): Drafted the Carlton Crafted voice copy (main IVR greeting, press-3 hours/website info, after-hours, mailbox 100) with no Carlton Tech Consulting or CTC branding, transcribed the existing PBX recording
- t_fedb3653 — Provision new voip.ms number and route calls to 936-442-0811 (2026-12-16 15:19, 1d ago): Provisioned a new voip.ms DID 936-504-3330 (DAYTON, TX rate center - the only 936 inventory voip.ms offers near Conroe; no CONROE/PORTER numbers exist) with POP Dallas 1, 30s ring time and per-minute 
- t_fc8bd9e6 — Retrieve voip.ms credentials and audit current configuration (2026-12-16 14:51, 1d ago): Retrieved the voip.ms credentials from the Apple Notes note without echoing them into output and stored them at ~/.hermes/secrets/voipms.env (0600, documented in a README there) for later tasks. Audit


work kanban task t_d33a3091

### 🤖 Assistant — 2026-12-18T11:27:16Z

<details><summary>Reasoning</summary>

rt1.prd1.lz0z1O8+3lGVx6oqC2Jnrp8ZL0jUiGCnkc0XhhQg3RFFT8AkzD+APTA9oRe/Z2Yb8g9TB8YYvAybmdOEuGhPL8MmZTaOt1pIpXxFRUMZ2XP+9qmTzL4H+DMEhFt9FIRG0K0CGwkKEZO8EqcUNfi4FgssPIsbzqlvfhh/qrd3bo1e0fEsGUWSEBZSPtZNVus63f5rTQ5ne+XtqYGKspaY4INrGNTgsNCibiYSbQCtIbdzo+o/R9/PKP982Zyf2xfjxbM9SPqgwmrQhxgzopuFcA24Rh+AB4dUP14NAn070cXb1G9zBI9IOk4M1kuDqJg4AYAiNidGf/plpW81m4f/ZLx3p/a63EuWSQN/Q05w3oh8yzxlAzWlc5cBWIEk+MGvC3QGkK4c5MrodfJY47wyGhar2DdklR9HVhX9sX5U+FEDE1mWvQIpcWFyq4jMsCFxOonZiDvKW7MOy2czHsxuoNuPrRJck9n52HgJfoAxx2CZr/dNVle6qTo/91spXz8XGp6SpfMuOIvVPnOxd4di+ePjwR4EptI9zVOvmL39esJDWVrC2VUH9x9Er8mavugOnR6rcPh7pkm611Bi8JrWJuYktozOU+jwJcf243+6VLOc3H9MhpZX45zqHS5l1dZPAdVwfbC67dGcfivSxPtV4zpXyr0yo3+dAvA/qrFff1D+l6ggs4xzmfDaxWgypJOxFq5vHFyPLXSRTe4DG+ANZKebU2fc76UALtKiT8DcVgkx6p913603U8lYjG1N7IB+F/NgEikQCgfxW0bRqsuJaWFIal1yKpcfPeUi+3Db5UuGqc43FWgdypITEqLC8NP9UDIJob0PVoqyC8ZSLW51gyYkR92AO71O7LPDXlkKPpUqngC7I6QOTITuJ9qNRXfCPKdrTPDKpmcgF6x9/+jhE+EqKehQKQiTmgF5hSsAwUKNw1Q3gZ4IJFLU3mKeGca6olwsZYK3UcbCjB+mHvsbc/aaq0ZovckO8oS3FiVvdCIMvWG5RcgvPzTJqJfej9ktb/V0Fg+3TOB6wLwbQtb6pnM2T9NDulE0w+9M8xQxk5a44sE7KS1Vi0fQCW7L/ZG6LpHemnTV9FlMtdHKPpiumm+Y2wrbcSOnp4FM8PczzPC3JmPTGjTSXl3brAWv+t2OUem9vmszX+fAmH6xgdH2a/akr/qN

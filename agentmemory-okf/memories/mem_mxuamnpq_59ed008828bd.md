---
type: Fact
title: # Update business phone number to 726-999-1835

source: hermes
session_id: local
description: # Update business phone number to 726-999-1835

source: hermes
session_id: local-4ff270ef626116d682317a886f2102299aeccae596be915dab960aef1fa277d8
resource: hermes://session/local-4ff270ef626116d682317
resource: agentmemory://memory/mem_mxuamnpq_59ed008828bd
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes/kanban/workspaces/t_3b21bb55"]
timestamp: 2026-12-19T10:47:43.577Z
source: agentmemory
strength: 7
---
# Content

# Update business phone number to 726-999-1835

source: hermes
session_id: local-4ff270ef626116d682317a886f2102299aeccae596be915dab960aef1fa277d8
resource: hermes://session/local-4ff270ef626116d682317a886f2102299aeccae596be915dab960aef1fa277d8

# Conversation

- **Session ID:** `local-4ff270ef626116d682317a886f2102299aeccae596be915dab960aef1fa277d8`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-16T14:07:56Z
- **Ended:** 2026-12-16T14:22:57Z
- **Messages:** 35
- **CWD:** `/Users/davec/.hermes/kanban/workspaces/t_3b21bb55`
- **Tokens:** 83592 in / 17561 out

---

### 👤 User — 2026-12-16T14:08:08Z

# Kanban task t_3b21bb55: Update business phone number to 726-999-1835

Assignee: default
Status:   running
Workspace: scratch @ /Users/davec/.hermes/kanban/workspaces/t_3b21bb55

## Body
Goal: change the business phone number displayed on the website to 726-999-1835.

Approach:
1. Search the site source (templates, components, footer, header, contact page, about page, metadata/SEO tags, structured data such as schema.org LocalBusiness JSON-LD, and any config/env constants) for the current phone number in all its forms: plain text, formatted variants (e.g. (726) 999-1835, 726.999.1835, +1-726-999-1835), and tel: links.
2. Replace every occurrence with 726-999-1835, using the site's existing display formatting convention and href="tel:7269991835" (or the existing tel: format) for links.
3. Do not touch unrelated numbers (fax, addresses, ZIP codes, analytics IDs).

Acceptance criteria:
- No occurrence of the old number remains in the codebase (grep confirms).
- The new number renders correctly on every page that shows contact info, and the tel: link dials 7269991835.
- Build/lint passes and the change is summarized with the list of files touched.

If the repository is not accessible, report exactly what was searched and what is needed to complete the change.

## Recent work by @default
- t_b6ff34c6 — Fix item display selection (2026-12-15 16:01, 16h ago): Admin-only selection boxes on every cat-card are implemented, wired into the admin actions popup, and regression-tested. Independently re-verified at the root: admin/cat-selection.js (10570 B) and act
- t_ec5b12ff — Add regression tests for admin selection and action (2026-12-15 16:00, 16h ago): Added regression coverage for the admin cat-card selection and its actions-popup integration. The project had no JS test framework, so the smallest maintainable setup is Node's built-in test runner + 
- t_52487828 — Wire selected cat-card IDs into the admin action (2026-12-15 15:11, 16h ago): Wired the cat-card selection store into the admin actions popup (admin/actions-popup.js): CcAdminCatSelection is now a selection source alongside the designs store (first non-empty store wins), the po
- t_4e3d8e60 — Add admin-only selection checkboxes to cat-card items (2026-12-15 14:51, 17h ago): In admin mode every cat-card in the /designs/ cat-grid now gets exactly one selection checkbox (accessible label "Select <category>", stable category-name id) backed by a new selection store, window.C
- t_54e12e73 — Enable sending of mail from agents and tasks (2026-12-15 11:03, 21h ago): Verified mail sending end-to-end and re-checked it live rather than trusting child handoffs. PVE.local: `ssh root@10.1.2.1 'printf "To: admin@carltontc.com..." | /usr/sbin/sendmail -t'` exited 0, Post

## Comment thread
comment from worker `auto-decomposer` at 2026-12-16 08:07, just now:
Specified — updated title, body and promoted to todo.


work kanban task t_3b21bb55

### 🤖 Assistant — 2026-12-16T14:08:15Z

**Tool call: kanban_show**

```json
{}
```

**Tool call: skill_view**

```json
{
  "name": "carltoncrafted-website"
}
```

### 🤖 Assistant — 2026-12-16T14:08:35Z

**Tool call: terminal**

```json
{
  "command": "ls -ld /Volumes/alpha /Volumes/alpha/sites/cc 2>&1 | head -5; echo \"--- ssh probe ---\"; ssh -o BatchMode=yes -o ConnectTimeout=8 root@10.1.2.1 'ls -ld /alpha/sites/cc && echo SSH_OK' 2>&1 | head -5",
  "timeout": 60
}
```

### 🤖 Assistant — 2026-12-16T14:08:48Z

**Tool call: terminal**

```json
{
  "command": "ssh -o BatchMode=yes root@10.1.2.1 'cd /alpha/sites/cc && grep -rInE \"\\(?[0-9]{3}\\)?[ .-][0-9]{3}[ .-][

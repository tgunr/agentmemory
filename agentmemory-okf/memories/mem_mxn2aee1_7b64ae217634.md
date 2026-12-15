---
type: Fact
title: # Onefinity Redline Controller Release Notes

source: hermes
session_id: 2026062
description: # Onefinity Redline Controller Release Notes

source: hermes
session_id: 20260625_080937_a64397
resource: hermes://session/20260625_080937_a64397

# Conversation

- **Session ID:** `20260625_080937_a6
resource: agentmemory://memory/mem_mxn2aee1_7b64ae217634
tags: ["okf", "okf-hermes", "hermes", "/Volumes/davec"]
timestamp: 2026-12-14T09:28:15.669Z
source: agentmemory
strength: 7
---
# Content

# Onefinity Redline Controller Release Notes

source: hermes
session_id: 20260625_080937_a64397
resource: hermes://session/20260625_080937_a64397

# Conversation

- **Session ID:** `20260625_080937_a64397`
- **Source:** tui
- **Model:** kilo-auto/balanced
- **Started:** 2026-06-25T13:09:40Z
- **Ended:** 2026-06-26T10:09:46Z
- **Messages:** 57
- **CWD:** `/Volumes/davec`
- **Tokens:** 168 in / 5932 out
- **Est. cost:** $0.0852

---

### 👤 User — 2026-06-25T13:09:40Z

What are the release notes for OneFinity Redline controller version 1.5.14?

### 🤖 Assistant — 2026-06-25T13:13:36Z

<details><summary>Reasoning</summary>

The user is asking about release notes for the Onefinity Redline controller version 1.5.14. Let me search for this information. I should check the Onefinity forums or website for release notes. Let me also load relevant skills first to see if there's anything useful.

Actually, looking at my available skills, none of them are specifically about Redline controller firmware release notes. The CNC skills are about materials, safety, tooling, feeds/speeds, gcode, and Vectric Aspire. None cover firmware release notes specifically.

Let me search the web for this information.


</details>

**Tool call: web_search**

```json
{
  "query": "Onefinity Redline controller firmware version 1.5.14 release notes",
  "limit": 10
}
```

**Tool call: web_search**

```json
{
  "query": "Onefinity CNC Redline 1.5.14 update changelog site:onefinitycnc.com OR site:forum.onefinitycnc.com",
  "limit": 10
}
```

### 🤖 Assistant — 2026-06-25T13:13:36Z

<details><summary>Reasoning</summary>

The search returned a result about someone having trouble with version 1.5.14, but it's a forum post about a boot issue after upgrade. Let me read the forum post to see what information is available about 1.5.14. I should also check the official Onefinity CNC post about firmware updates.

I notice the search results show versions like 1.4.9, 1.4.18 as the latest firmware. Version 1.5.14 appears in a forum post about a boot issue. Let me extract content from these pages to get more information.

</details>

**Tool call: web_extract**

```json
{
  "urls": [
    "https://forum.onefinitycnc.com/t/redline-controller-wont-boot-up-after-upgrade-to-1-5-14-solved-reflash-sd-card/39170",
    "https://www.onefinitycnc.com/post/realtime-redline-controller-firmware-1-4-18",
    "https://forum.onefinitycnc.com/c/firmware-redline-cnc/187"
  ]
}
```

### 🤖 Assistant — 2026-06-25T13:13:36Z

<details><summary>Reasoning</summary>

The web extract failed because we don't have firecrawl set up. Let me try using the browser tool to navigate to those pages.

</details>

**Tool call: browser_navigate**

```json
{
  "url": "https://forum.onefinitycnc.com/t/redline-controller-wont-boot-up-after-upgrade-to-1-5-14-solved-reflash-sd-card/39170"
}
```

### 🤖 Assistant — 2026-06-25T13:13:36Z

<details><summary>Reasoning</summary>

I can see there's a forum post about 1.5.14, but it's about a boot issue, not the release notes. I need to find the actual release notes for version 1.5.14. Let me look at the firmware category page to find the official release notes. Let me also check if there's a specific release notes page for 1.5.14.

</details>

**Tool call: browser_navigate**

```json
{
  "url": "https://forum.onefinitycnc.com/c/firmware-redline-cnc/187"
}
```

### 🤖 Assistant — 2026-06-25T13:13:36Z

<details><summary>Reasoning</summary>

I can see the firmware category page. It shows version 1.4.18 as the latest, with 1.4.9 as outdated. I don't see a 1.5.14 listed here. Let me scroll down to see if there are more topics, or let me search specifically for 1.5.14 on the forum. It's possible that 1.5.14 is a newer version that I haven't found yet. Let me scroll down to see if there are more topics listed.

</details>

**Tool call: browser_scroll**

```json
{
  "direction": "down"
}
```

### 🤖 Assistant — 2026-06-25T13:13:36Z

<details><summary>Reasoning</summary>

Let me take a snapshot to see what's below the fold.


</details>

**Tool call: browser_snapshot**

```json
{
  "full": true
}
```

### 🤖 Assistant — 2026-06-25T13:13:

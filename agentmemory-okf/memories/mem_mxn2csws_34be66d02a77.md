---
type: Fact
title: # Onefinity Foreman ATC Compatible Dust Boot

source: hermes
session_id: 2026071
description: # Onefinity Foreman ATC Compatible Dust Boot

source: hermes
session_id: 20260717_081157_98ef27
resource: hermes://session/20260717_081157_98ef27

# Conversation

- **Session ID:** `20260717_081157_98
resource: agentmemory://memory/mem_mxn2csws_34be66d02a77
tags: ["okf", "okf-hermes", "hermes", "/Volumes/projects/CNC"]
timestamp: 2026-12-14T09:31:58.551Z
source: agentmemory
strength: 7
---
# Content

# Onefinity Foreman ATC Compatible Dust Boot

source: hermes
session_id: 20260717_081157_98ef27
resource: hermes://session/20260717_081157_98ef27

# Conversation

- **Session ID:** `20260717_081157_98ef27`
- **Source:** tui
- **Model:** kilo-auto/balanced
- **Started:** 2026-07-17T13:11:58Z
- **Ended:** 2026-07-17T14:18:26Z
- **Messages:** 38
- **CWD:** `/Volumes/projects/CNC`
- **Tokens:** 84 in / 5458 out
- **Est. cost:** $0.0514

---

### 👤 User — 2026-07-17T13:11:59Z

I need to locate or build a dust boot for my Onefinity Foreman with an 80mm spindle that is compatible with the automatic tool changer.

### 🤖 Assistant — 2026-07-17T13:12:08Z

<details><summary>Reasoning</summary>

The user needs a dust boot for their Onefinity Foreman CNC with an 80mm spindle that's compatible with the automatic tool changer (ATC). Let me think about what I know and what I should do:

1. I should load the relevant skills - the CNC-related ones might help, but looking at the available skills, I see `vectric-cam` which is about CAM software, not hardware. The `hermes-agent` skill isn't relevant here. None of the skills seem directly relevant to dust boot design/sourcing.

2. I should search the web for existing solutions - Onefinity Foreman dust boots for 80mm spindle with ATC compatibility.

3. I should also check if there are any past sessions about this topic.

Let me search the web and check sessions in parallel.

</details>

**Tool call: web_search**

```json
{
  "query": "Onefinity Foreman dust boot 80mm spindle automatic tool changer ATC compatible",
  "limit": 10
}
```

**Tool call: web_search**

```json
{
  "query": "Onefinity Foreman ATC dust collection boot 80mm router",
  "limit": 10
}
```

**Tool call: session_search**

```json
{
  "query": "dust boot spindle Onefinity Foreman"
}
```

### 🤖 Assistant — 2026-07-17T13:12:16Z

<details><summary>Reasoning</summary>

Let me dig deeper into the most promising options, especially the ones that specifically mention ATC compatibility.

</details>

**Tool call: web_extract**

```json
{
  "urls": [
    "https://www.onefinitycnc.com/product-page/suckit-sm-dust-boot-atc-compatible",
    "https://forum.onefinitycnc.com/t/i-need-dust-collection-boot-system-for-80-mm-spindle/10758",
    "https://forum.onefinitycnc.com/t/dust-boot-bake-off/26034",
    "https://franciscreation.com/autodustboot"
  ]
}
```

**Tool call: web_search**

```json
{
  "limit": 10,
  "query": "Onefinity Foreman ATC dust boot \"tool changer\" 80mm spindle compatible 2024 2025"
}
```

### 🤖 Assistant — 2026-07-17T13:12:22Z

<details><summary>Reasoning</summary>

Let me get more details on the most promising options.


</details>

**Tool call: browser_navigate**

```json
{
  "url": "https://franciscreation.com/autodustboot"
}
```

### 🤖 Assistant — 2026-07-17T13:12:36Z

<details><summary>Reasoning</summary>

Let me also check the Suck It ATC-compatible boot and the "double barrel" boot mentioned in the forum, and the forum thread about ATC dust boot issues.


</details>

**Tool call: browser_navigate**

```json
{
  "url": "https://www.onefinitycnc.com/product-page/suckit-sm-dust-boot-atc-compatible"
}
```

**Tool call: web_search**

```json
{
  "limit": 5,
  "query": "site:forum.onefinitycnc.com \"dust boot\" ATC \"tool changer\" 80mm compatible review 2024 2025"
}
```

**Tool call: web_search**

```json
{
  "limit": 5,
  "query": "\"double barrel\" dust boot Onefinity 80mm spindle ATC tool changer Etsy"
}
```

### 🤖 Assistant — 2026-07-17T13:13:15Z

<details><summary>Reasoning</summary>

The user wants to find or build a dust boot for their Onefinity Foreman with an 80mm spindle that works with the automatic tool changer (ATC). I've gathered good information from web searches. Let me compile the findings.

Key findings:
1. **Suck It SM (Gen 2)** - $74.59 (on sale from $87.75) - specifically designed for EASY ATC compatibility, 80mm spindle only, mounts to spindle and moves with Z axis, magnetic bottom section for easy bit changes, dust port OD 67.60mm / ID 57.93mm. Available from Onefinity CNC store.

2. **FrancisCreation AutoDustBoot** - $349 - automated retraction to

---
type: Fact
title: # Creating Soul.md for Carlton Crafted

source: hermes
session_id: 20260621_1501
description: # Creating Soul.md for Carlton Crafted

source: hermes
session_id: 20260621_150141_c79d6d
resource: hermes://session/20260621_150141_c79d6d

# Conversation

- **Session ID:** `20260621_150141_c79d6d`

resource: agentmemory://memory/mem_mxn29y6p_3f0b233befd0
tags: ["okf", "okf-hermes", "hermes", "/Volumes/davec"]
timestamp: 2026-12-14T09:27:40.473Z
source: agentmemory
strength: 7
---
# Content

# Creating Soul.md for Carlton Crafted

source: hermes
session_id: 20260621_150141_c79d6d
resource: hermes://session/20260621_150141_c79d6d

# Conversation

- **Session ID:** `20260621_150141_c79d6d`
- **Source:** tui
- **Model:** kilo-auto/balanced
- **Started:** 2026-06-21T20:01:44Z
- **Ended:** 2026-07-04T10:00:50Z
- **Messages:** 24
- **CWD:** `/Volumes/davec`
- **Tokens:** 60 in / 4407 out
- **Est. cost:** $0.0371

---

### 👤 User — 2026-06-21T20:01:45Z

Create a Soul.md for my Carlton Crafted business which uses CNC, 3D printing, Laser, and UV printer to creates designs and products.

### 🤖 Assistant — 2026-06-21T20:03:10Z

<details><summary>Reasoning</summary>

The user wants me to create a SOUL.md file for their "Carlton Crafted" business. This is about defining a personality/identity document for an AI agent that helps with their creative manufacturing business that uses CNC, 3D printing, Laser cutting, and UV printing.

I already know from memory that there's a CNC profile at `~/.hermes/profiles/cnc/` with a SOUL.md that defines an expert machinist/mentor for a Onefinity Foreman CNC with Redline controller and 2kW spindle. But the user wants a more comprehensive one for their business "Carlton Crafted" that encompasses all their tools (CNC, 3D printing, Laser, UV printer).

Let me think about what to include:
- Business identity: Carlton Crafted
- Capabilities: CNC machining, 3D printing, Laser cutting/engraving, UV printing
- This is likely for a Hermes profile SOUL.md

Let me first check if there's an existing SOUL.md or profile structure I should be aware of, and also load relevant skills to understand what a good SOUL.md should look like.

Actually, I should probably just create this directly since I have a good understanding of what a SOUL.md is. But let me check the existing CNC profile's SOUL.md for reference and see if there's a skill about creating profiles.


</details>

**Tool call: read_file**

```json
{
  "path": "~/.hermes/profiles/cnc/SOUL.md"
}
```

**Tool call: search_files**

```json
{
  "pattern": "SOUL.md",
  "target": "files",
  "path": "~/.hermes"
}
```

### 🤖 Assistant — 2026-06-21T20:03:10Z

<details><summary>Reasoning</summary>

Good, I can see the existing CNC profile SOUL.md. Now I need to create a broader SOUL.md for the "Carlton Crafted" business that encompasses all four technologies: CNC, 3D printing, Laser, and UV printing. 

This should be positioned as an expert maker/creator persona that spans all these fabrication technologies. It should understand when to use which technology, how they complement each other, and help with the full workflow from design to finished product.

Let me think about where to put this. The user said "Carlton Crafted business" - this could be:
1. A new Hermes profile for the business
2. A SOUL.md in a Carlton Crafted project folder
3. They might want it in the `cc` profile (which seems to be their current active profile - "cc" could stand for "Carlton Crafted")

Looking at the memory, I see that "CC" is a Hermes profile. It might actually already be the Carlton Crafted profile. Let me check if the cc profile has a SOUL.md. Actually wait - the active profile is "cc" and the SOUL.md at `~/.hermes/SOUL.md` is the default. Let me check if the cc profile directory exists and what's in it.

Actually, I should just ask... no wait. The user said "create a Soul.md" - they want me to create one. Let me just create it. But where? 

Looking at the memory again: "Profile CWD auto-sync" mentions profiles: default, cnc, agentmemory, local, pveroot, ranch. No "cc" profile is mentioned explicitly as a separate directory, but the active profile IS "cc".

I think the best approach is to create it in the cc profile's directory. Let me check if it exists:
`~/.hermes/profiles/cc/`

There's a SOUL.md at `~/.hermes/SOUL.md` which is likely the default profile's SOUL. Let me check if cc profile has its own directory.

Actually, given that the user's current active profile IS "cc" and they want a SOUL.md for their Carlton Crafted business, I should probably create it at `~/.hermes/profiles/cc/SOUL.md`. Let me check if th

---
type: Fact
title: # Non Sticky 3D Filament

source: hermes
session_id: 20260826_102819_215d61
reso
description: # Non Sticky 3D Filament

source: hermes
session_id: 20260826_102819_215d61
resource: hermes://session/20260826_102819_215d61

# Conversation

- **Session ID:** `20260826_102819_215d61`
- **Source:** 
resource: agentmemory://memory/mem_mxn2veo5_ba1771a9d434
tags: ["okf", "okf-hermes", "hermes", "/Volumes/projects/Epoxy"]
timestamp: 2026-12-14T09:36:12.047Z
source: agentmemory
strength: 7
---
# Content

# Non Sticky 3D Filament

source: hermes
session_id: 20260826_102819_215d61
resource: hermes://session/20260826_102819_215d61

# Conversation

- **Session ID:** `20260826_102819_215d61`
- **Source:** tui
- **Model:** /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- **Started:** 2026-08-26T15:28:25Z
- **Ended:** 2026-08-27T13:55:28Z
- **Messages:** 21
- **CWD:** `/Volumes/projects/Epoxy`
- **Tokens:** 152054 in / 4085 out

---

### 👤 User — 2026-08-26T15:28:25Z

hello

### 👤 User — 2026-08-26T15:37:54Z

hello

### 👤 User — 2026-08-26T15:56:07Z

hello

### 👤 User — 2026-08-26T17:15:31Z

⠀      delegation: delegate_task                                                                                        ┃
 │  ⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠉⠛⠷⠄⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀

### 👤 User — 2026-08-26T17:17:18Z

is there any 3D printing filament that wont stick to a clear coat flood expoxy coat besides silicon which I cant print.

### 🤖 Assistant — 2026-08-26T17:17:53Z

<details><summary>Reasoning</summary>

The user is asking about 3D printing filaments that won't stick to a clear coat flood epoxy coat, besides silicone which they can't print. This is a practical question about material compatibility between 3D printing filaments and epoxy coatings.

Let me think about this from my knowledge:
- Common 3D printing filaments: PLA, ABS, PETG, TPU, Nylon, Polycarbonate, ASA, etc.
- Epoxy adhesion: Epoxy generally adheres well to many plastics, but some materials release better than others.
- Release agents: The user wants a filament that naturally won't stick to epoxy, or one that can be printed and then easily separated from an epoxy coat.

Materials that typically don't adhere well to epoxy or are used as release layers:
- PVDF (polyvinylidene fluoride) - very low surface energy, used as a release film
- PEEK - high performance, but might still stick
- Polypropylene (PP) - low surface energy, epoxy doesn't stick well
- Polyethylene (PE) - very low surface energy, but difficult to 3D print
- PTFE (Teflon) - extremely low surface energy, but not 3D printable in standard FDM

For practical 3D printing:
- Polypropylene (PP) is known for being difficult to print but has very low surface energy - epoxy doesn't stick to it well
- PETG has some release properties but might still stick
- TPU might work as a flexible release layer

Actually, the user might be asking about a specific use case: they want to 3D print something that will be coated with clear epoxy, but they want the epoxy to NOT stick to the printed part, or they want to be able to separate them later.

Common solutions for this:
1. Use a release agent on the print before epoxy
2. Use a filament with low surface energy like PP
3. Print with a material that epoxy won't bond to

Let me search for current information on this topic to give a good answer.

</details>

**Tool call: web_search**

```json
{
  "limit": 8,
  "query": "3D printing filament does not stick to epoxy clear coat release mold making"
}
```

**Tool call: web_search**

```json
{
  "limit": 6,
  "query": "polypropylene PP 3D print epoxy adhesion low surface energy release"
}
```

### 🤖 Assistant — 2026-08-26T17:18:09Z

<details><summary>Reasoning</summary>

The user is asking about 3D printing filaments that won't stick to a clear coat flood epoxy (for mold making), excluding silicone since they say they can't print it.

From the search results, I can see relevant information:

1. From Reddit r/ResinCasting: "Polypropylene, polyethylene and silicone are the ones I use without fear of sticking." - So PP and PE are confirmed to work with epoxy.

2. From the scientific literature: PP and PE are both polyolefins with very low surface energy (~29-31 mN/m), which is why epoxy doesn't stick to them well.

3. The challenge with PP is that it's difficult to 3D print due to warping and bed adhesion issues, but it IS printable with the right setup (PP sheet on bed, heated bed, enclosure, etc.).

4. PE is mentioned as a candidate too, but I should check if PE filament is commonly available for FDM printing.

Let me search for more specific info about PE filament availability a

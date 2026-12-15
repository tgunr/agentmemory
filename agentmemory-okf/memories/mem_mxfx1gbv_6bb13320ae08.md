---
type: Fact
title: # xTool P3 80W MDF cutting settings

source: hermes
session_id: local-43d3afcee1
description: # xTool P3 80W MDF cutting settings

source: hermes
session_id: local-43d3afcee12a02ec67b158c7f7ddcc2e25b997dce0363e8b6db955058a5e6bde
resource: hermes://session/local-43d3afcee12a02ec67b158c7f7ddcc2e
resource: agentmemory://memory/mem_mxfx1gbv_6bb13320ae08
tags: ["okf", "okf-hermes", "hermes", "/Volumes/AI/agentmemory"]
timestamp: 2026-12-09T09:18:32.995Z
source: agentmemory
strength: 7
---
# Content

# xTool P3 80W MDF cutting settings

source: hermes
session_id: local-43d3afcee12a02ec67b158c7f7ddcc2e25b997dce0363e8b6db955058a5e6bde
resource: hermes://session/local-43d3afcee12a02ec67b158c7f7ddcc2e25b997dce0363e8b6db955058a5e6bde

# Conversation

- **Session ID:** `local-43d3afcee12a02ec67b158c7f7ddcc2e25b997dce0363e8b6db955058a5e6bde`
- **Source:** local
- **Model:** kilo-auto/frontier
- **Started:** 2026-12-05T15:52:08Z
- **Ended:** 2026-12-09T08:45:53Z
- **Messages:** 12
- **CWD:** `/Volumes/AI/agentmemory`
- **Tokens:** 15 in / 952 out

---

### 👤 User — 2026-12-05T15:52:12Z

Give me a ball park range forr cutting 1/8" mdf on xtool p3 80 watt CO2 laser

### 🤖 Assistant — 2026-12-05T15:52:27Z

<details><summary>Reasoning</summary>

**Searching for xTool specifications**

I need to confirm whether the P3 xTool 80w is indeed an 80w diode. It sounds like a straightforward question, but I want to make sure I get the right details. I’ll search for specifications or product information to clarify this. It's important to have accurate information for whatever purpose the user might have in mind, so I'll dig into this and get back to the user with a clear answer.

</details>

**Tool call: web_search**

```json
{
  "query": "xTool P3 80W CO2 laser 1/8 mdf cutting speed power settings"
}
```

### 🤖 Assistant — 2026-12-05T15:52:34Z

**Tool call: web_extract**

```json
{
  "urls": [
    "https://thelaserworkshop.com/laser-settings/machine/xtool-p3",
    "https://eolasprints.com/en-us/blogs/laser-cutting-engraving/xtool-laser-settings-guide-power-speed-materials"
  ]
}
```

### 🤖 Assistant — 2026-12-05T15:52:40Z

For **1/8-inch (3 mm) MDF** on the xTool P3 80W CO₂, a reasonable starting range is:

- **Power:** 80–90%
- **Speed:** 15–25 mm/s
- **Passes:** 1
- **Air assist:** On

I’d start at **90% power, 20 mm/s**, then run a small cut test. If it doesn’t cut through, lower the speed in 2–5 mm/s increments. If it cuts cleanly, increase speed to reduce charring. MDF density and glue content vary, so treat this as a starting point rather than a guaranteed setting.

Use exhaust ventilation, focus on the material surface, and never leave the laser unattended. A [general P3 settings guide](https://eolasprints.com/en-us/blogs/laser-cutting-engraving/xtool-laser-settings-guide-power-speed-materials) suggests 90–100% power and 20–30 mm/s for cutting, though that range isn’t specific to your MDF.

### 👤 User — 2026-12-05T16:08:42Z

I set cut test 80-90% 10 to 30mm, nothing cut thru!

### 🤖 Assistant — 2026-12-05T16:08:52Z

<details><summary>Reasoning</summary>

**Investigating mechanical issues**

I'm focusing on potential mechanical faults with the laser material. I’ll look into MDF and compare the results from the first cut more deeply. It seems lens inspection is important too since there was no fire with the paper. I might need to compare power cuts for XCS tests versus engraving. Also, I want to make sure I test the machine at 80W as per the manufacturer’s specifications. Time to search for more detailed information!

</details>

**Tool call: web_search**

```json
{
  "query": "site:support.xtool.com P3 cannot cut through MDF focus clean lens 80W"
}
```

**Tool call: web_search**

```json
{
  "query": "xTool P3 80w 3mm MDF cut settings mm/s 1/8"
}
```

**Tool call: skill_view**

```json
{
  "name": "xtool-material-merge"
}
```

### 🤖 Assistant — 2026-12-05T16:09:02Z

<details><summary>Reasoning</summary>

**Assessing cutting specifications**

I need to acknowledge that there's no five mm/s speculation here. When using the vendor xTool, I understand the official focus distance is with a nozzle at four mm. It's crucial to turn off the machine and check the head after the process without using hands or power for safety. If I'm noticing uneven cuts on the left or right, I should also consider the sample material type, brand, and lens used.

</details>

At **90% and 10 mm/s**, 1/8" MDF would normally be expected to cut through. I wouldn’t just keep increasing power or slowing it down yet—something else may be affecting the cut.

1. **Check focus first.** Measure the actual sheet thickness, enter it or remeasure it in xTool Studio, and confirm the selected lens matches the 

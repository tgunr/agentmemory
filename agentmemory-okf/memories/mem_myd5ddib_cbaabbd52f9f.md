---
type: Fact
title: Prusaslicer G-code Error — Abacus ChatLLM session, 2026-04-20
source: abacus | s
description: Prusaslicer G-code Error — Abacus ChatLLM session, 2026-04-20
source: abacus | session: abacus:8c4dd7340 | date: 2026-04-20 | messages: 2
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: c
resource: agentmemory://memory/mem_myd5ddib_cbaabbd52f9f
tags: ["abacus", "conversation", "chatllm", "abacus-session:8c4dd7340", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:28:09.425Z
source: agentmemory
strength: 7
---
# Content

Prusaslicer G-code Error — Abacus ChatLLM session, 2026-04-20
source: abacus | session: abacus:8c4dd7340 | date: 2026-04-20 | messages: 2
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, CLAUDE_V4_6_SONNET
raw: ~/data/abacus-export/raw/8c4dd7340.json | transcript: /home/davec/data/abacus-export/normalized/markdown/8c4dd7340.md
record-sha256: bd905d62 c0fae2f3 5c769847 3e8d6f1f 5f95ab08 482f0a56 557dc33c 50c10ef2 | content-sha256: f7353684 d90e9776 c73b8136 9d3a9818 4d297785 f33fde29 db2ee561 7a8c0a07
USER [2026-04-20 15:06:59]: In Prusaslicer:
G-code export to /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/.68308_0.gcode failed due to invalid custom G-code sections:
start_gcode
Parsing error at line 27. Expecting tag literal-char
M104 T{initial_tool} S{((filament_notes[initial_tool]=~/.*MBL160.*/) ? 160 : (filament_notes[initial_tool]=~/HTTP://_MBL10.*/) ? (first_layer_temperature[initial_tool] - 10) : (filament_type[initial_tool] == "PC" or filament_type[initial_tool] == "PA") ? (first_layer_temperature[initial_tool] - 25) : (filament_type[initial_tool] == "FLEX") ? 210 : (filament_type[initial_tool]=~/.*PET.*/) ? 175 : 170)} ; set temp
                                                                                                                   ^

ASSISTANT [2026-04-20 15:07:12]: The error is a parsing issue with the regex pattern in your G-code. The problem is the `HTTP://` inside the regex — the `//` is being interpreted as a comment or delimiter by PrusaSlicer's expression parser.

**The offending part:**
```
filament_notes[initial_tool]=~/HTTP://_MBL10.*/
```

The `://` in `HTTP://` is confusing the parser. You need to escape the slashes or restructure the condition.

**Fix — escape the forward slashes:**
```gcode
M104 T{initial_tool} S{((filament_notes[initial_tool]=~/.*MBL160.*/) ? 160 : (filament_notes[initial_tool]=~/HTTP:\/\/_MBL10.*/) ? (first_layer_temperature[initial_tool] - 10) : (filament_type[initial_tool] == "PC" or filament_type[initial_tool] == "PA") ? (first_layer_temperature[initial_tool] - 25) : (filament_type[initial_tool] == "FLEX") ? 210 : (filament_type[initial_tool]=~/.*PET.*/) ? 175 : 170)} ; set temp
```

**Or better — change the pattern to avoid `://` entirely**, since you're just checking for `_MBL10` anyway:
```gcode
M104 T{initial_tool} S{((filament_notes[initial_tool]=~/.*MBL160.*/) ? 160 : (filament_notes[initial_tool]=~/.*_MBL10.*/) ? (first_layer_temperature[initial_tool] - 10) : (filament_type[initial_tool] == "PC" or filament_type[initial_tool] == "PA") ? (first_layer_temperature[initial_tool] - 25) : (filament_type[initial_tool] == "FLEX") ? 210 : (filament_type[initial_tool]=~/.*PET.*/) ? 175 : 170)} ; set temp
```

The second option (using `.*_MBL10.*`) is cleaner and avoids the `://` issue entirely — it will still match any filament note containing `_MBL10`. Use whichever matches your actual filament note format.

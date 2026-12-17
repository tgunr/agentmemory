---
type: discovery
title: Kilo Jev Router Architecture
description: Researching Kilo's Auto Efficient model routing mechanism
resource: agentmemory://observation/obs_mul73g26_274c32adfdee
tags: ["model routing", "automated cost optimization", "deterministic benchmarking", "task classification", "Kilo Bench", "discovery"]
timestamp: 2026-09-28T11:59:47.977503+00:00
source: agentmemory
session_id: 20260928_065934_a495fd
importance: 5
confidence: 1
---
# Summary

Discovered that Kilo's "Jev" routing logic refers to their Auto Efficient model router. The system classifies prompts and uses a routing table derived from Kilo Bench to select the most cost-effective model that meets proficiency requirements for that specific task category.

## Facts
- Kilo uses an "Auto Efficient" router to find the cheapest model capable of handling a specific task.
- Routing is based on "Kilo Bench", a proprietary deterministic pass/fail benchmark.
- The system uses a lightweight classifier to categorize requests into types like code generation, architecture planning, or tool use.
- A routing table maps task types to models based on their success rate and cost per task.
- Kilo charges exact provider costs with no markup to ensure routing savings benefit the user.

## Concepts
- model routing
- automated cost optimization
- deterministic benchmarking
- task classification
- Kilo Bench

_Importance: 5 · Confidence: 1_

---
type: Observation
title: Post Kanban Comment: Reveal Utility Interface Contract
description: Documentation of the interface requirements for the "Reveal in Finder" action
resource: agentmemory://observation/obs_mxoo3pwu_42ae2761763b
tags: ["interface contract", "Reveal in Finder", "window utility registration", "fallback endpoint", "observation"]
timestamp: 2026-12-15T12:18:19.758287+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 5
confidence: 1
---
# Summary

A technical contract was documented via a Kanban comment specifying how the UI popup communicates with the system to reveal files in the file explorer. It defines the required JavaScript window utilities or the fallback HTTP endpoint needed to support this feature.

## Facts
- The "Reveal in Finder" action in the actions popup requires one of three window functions: `window.CCRevealInFinder(item)`, `window.CCReveal.reveal(item)`/`window.CCReveal.revealInFinder(item)`, or `window.CCAdminReveal(item)`.
- The `item` argument is a record containing `{id, name, label?, path?, category?, subdir?, file?, estkey?}`.
- Success is indicated by returning `true`, `{ok:true,...}`, or undefined (or Promises thereof).
- Failure fallback: POSTs JSON to `window.CC_REVEAL_ENDPOINT` or `/admin/reveal.php`.

## Concepts
- interface contract
- Reveal in Finder
- window utility registration
- fallback endpoint

_Importance: 5 · Confidence: 1_

---
type: Search
title: Search 'moa' in configuration docs reveals reasoning_effort details
description: Searching /Users/davec/.hermes/hermes-agent/website/docs/user-guide/configuration.md for 'moa' returned 29 matches, truncated after 10.
resource: agentmemory://observation/obs_muuvci4a_1293aae9b152
tags: ["reasoning_effort", "auxiliary LLM tasks", "LLM configuration", "OpenAI-compatible relay error handling", "search"]
timestamp: 2026-10-05T06:28:36.919242+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 2
confidence: 1
---
# Summary

A targeted documentation search for 'moa' in the Hermes agent configuration guide surfaced a large result set about per-task reasoning effort settings for auxiliary LLM tasks. The key finding is that reasoning_effort can be tuned per auxiliary task and falls back gracefully when the endpoint rejects reasoning parameters. This is useful for configuring cost- and latency-efficient auxiliary calls without changing the main chat model behavior.

## Facts
- The search for pattern 'moa' in /Users/davec/.hermes/hermes-agent/website/docs/user-guide/configuration.md reported total_count 29, with results truncated and a note to use offset=10 or a narrower pattern.
- Match context at lines 1482-1490 describes auxiliary task blocks accepting a reasoning_effort knob with values none, minimal, low, medium, high, xhigh, max, and ultra; default is not set, using the provider default.
- reasoning_effort is the per-task counterpart of the global agent.reasoning_effort and applies to auxiliary-client tasks such as vision, compression, title_generation, and curator across all three auxiliary wire formats: chat completions, Codex Responses, and Anthropic Messages.
- If an endpoint rejects the reasoning field with a 400 error such as Unrecognized request argument supplied: reasoning_effort or reasoning_effort 'none' unsupported; use minimal|low|medium|high|xhigh, the auxiliary call is retried once with every reasoning field omitted, allowing the task such as session title generation to complete with endpoint default behavior.
- The documentation also mentions an explicit extra_body.reasoning setting on the same task, though that portion was truncated in the output.

## Concepts
- reasoning_effort
- auxiliary LLM tasks
- LLM configuration
- OpenAI-compatible relay error handling

## Files
- `/Users/davec/.hermes/hermes-agent/website/docs/user-guide/configuration.md`

_Importance: 2 · Confidence: 1_

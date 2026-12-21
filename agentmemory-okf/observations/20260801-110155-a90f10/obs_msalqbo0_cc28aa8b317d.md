---
type: CommandRun
title: Hermes llamacpp chat failed due to insufficient context window
description: Configured hermes provider llamacpp with model llama3.2:3b, then chat rejected it
resource: agentmemory://observation/obs_msalqbo0_cc28aa8b317d
tags: ["Hermes Agent context window requirement", "llamacpp provider configuration", "model.context_length config override", "commandrun"]
timestamp: 2026-08-01T16:44:36.937237+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 5
confidence: 1
---
# Summary

The user configured hermes to use the llamacpp provider with model llama3.2:3b and attempted an E2E chat. The chat failed during agent initialization because llama3.2:3b's 8K context window is below Hermes Agent's required 64K minimum. The error message advises overriding model.context_length in config.yaml if the server under-reports the true context window.

## Facts
- Set providers.llamacpp.models = ["llama3.2:3b"] in /Users/davec/.hermes/profiles/ai/config.yaml
- Hermes Agent requires minimum 64,000 token context window
- Model llama3.2:3b reports context window of 8,192 tokens, below the 64K minimum
- Error suggests setting model.context_length in config.yaml to the real value if server under-reports
- Command exit code was 0; failure was an application-level error from hermes chat

## Concepts
- Hermes Agent context window requirement
- llamacpp provider configuration
- model.context_length config override

## Files
- `/Users/davec/.hermes/profiles/ai/config.yaml`

_Importance: 5 · Confidence: 1_

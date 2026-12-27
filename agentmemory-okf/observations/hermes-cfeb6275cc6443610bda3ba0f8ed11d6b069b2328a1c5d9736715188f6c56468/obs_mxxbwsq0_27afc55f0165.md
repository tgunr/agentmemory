---
type: conversation
title: Local pipeline Live backend as alternative to Gemini/OpenAI
description: User wants no new paid service; discussion of existing live backends and proposed on-device speech pipeline on Kilo
resource: agentmemory://observation/obs_mxxbwsq0_27afc55f0165
tags: ["Live backend", "speech pipeline", "Whisper", "text-to-speech", "Kilo provider", "function calling", "conversation"]
timestamp: 2026-12-21T13:46:57Z
source: agentmemory
session_id: hermes-cfeb6275cc6443610bda3ba0f8ed11d6b069b2328a1c5d9736715188f6c56468
importance: 6
confidence: 1
---
# Summary

The user asked about alternatives to Gemini or OpenAI for Live without paying for another service. The response explained that existing live backends include Gemini, OpenAI, and an experimental Qwen backend, but the app only exposes Gemini and OpenAI. Kilo lacks a realtime endpoint, and the user's Gemini credits are depleted. The proposed solution is a local turn-based pipeline using already-available components: on-device Whisper Turbo, paid kilo-auto/efficient model, and macOS say TTS. Significant implementation work is needed to add this as a proper backend.

## Facts
- Live backends exist in src/freefall/live/__init__.py: Gemini Live (gemini-live:*, gemini-duplex:*), OpenAI Realtime (openai-realtime:*), and Qwen-Omni Realtime (qwen:*, DashScope/Alibaba)
- The app only lets users start Gemini and OpenAI backends via LiveProviders.appVendors in Protocol.swift
- The Qwen-Omni backend is marked experimental, untested against the live API, function calling unconfirmed, and CLI-only
- Kilo gateway has no realtime endpoint (returns 405 on /realtime, no realtime model in catalog)
- Kilo audio-capable models qwen3.8-omni-flash and gpt-audio are ordinary chat models, not realtime
- The user's Gemini AI Studio project has depleted prepay credits, so the key is out of credit
- Proposed local pipeline: mic -> energy VAD -> local Whisper Turbo (already downloaded, 1.1 GB) -> Kilo kilo-auto/efficient with screen frames -> macOS say for TTS
- Trade-offs vs Gemini Live: turn-based (no interruption), ~2 second delay before first words, system TTS voice instead of natural voice
- Needed repo work: new live/pipeline.py backend, tool-calling over Kilo chat completions (Kilo provider currently sends no tools), adding vendor to LIVE_VENDORS

## Concepts
- Live backend
- speech pipeline
- Whisper
- text-to-speech
- Kilo provider
- function calling

## Files
- `src/freefall/live/__init__.py`
- `Protocol.swift`

_Importance: 6 · Confidence: 1_

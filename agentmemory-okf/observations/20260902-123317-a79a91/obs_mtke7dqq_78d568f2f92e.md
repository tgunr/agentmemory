---
type: CommandRun
title: Inspected whisper CLI options and searched for local whisper models
description: Checking which whisper implementation is installed and whether models exist on disk
resource: agentmemory://observation/obs_mtke7dqq_78d568f2f92e
tags: ["openai-whisper CLI", "speech-to-text", "whisper.cpp / ggml models", "Homebrew package inspection", "model cache directory", "commandrun"]
timestamp: 2026-09-02T17:51:20.397360+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 3
confidence: 1
---
# Summary

The agent probed the local environment to determine how speech transcription is set up, running the whisper help command plus filesystem and Homebrew searches for existing model files. It established that the Python openai-whisper CLI (PyTorch-based, CPU default, `turbo` default model, models cached in ~/.cache/whisper) is what's on PATH, rather than whisper.cpp's ggml models. The model-availability search output was truncated, so whether weights are already downloaded remains unknown.

## Facts
- Command ran: `whisper --help`, `ls ~/.cache`, `mdfind -name 'ggml'`, `ls /opt/homebrew/opt/whisper-cpp`, `brew list | grep -iE 'whisper|openai'`
- The installed `whisper` binary is the Python openai-whisper package, not whisper.cpp: it supports `--model_dir` (default ~/.cache/whisper), `--device` for PyTorch inference (default cpu), and `--fp16`
- Default model is `turbo`; positional arg accepts multiple audio files
- Options include `--model`, `--output_dir`, `--output_format {txt,vtt,srt,tsv,json,all}` (default all), `--task {transcribe,translate}`, `--language` (large language list), `--word_timestamps`, `--threads`, `--initial_prompt`
- Output was truncated, so the results of the ggml model search, ~/.cache listing, and brew list checks were not captured

## Concepts
- openai-whisper CLI
- speech-to-text
- whisper.cpp / ggml models
- Homebrew package inspection
- model cache directory

## Files
- `~/.cache/whisper`
- `/opt/homebrew/opt/whisper-cpp`

_Importance: 3 · Confidence: 1_

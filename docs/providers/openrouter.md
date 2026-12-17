# <img src="https://www.google.com/s2/favicons?domain=openrouter.ai&sz=32" width="20" valign="middle"> OpenRouter

> Category: **router** · Status: **active**

## Overview

Multi-provider LLM API router. Aggregates hundreds of models behind an OpenAI-compatible API; models with ids ending in ":free" cost $0 per token.

## Current Free Offers

- **OpenRouter Free Models (17 models)** — type `free_tier`, value —, status `expired`, confidence `official` ⚠️ **Stale**
  - 17 models are priced $0 per token, most carrying a ':free' id suffix. Free variants are subject to platform free-usage rate limits; current numbers are rendered dynamically on the limits page, so they are not recorded as fixed values. See https://openrouter.ai/docs/api-reference/limits.
  - Claim: https://openrouter.ai/models?max_price=0
  - Source: https://openrouter.ai/api/v1/models

## Free Models

| Model | Rank | Ctx | Caps | Link |
|---|---|---|---|---|
| Gemma 4 31B | #86 🏆 | 262K | 📝🖼️🎬🛠️👁️🧠 | [↗](https://openrouter.ai/google/gemma-4-31b-it-20260402) |
| Gemma 4 26B A4B | #109 🏆 | 262K | 📝🖼️🎬🛠️👁️🧠 | [↗](https://openrouter.ai/google/gemma-4-26b-a4b-it-20260403) |
| Lyria 4 | #1 🔥 | 1M | 📝🔊 | [↗](https://openrouter.ai/google/lyria-4-20261215) |
| Toolcall Fast | #3 🔥 | 100K | 📝🛠️ | [↗](https://openrouter.ai/scaledown/toolcall-fast-20261215) |
| Recursive: Flint Latest | #13 🔥 | 262K | 📝🛠️🧠 | [↗](https://openrouter.ai/~recursive/flint-latest) |
| Flint 1.1 | #14 🔥 | 262K | 📝🛠️🧠 | [↗](https://openrouter.ai/recursive/flint-v1.1-20261202) |
| Toolcall | #18 🔥 | 1M | 📝🛠️ | [↗](https://openrouter.ai/scaledown/toolcall-20261201) |
| LiquidAI: LFM3-1.7B | #58 🔥 | 262K | 📝🛠️🧠 | [↗](https://openrouter.ai/liquid/lfm-3-1.7b-20261106) |
| Nemotron 3.5 Super VL | #85 🔥 | 1M | 📝🖼️🎬🛠️👁️🧠 | [↗](https://openrouter.ai/nvidia/nemotron-3.5-super-vl-20261015) |
| Z.ai: GLM Latest | #167 🔥 | 1M | 📝🛠️🧠 | [↗](https://openrouter.ai/~z-ai/glm-latest) |
| Z.ai: GLM 5.3 | #171 🔥 | 1M | 📝🛠️🧠 | [↗](https://openrouter.ai/z-ai/glm-5.3-20260816) |
| Nemotron 3.5 Lightning | #183 🔥 | 1M | 📝🛠️🧠 | [↗](https://openrouter.ai/nvidia/nemotron-3.5-lightning-20260807) |
| Nemotron 3 Ultra | #235 🔥 | 1M | 📝🛠️🧠 | [↗](https://openrouter.ai/nvidia/nemotron-3-ultra-550b-a55b-20260604) |
| Nemotron 3 Nano Omni | #254 🔥 | 256K | 📝🖼️🎬🔊🛠️👁️🧠 | [↗](https://openrouter.ai/nvidia/nemotron-3-nano-omni-30b-a3b-reasoning-20260428) |
| Lyria 3 Pro Preview | #289 🔥 | 1M | 📝🖼️🔊👁️ | [↗](https://openrouter.ai/google/lyria-3-pro-preview-20260330) |
| Lyria 3 Clip Preview | #290 🔥 | 1M | 📝🖼️🔊👁️ | [↗](https://openrouter.ai/google/lyria-3-clip-preview-20260330) |
| Free Models Router | #471 🔥 | 200K | 📝🖼️🛠️👁️🧠 | [↗](https://openrouter.ai/openrouter/free) |

Rank: 🏆 [LMArena](https://llmarena.ai) text-leaderboard rank · 🔥 [OpenRouter](https://openrouter.ai) weekly usage rank · — unranked

*📝 text · 🖼️ image I/O · 👁️ image input (vision) · 🎬 video · 🔊 audio · 🧩 embedding · 🛠️ tools · 🧠 reasoning*

## API

- API base: `https://openrouter.ai/api/v1`
- Compatibility: `openai`

## Context Windows

- Largest free-model context: **1M**
- Free models with published context: 17 of 17

## Rate Limits

_No officially published rate-limit numbers recorded for free usage._

## Requirements

- Account required: yes

## Pros

- 17 free model(s) available
- long-context free models (≥200K)
- free models with tool calling
- free models with reasoning support
- multimodal free models
- high TokenMiner score (80/100, grade A)

## Cons

- some offers not re-verified within 7 days

## TokenMiner Score

**80/100 — grade A**

| Component | Points | Max |
|---|---|---|
| Free Value | 30 | 30 |
| Model Quality | 20 | 20 |
| Quota & Rate Limit | 8 | 15 |
| Context Window | 10 | 10 |
| API Compatibility | 6 | 10 |
| Ease of Claim | 3 | 5 |
| Platform Reliability | 3 | 5 |
| Transparency | 0 | 5 |

Risk tags: ♾️ Permanent Free Tier

## Recommended For

- Coding
- Reasoning
- Long Context
- Multimodal
- Overall Free API

## Links

- [Official](https://openrouter.ai)
- [Pricing](https://openrouter.ai/models?max_price=0)
- [Docs](https://openrouter.ai/docs)
- [Models](https://openrouter.ai/models)
- [Signup](https://openrouter.ai)

## Sources

- https://openrouter.ai/api/v1/models
- https://openrouter.ai/docs/api-reference/limits

## Last Verified

- Provider: 2026-12-17
- Offer `openrouter-free-models`: 2026-10-20 ⚠️ stale

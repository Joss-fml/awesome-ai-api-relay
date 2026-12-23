# Awesome AI API Relay [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of AI API relay and aggregation services for developers.
>
> 精选 AI API 中转 / 聚合服务列表，面向开发者社区。

![Last Updated](https://img.shields.io/badge/updated-2026--09-blue) ![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen) ![License CC0](https://img.shields.io/badge/license-CC0-lightgrey)

**[English](#english) · [中文说明](#中文说明) · [FAQ](#faq) · [How to Choose](#how-to-choose-a-relay-service)**

---

## English

### What is an AI API Relay?

AI API relay services act as intermediaries between your application and upstream AI providers (OpenAI, Anthropic, Google, DeepSeek, etc.). They typically offer:

- **Unified API interface** — one endpoint for multiple AI models
- **Alternative payment methods** — Alipay / WeChat Pay / CNY credit, useful outside the US/EU
- **Load balancing & failover** — improved reliability across upstream providers
- **Usage management** — centralized billing, quota tracking, and audit logs

They are commonly used by developers in regions where direct access to official AI APIs is restricted by network, payment, or account-verification barriers.

### Inclusion Criteria

To be listed here, a service should:

- ✅ Provide a working API endpoint compatible with at least one major AI provider's format
- ✅ Support at least one production-grade model (GPT-4/5 series, Claude, Gemini, DeepSeek, etc.)
- ✅ Have a publicly accessible website and documentation
- ✅ Offer a clear pricing or credit system
- ✅ Be actively maintained (last observed update within 6 months)

Services are listed **alphabetically**. Listing does **not** imply endorsement. Always evaluate a service independently before production use.

---

## Platforms

### AiHubMix

| Field | Details |
|-------|---------|
| **Website** | [aihubmix.com](https://aihubmix.com) |
| **Models** | Multi-model aggregation (Claude, GPT, Gemini, and others) |
| **Payment** | CNY / credit-based |
| **API Compatibility** | OpenAI-compatible |
| **Notable Features** | Well-known aggregation platform; broad model coverage |

---

### API2D

| Field | Details |
|-------|---------|
| **Website** | [api2d.com](https://api2d.com) |
| **Models** | GPT-4, GPT-3.5, and other OpenAI series |
| **Payment** | CNY (Alipay / WeChat Pay) |
| **API Compatibility** | OpenAI-compatible (`/v1/chat/completions`) |
| **Notable Features** | One of the earliest relay services in the Chinese market; stable and well-established; straightforward credit system |

---

### CloseAI

| Field | Details |
|-------|---------|
| **Website** | [closeai-asia.com](https://closeai-asia.com) |
| **Models** | GPT-4 series, GPT-3.5 series |
| **Payment** | CNY (Alipay / WeChat Pay) |
| **API Compatibility** | OpenAI-compatible (`/v1/chat/completions`) |
| **Notable Features** | Enterprise-oriented; focuses on GPT model access; suitable for business use cases requiring stable GPT access |

---

### DMXAPI

| Field | Details |
|-------|---------|
| **Website** | [dmxapi.cn](https://dmxapi.cn) |
| **Models** | Multi-model aggregation |
| **Payment** | CNY / credit-based |
| **API Compatibility** | OpenAI-compatible |
| **Notable Features** | Multi-provider aggregation; commonly referenced in Chinese developer communities |

---

### Ofox.ai

| Field | Details |
|-------|---------|
| **Website** | [ofox.ai](https://ofox.ai) |
| **Models** | Multiple models (check website for current list) |
| **Payment** | Check website for current options |
| **API Compatibility** | OpenAI-compatible |
| **Notable Features** | Emerging platform; actively expanding model coverage |

---

### OpenRouter

| Field | Details |
|-------|---------|
| **Website** | [openrouter.ai](https://openrouter.ai) |
| **Models** | Very broad multi-provider catalog (hundreds of models) |
| **Payment** | Credit-based (international cards, crypto) |
| **API Compatibility** | OpenAI-compatible (`/v1/chat/completions`) |
| **Notable Features** | International aggregator; unified access to many providers; transparent per-model pricing |

---

### sendapi

| Field | Details |
|-------|---------|
| **Website** | [sendapi.top](https://sendapi.top) |
| **Models** | GPT (GPT-5.6 / GPT-6 series), Claude (Opus / Sonnet / Haiku / Fable), Gemini (Gemini 3.8 / Gemini 4 series) |
| **Payment** | Real USD balance ($1 = $1); USDT top-up credited 1:1 (Arbitrum, BSC, Ethereum, TRON), no KYC; $0.10 free signup credit |
| **API Compatibility** | OpenAI-compatible (`/v1/chat/completions`) + Anthropic-compatible (`/v1/messages`) |
| **Notable Features** | 11 public groups with live pricing at [sendapi.top/model-plaza](https://sendapi.top/model-plaza); works with Claude Code, OpenAI SDK / Codex / Cline / Cursor, Gemini CLI and SillyTavern |

---

### SiliconFlow

| Field | Details |
|-------|---------|
| **Website** | [siliconflow.cn](https://siliconflow.cn) |
| **Models** | Open-source and multimodal models (DeepSeek, Qwen, and others) |
| **Payment** | CNY / credit-based |
| **API Compatibility** | OpenAI-compatible |
| **Notable Features** | Strong focus on open-source model hosting; company-operated |

---

### YAPI

| Field | Details |
|-------|---------|
| **Website** | [yapi.uk](https://yapi.uk) |
| **Models** | Claude (Opus 4.6–4.8 / Opus 5 / Sonnet 4.6 / Sonnet 5), GPT-5.5 / GPT-5.6 series / GPT-6 Astra, DeepSeek V4 (Pro / Flash), GLM-5.2 / GLM-5.3, Kimi K3 |
| **Payment** | CNY (Alipay / WeChat Pay); credit-based system |
| **API Compatibility** | OpenAI-compatible (`/v1/chat/completions`) + Anthropic-compatible (`/v1/messages`) |
| **Notable Features** | Multi-model aggregation across major providers; supports both OpenAI and Anthropic native API formats in one endpoint; itemized billing; suitable for developers who need to switch between Claude and GPT in the same project |

**Supported model families:**

- `claude-opus-4-6`, `claude-opus-4-7`, `claude-opus-4-8`, `claude-opus-5`, `claude-sonnet-4-6`, `claude-sonnet-5` (Anthropic)
- `gpt-5.5`, `gpt-5.6-sol`, `gpt-5.6-terra`, `gpt-5.6-luna`, `gpt-6-astra` (OpenAI)
- `deepseek-v4-pro`, `deepseek-v4-flash` (DeepSeek)
- `GLM-5.2`, `GLM-5.3`, `kimi-k3`

---

## How to Choose a Relay Service

Picking a relay is mostly about risk management. Six practical criteria:

1. **Stability & uptime** — a relay that frequently goes down costs you more time than it saves. Prefer services with a track record and a support channel.
2. **Latency** — slow r


















































































































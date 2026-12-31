# Mining Rights Daily Agent Console

**English** · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md)

A local agent for generating structured mining-industry daily briefs from a commodity, region or research topic.

A planner coordinates news, resource-text and price tools before synthesizing a Chinese Markdown brief with sources, risks and data gaps. The workflow supports Chinese and English inputs and can run with a local template or optional model enhancement.

The bundled workflow uses fixture data; it is not a live price feed or a general-purpose PDF extraction service.

## Documentation

This page is a localized project introduction. Follow the links for the detailed technical documentation.

- [Run guide](RUN.md)
- [QA report](QA_REPORT.md)
- [Detailed Chinese guide](README.zh-CN.md)

## Project-reported validation

| Check | Result |
| --- | --- |
| Unit tests | 6 passed |
| Local fallback | Runnable without a live model key |

## What It Does

- Implements three independent MCP-style servers/tools:
  - `mining-news-mcp`: `search(query, days)`, `fetch_article(url)`
  - `mineral-pdf-mcp`: `extract_resources(pdf_url)`
  - `lme-price-mcp`: `get_price(commodity, date)`, `get_trend(commodity, days)`
- Parses commodity, region, topic and time window from Chinese, English or mixed prompts.
- Generates Chinese Markdown briefs with a fixed structure.
- Shows the agent workflow as a production-style canvas: User Input -> Planner -> three MCP tools -> Brief Synthesizer -> Markdown Output.
- Keeps Raw Tool Output folded by default for audit and debugging.
- Uses a live model when configured, with a Chinese template fallback when no key is present.
- Returns `limited` plus warnings for unsupported commodities or missing evidence instead of silently falling back to lithium.

## Brief Structure

```markdown
# 主题今日简报
## 一、执行摘要
## 二、新闻摘要
## 三、资源量 / 储量数据
## 四、价格走势
## 五、风险提示
## 六、引用来源
## 七、数据缺口
```

The brief body is Chinese and does not include `[ok]` or chat-style prefixes.

## Quick Start

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
make brief
make console
```

Open `http://localhost:8002`.

Docker:

```bash
docker compose up --build
```

## Model Configuration

The app reads model settings from environment variables only. Do not commit real keys.

```bash
export MODEL_API_KEY=your_key
export MODEL_BASE_URL=https://api.deepseek.com
export MODEL_NAME=deepseek-v4-pro
export MODEL_THINKING_ENABLED=0
export MODEL_REASONING_EFFORT=medium
export MODEL_MAX_TOKENS=1800
export MODEL_KEY_PASSPHRASE=your_local_decryption_passphrase
```

When `MODEL_API_KEY` is present, the Brief Synthesizer uses the configured OpenAI-compatible chat endpoint. The example disables thinking with `MODEL_THINKING_ENABLED=0` for stable demo latency; set it to `1` only when you explicitly want DeepSeek V4 Pro thinking output. Without a key, the deterministic Chinese template keeps the demo runnable.

`config/model_api_key.enc.json` may be committed because it contains only the encrypted DeepSeek key. Runtime uses `MODEL_API_KEY` first; if it is empty, it decrypts this file with `MODEL_KEY_PASSPHRASE`.

## API Example

```bash
curl -s http://localhost:8002/brief \
  -H 'content-type: application/json' \
  -d '{"prompt":"给我生成一份关于 Indonesia nickel 的今日简报"}' | jq
```

Stable response fields include `status`, `warnings`, `source_mode`, `elapsed_ms`, `data_quality`, `intent`, `markdown` and `workflow_trace`.

## QA And Packaging

```bash
make test
make qa
make package
```

`make qa` runs multi-topic brief cases including Pilbara lithium, Peru copper, Indonesia nickel, China rare earth, DRC cobalt, iron ore, zinc, gold, uranium and graphite. Fresh QA artifacts are written under `outputs/generated/` by default; set `QA_UPDATE_TRACKED_REPORTS=1` only when intentionally refreshing the checked-in report snapshots. `make package` creates `/Users/Zhuanz/Desktop/02-mining-rights-daily-agent-tool.zip`.

## MCP Client Config

`mcp-config.json` is included for Claude Desktop / Cursor-style MCP clients. Adjust absolute paths if the project is moved.

## Boundaries

This is a local mining brief-generation tool, not a production data room or financial-advice product. For production use, connect the workflow to governed enterprise data and review outputs through the normal compliance process.

# VisualMade Remote MCP Server (`ai.visualmade/mcp`)

Official documentation and client configuration for the **[VisualMade](https://visualmade.ai/en)** hosted Streamable HTTP Model Context Protocol (MCP) server (`https://visualmade.ai/mcp`).

Connect Claude, Cursor, ChatGPT Developer Mode, VS Code, or custom MCP agents to **42+ runnable image and video models across 18 model families** with **OAuth 2.1 + PKCE**, **two-phase upfront USD/RUB quoting**, and **per-connection spend limits**.

- **Remote Endpoint (Streamable HTTP):** `https://visualmade.ai/mcp`
- **Official MCP Registry:** [`ai.visualmade/mcp` (v2.0.1)](https://registry.modelcontextprotocol.io/v0.1/servers/ai.visualmade%2Fmcp/versions/latest)
- **Developer Docs (EN / RU):** [visualmade.ai/en/developers/mcp](https://visualmade.ai/en/developers/mcp) · [visualmade.ai/developers/mcp](https://visualmade.ai/developers/mcp)
- **Live Pricing Table & JSON Feed:** [visualmade.ai/en/pricing](https://visualmade.ai/en/pricing) · [visualmade.ai/pricing.json](https://visualmade.ai/pricing.json)
- **Machine-Readable Catalog (`llms.txt`):** [visualmade.ai/llms.txt](https://visualmade.ai/llms.txt) · [visualmade.ai/llms-full.txt](https://visualmade.ai/llms-full.txt)

---

## Quickstart (Claude Desktop, Cursor, VS Code, ChatGPT)

Add the remote Streamable HTTP endpoint to your MCP client configuration:

```json
{
  "mcpServers": {
    "visualmade": {
      "type": "http",
      "url": "https://visualmade.ai/mcp"
    }
  }
}
```

On first connection, your MCP client discovers `/.well-known/oauth-protected-resource` and `/.well-known/oauth-authorization-server` (RFC 9728), runs **OAuth 2.1 Authorization Code + PKCE (`S256`)** with Dynamic Client Registration, and lets you configure a dedicated **spend limit (`USD`)** and **confirmation mode (`manual` or `auto`)** for that specific agent connection.

---

## Tool Surface & Two-Phase Spend Safety

Autonomous agents can retry failed tool calls dozens of times. Instead of exposing a single unrestricted `generate()` tool that could drain a wallet in a retry loop, `ai.visualmade/mcp` separates quoting from execution across **5 tools**:

| Tool | Scope | Description | Bills Wallet? |
| --- | --- | --- | --- |
| `list_models` | `mcp:read` | Lists all active image & video models, valid resolutions, durations, reference image limits, and exact USD prices | No |
| `get_balance` | `mcp:read` | Returns non-expiring wallet balance plus this connection's `chargedMinor`, `reservedMinor`, and remaining budget cap | No |
| `prepare_generation` | `mcp:generate` | Validates model, configuration, and prompt idempotently via `prepareKey`, returning a locked `Quote` (`priceVersion`) and `intentId` | No |
| `submit_generation` | `mcp:generate` | Executes a prepared `intentId`. In `manual` mode returns `confirmation_required` with a browser approval URL; in `auto` mode atomically reserves funds within the connection's cap | Yes (released automatically on confirmed upstream failure) |
| `get_generation` | `mcp:read` | Polls task status (`queued`, `running`, `succeeded`, `failed`), ledger state (`reserved`, `charged`, `released`), and output media URLs | No |

---

## Supported Model Families (Pay-Per-Run)

Full interactive matrix and live prices: **[visualmade.ai/models](https://visualmade.ai/models)** ([EN catalog](https://visualmade.ai/en/models)).

- **Image Generation & Editing (1K–8K, up to 14 reference images):**
  - [Nano Banana 3](https://visualmade.ai/en/models/nano-banana-3) & [Nano Banana Pro](https://visualmade.ai/en/models/nano-banana-pro) — from `$0.04` / run
  - [GPT Image 2.6 Flare](https://visualmade.ai/en/models/gpt-image-2.6-flare) & GPT Image 2 / 2.5 — from `$0.01–$0.07` / run (verified Cyrillic & Latin banner typography)
  - [Seedream 5.5](https://visualmade.ai/en/models/seedream-5.5) — from `$0.04` / run
  - [Kling Image 4.0](https://visualmade.ai/en/models/kling-image-4.0), [Midjourney](https://visualmade.ai/en/models/midjourney), Grok Imagine Image 2.0, Muse Image, NovelAI Diffusion V5
- **Video Generation with Native Audio (480P–4K, first/last frame & motion reference):**
  - [Seedance 2.6](https://visualmade.ai/en/models/seedance-2.6), [Seedance 2.6 Flash](https://visualmade.ai/en/models/seedance-2.6-flash), & Seedance 2.5 — from `$0.20–$1.38` / run
  - [Kling 4.5 Preview](https://visualmade.ai/en/models/kling-4.5-preview) & [Kling 4.0](https://visualmade.ai/en/models/kling-4.0) — from `$0.29` / run
  - [PixVerse V7](https://visualmade.ai/en/models/pixverse-v7) — from `$0.23` / run
  - Gemini Omni 1.2 Flash, Wan 3.0 / HappyWan, MiniMax H3 / H3 Lite (from `$0.04`), Grok Imagine Video 1.5, Muse Video, MAGI-2

---

## Try & Inspect on Glama

You can inspect the `ai.visualmade/mcp` connector listing on Glama:
- **Glama Connector Page:** [glama.ai/mcp/connectors/ai.visualmade/mcp](https://glama.ai/mcp/connectors/ai.visualmade/mcp) — browse connector metadata, OAuth capabilities, and tool definitions.
- **Online Testing:** test the Streamable HTTP handshake and OAuth 2.1 flow interactively using the [Glama MCP Inspector](https://glama.ai/mcp/inspector).

---

## На русском языке — VisualMade Studio, Telegram и MCP

**[VisualMade](https://visualmade.ai/)** объединяет веб-студию, Telegram-бота [@visualmade_ai](https://visualmade.ai/telegram-bot) и удалённый [MCP-сервер для разработчиков](https://visualmade.ai/developers/mcp) на едином несгораемом балансе с оплатой за каждый фактический запуск:

- **Каталог 18 семейств нейросетей (без VPN из РФ):** [visualmade.ai/models](https://visualmade.ai/models) — включая [Nano Banana 3 (Нано Банана 3)](https://visualmade.ai/models/nano-banana-3), [Seedance 2.6 (Сиданс 2.6)](https://visualmade.ai/models/seedance-2.6), [Seedance 2.6 Flash](https://visualmade.ai/models/seedance-2.6-flash), [Kling 4.5 Preview (Клинг 4.5)](https://visualmade.ai/models/kling-4.5-preview) и [PixVerse V7](https://visualmade.ai/models/pixverse-v7).
- **Готовые коммерческие сценарии:** [рекламные баннеры с читаемой кириллицей](https://visualmade.ai/tools/ad-creatives), [карточки товаров для Wildberries и Ozon](https://visualmade.ai/tools/wildberries-ozon-cards), [ИИ-фотосессия по селфи](https://visualmade.ai/tools/ai-photoshoot).
- **Прозрачный прайс и пополнение:** [visualmade.ai/pricing](https://visualmade.ai/pricing) — карты банков РФ и СБП (пополнение кошелька от `300 ₽`, каждая генерация тарифицируется отдельно от `~1–4 ₽` за фото), Telegram Stars и криптовалюта (`USDT`, `USDC`, `BTC`, `ETH`).

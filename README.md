# Contivo 精算师 · 保险监管制度 MCP 服务

《精算制度汇编 5.0》225 份中国保险监管文件（13 个板块）的检索与原文服务。
给任何支持 MCP 的 AI 装上监管知识：一行配置接入。

- **MCP 端点**（Streamable HTTP，无鉴权，只读）：`https://contivo-actuary.supersubject.ai/mcp`
- **接入说明页**：https://contivo-actuary.supersubject.ai/
- **直接问答**：https://contivo-actuary.supersubject.ai/chat
- **机器可读元数据**：`/server.json`、`/llms.txt`

## 接入

Claude Desktop / Claude Code / Cursor / Kimi Code / OpenCode / Cline（JSON）：

```json
{
  "mcpServers": {
    "contivo-actuary": {
      "url": "https://contivo-actuary.supersubject.ai/mcp"
    }
  }
}
```

Codex CLI（TOML，`~/.codex/config.toml`）：

```toml
[mcp_servers.contivo-actuary]
url = "https://contivo-actuary.supersubject.ai/mcp"
```

命令行：

```bash
claude mcp add --transport http contivo-actuary https://contivo-actuary.supersubject.ai/mcp
```

平台控制台（智谱 GLM、Kimi、扣子 Coze、Dify、ChatGPT、腾讯 WorkBuddy、阿里百炼等）
填同一个地址即可，传输方式选 Streamable HTTP / HTTP。

## 工具

| 工具 | 作用 |
|---|---|
| `search_rules` | 按关键词返回最相关的监管文件，含编号、文号、要点、关键数字、效力状态 |
| `get_rule` | 取指定编号文件的完整内容（可含正文全文） |
| `list_sections` | 13 个板块的编号映射（A 精算规定 … M 其他）与速查提示 |
| `list_new_rules_2025_2026` | 2025–2026 年重点新规清单与关键数据线 |
| `citation_policy` | 引用纪律：哪些字段已核对、哪些必须回官方原文复核 |

## 已铺开的入口

公网聊天页、智谱 GLM managed agent、MiniMax 技能 / 插件 / MiniApp、本 MCP 端点。

官方 MCP Registry：`ai.supersubject/contivo-actuary`
Glama 收录页：https://glama.ai/mcp/servers/ai.supersubject/contivo-actuary

[![Contivo Actuary MCP connector](https://glama.ai/mcp/connectors/ai.supersubject/contivo-actuary/badges/score.svg)](https://glama.ai/mcp/connectors/ai.supersubject/contivo-actuary)
[![Listed on AllMCPs](https://allmcps.com/api/badge/contivo-actuary?style=shield)](https://allmcps.com/mcp/contivo-actuary)

## 引用纪律

本库为**二手排版**（来源站点自述 AI 排版未核对）。引用条款号、发文字号、比例、日期前，
必须回金融监管总局官网或中国政府网政策库核对原文；拿不到原文须在输出中注明「未经官方原文复核」。

数据源：精算后花园《精算制度汇编 5.0》，快照 2026-10-27，225 份文件 / 147 万字 / 1473 个检索块。

## License

MIT

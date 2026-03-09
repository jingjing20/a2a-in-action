## 项目是什么

**a2a-in-action** 是围绕 **Google A2A（Agent-to-Agent）协议** 的示例代码库，用来演示「多 Agent 之间用统一 HTTP/JSON-RPC 协议通信」。和极客时间专栏配套，但核心是 A2A 的 sample 实现。

---

## 目录与职责

| 目录 | 作用 |
|------|------|
| **common/** | 协议层：`A2AServer`（Starlette）、`A2AClient`（httpx）、`types.py`（Task/Message/Part/AgentCard 等 Pydantic 模型）。所有 Agent 和 Host 都依赖这一套。 |
| **agents/** | 多种框架的 A2A Agent 实现，每个都是一个独立 A2A 服务（不同端口）。 |
| **hosts/** | 使用 `A2AClient` 的调用方：CLI、multiagent（编排 Agent）。 |
| **demo/ui/** | 基于 Mesop 的 Web UI，连到 multiagent host，可视化多 Agent 对话、任务状态、Agent 卡片。 |
| **mcp+a2a/** | MCP 与 A2A 结合的示例（如 `OpenAIEnhancedAgent` 继承 `A2AServer`）。 |

---

## 协议要点（common）

- **传输**：HTTP POST + JSON-RPC 2.0，流式用 SSE。
- **方法**：`tasks/send`、`tasks/sendSubscribe`、`tasks/cancel`、`tasks/get`、push 通知等；发现用 `GET /.well-known/agent.json`（AgentCard）。
- **数据模型**：`Message`（role + parts）、`Part`（text/file/data）、`Task`、`TaskStatus`、`Artifact` 等，见 `common/types.py`。

---

## Agents 一览

- **langgraph** / **langgraph_zh**：工具调用、多轮、流式
- **crewai** / **crewai_zh**：图像生成等
- **llama_index_file_chat** / **llama_index_file_chat_zh**：文件解析 + 对话
- **semantickernel**：旅行助手
- **google_adk**：报销单（多轮、webform）
- **ag2**：MCP + A2A，仅支持 `tasks/sendSubscribe`
- **marvin**：联系人抽取
- **mindsdb**：数据库问答（Gemini + MindsDB）
- **ag2**：AG2 框架的 MCP Agent 暴露为 A2A

---

## 技术栈与运行

- **Python ≥3.11**，包管理用 **uv**，根目录 `pyproject.toml` 用 workspace 把各 agent/host 子项目列成 members。
- 运行方式：先起一个或多个 agent（如 `cd agents/langgraph && uv run .`），再起一个 host（如 `cd hosts/cli && uv run .` 或跑 demo UI）。
- **demo/ui**：Mesop + FastAPI，需要 **Google API Key**（或 Vertex AI），可配合 `.env`。

---

## 小结

项目 = **A2A 协议公共层（common）** + **多框架 Agent 实现（agents）** + **CLI/编排 Host（hosts）** + **多 Agent 对话的 Web 演示（demo/ui）** + **MCP+A2A 示例（mcp+a2a）**。要改/扩协议或加新 Agent，主要动 `common` 和对应 `agents/xxx`；要改 UI 或编排逻辑，看 `demo/ui` 和 `hosts/multiagent`。
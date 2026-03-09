## 1. 包管理工具：已安装 uv

- **安装位置**：`~/.local/bin/uv`
- **使用前**：把 uv 加入 PATH（二选一）：
  - 当前终端：`source $HOME/.local/bin/env`（zsh）
  - 长期生效：在 `~/.zshrc` 里加一行：`export PATH="$HOME/.local/bin:$PATH"`
- **验证**：`uv --version` 能输出版本即可。

---

## 2. 依赖安装情况

- **根项目**：在仓库根目录执行过 `uv sync`，已创建 `.venv` 并安装根项目 + dev 依赖（含 pytest、ruff）。
- **各 Agent / Host**：以 **workspace 子项目** 存在，不在一开始全量安装。进入对应目录再执行 `uv sync` 或 `uv run .` 时会按需解析并安装该子项目依赖。
- **建议**：要跑哪个 agent，就进哪个目录再装，例如：
  - `cd agents/langgraph && uv sync && uv run .`
  - `cd hosts/cli && uv sync && uv run .`

---

## 3. 环境变量（按用途）


| 用途                  | 变量                                   | 必填                                 | 说明                                          |
| ------------------- | ------------------------------------ | ---------------------------------- | ------------------------------------------- |
| **Google / Gemini** | `GOOGLE_API_KEY`                     | 多数 Agent + Demo UI 用 API Key 时必填   | 不用 Vertex 时必填                               |
|                     | `GOOGLE_GENAI_USE_VERTEXAI`          | 否                                  | 用 Vertex AI 时设为 `TRUE`，可不填 `GOOGLE_API_KEY` |
| **Demo Web UI**     | `A2A_UI_HOST`                        | 否                                  | 默认 `0.0.0.0`                                |
|                     | `A2A_UI_PORT`                        | 否                                  | 默认 `12000`                                  |
|                     | `DEBUG_MODE`                         | 否                                  | 设为 `true` 开 debug                           |
|                     | `A2A_HOST`                           | 否                                  | Host 类型，如 `ADK`                             |
| **LlamaIndex 文件聊天** | `LLAMA_CLOUD_API_KEY`                | 跑该 agent 时必填                       | LlamaParse 等                                |
| **OpenAI 系**        | `OPENAI_API_KEY`                     | Semantic Kernel / AG2 / mcp+a2a 必填 | 跑这些 agent 时需要                               |
|                     | `OPENAI_CHAT_MODEL_ID`               | 否                                  | 默认 `gpt-4.1`（Semantic Kernel）               |
| **MindsDB**         | `MINDS_API_KEY`                      | 跑 MindsDB agent 时必填                |                                             |
|                     | `MIND_NAME`                          | 否                                  | 模型名等                                        |
| **mcp+a2a 示例**      | `OPENWEATHER_API_KEY`、`AMAP_API_KEY` | 用对应能力时填                            | 天气 / 高德                                     |
| **CrewAI 部分示例**     | `DEEPSEEK_API_KEY`                   | 仅 01_CrewAI_Simple 等用 DeepSeek 时   | 非通用                                         |


项目里多处用 `python-dotenv` 的 `load_dotenv()`，会读**项目根目录或当前工作目录下的 `.env`**。

已在仓库根目录加 `**.env.example**`，你复制成 `.env` 并按需填值即可：

```bash
cp .env.example .env
# 编辑 .env，至少填你要跑的 agent 需要的变量（如 GOOGLE_API_KEY）
```

---

## 4. 最小可运行示例

只跑 **LangGraph agent + CLI host** 时：

1. 在项目根建 `.env`，写上 `GOOGLE_API_KEY=你的key`。
2. 终端 1：`cd agents/langgraph && uv run .`
3. 终端 2：`cd hosts/cli && uv run .`（按提示输入 agent 的 URL，例如 `http://localhost:8xxx`，以 langgraph 的 README 为准）。

跑 **Demo Web UI** 时除了 `GOOGLE_API_KEY`（或 Vertex 配置），无需额外环境变量即可启动；若要连具体 A2A host/agent，再按文档设 `A2A_HOST` 等。
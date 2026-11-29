# Desktop Agent

![version](https://img.shields.io/badge/version-v1.3-blue) ![python](https://img.shields.io/badge/python-3.11%2B-green) ![tests](https://img.shields.io/badge/tests-40%2B%20passing-brightgreen) ![license](https://img.shields.io/badge/ui-%E4%B8%89%E6%A0%8F%E6%A1%8C%E9%9D%A2-orange)

一个能双击打开的桌面编程智能体：左边文件树，中间代码与 diff，右边对话。
后端是一个循环（决策 → 动作 → 观察），工具只有四个：`read` / `write` / `edit` / `bash`，
另外通过 MCP 接一个独立进程的 `notes` server。

## ✨ 核心亮点

- **双击即用** —— PyInstaller 打包，`DesktopAgent.exe` 双击出窗口，不依赖 Python 环境
- **最小工具面** —— 只给模型 4 个工具：工具越少，模型选错的概率越低；`bash` 一个顶 N 个专用工具
- **能力可插拔** —— MCP 协议接入外部服务（自带一个手写的笔记 server），核心代码零改动
- **崩溃续跑** —— 每步落盘，进程被强杀后重启自动从断点继续，不重放已完成步骤
- **全程可审计** —— 每个工具调用是一张卡片，会话每步落盘，杜绝"凭空汇报"
- **双前端** —— 桌面窗口与微信小程序共用同一个 WebSocket 后端
- **40+ 项测试** —— 工具行为、护栏、崩溃续跑端到端全覆盖

## 版本演进

| 版本 | 里程碑 | 核心内容 |
|------|--------|----------|
| `v1.0.0` | 桌面版 | agent 循环 + 四工具 + 三栏界面 + 打包 |
| `v1.1` | 技能系统 | 技能目录常驻、按需注入（披露比 5.91） |
| `v1.2` | 定制层 | AGENTS.md 双层注入、安全 hook（拦截+替代方案）、只读 reviewer |
| `v1.3` | 常驻能力 | 每步落盘、崩溃续跑（端到端测试验证）、完成通知 |

## 小组分工

| 成员 | 基础模块（v1.0） | 增量模块（v1.1–v1.3） |
|------|------------------|----------------------|
| 魏乐文 | 工具层 `agent/tools.py` | 技能系统 `agent/skills.py`、`skills/` |
| 庄卓 | MCP `agent/mcp_client.py`、`mcp_servers/` | 定制层 `agent/custom.py`、`hooks.py`、`reviewer.py` |
| 王馨悦 | 桌面界面 `ui/` | 微信小程序 `miniprogram/` |
| 凤咏婧 | 打包+持久化 `build.spec`、`SessionStore` | 常驻能力 `agent/loop.py`、`report.py` |

测试、文档、演示准备由全组共同完成。

## 架构一览

```
┌─────────────┐   WebSocket    ┌──────────────────────────────┐
│  桌面窗口 ui/ │ ◀──────────▶ │  后端 FastAPI + Agent 循环     │
│  微信小程序   │   事件流       │  loop → llm → tools → 落盘    │
└─────────────┘                └──────────────┬───────────────┘
                                              │ MCP 协议（独立子进程）
                                    ┌─────────▼─────────┐
                                    │ notes server      │
                                    │ 存/搜/列 笔记       │
                                    └───────────────────┘
```

![主界面](docs/screenshots/main.png)

## 三步启动

```bash
python -m venv .venv
.venv\Scripts\activate          # macOS / Linux: source .venv/bin/activate
pip install -r requirements.txt
copy .env.example .env          # 填入 OPENAI_API_KEY（任何 OpenAI 兼容服务都行）
python app.py
```

窗口会自己弹出，不需要打开浏览器、不需要记端口。

没有 API Key 也能先看效果：

```bash
python app.py --mock
```

`--mock` 用脚本化的假模型触发同一条工具链（读文件 → 唯一性报错 → 补上下文重试 → 跑测试），
用来验证界面、事件流和工具，不消耗 token。

## 界面

- **左：资源管理器** —— 点文件在中间打开，目录可展开。
- **中：代码 / 变更** —— 代码带行号；「变更」标签显示最近一次 `edit` / `write` 的 unified diff。
- **右：对话** —— 每次工具调用是一张卡片：名称、参数、耗时、输出；失败标红并自动展开；
  运行中可以直接点「停止」，循环会在当前工具结束后退出，不会留下半截状态。

## 四个工具

| 工具 | 参数 | 关键设计 |
|------|------|----------|
| `read` | `path, offset, limit` | 带行号分页；读不完会告诉模型「还有 N 行」；图片走多模态内容块 |
| `write` | `path, content` | 自动建父目录；临时文件 + `os.replace` 原子写；回报行数变化 |
| `edit` | `path, old, new` | 精确匹配 + 唯一性校验，出现 2 次直接报错并给出命中行；匹配不上时给最接近的行 |
| `bash` | `command, timeout` | stdout / stderr / exit_code 一并返回；超时杀进程树；输出截断保留首尾 |

`edit` 是四个里最需要想清楚的：它拒绝猜、拒绝模糊匹配、拒绝整文件重写 ——
所以模型改一个字符不会导致整个文件重排。

## MCP

`mcp.json` 里声明 server，启动时连上、列出工具、合并进同一张工具表（名字加 `mcp__<server>__` 前缀）：

```json
{
  "servers": {
    "notes": { "command": "python", "args": ["mcp_servers/notes_server/server.py"] }
  }
}
```

`mcp_servers/notes_server/` 是一个独立的 FastMCP server，提供 `save_note` / `search_notes` / `list_notes`。
它跑在自己的进程里，桌面端只是个客户端 —— 同一个 server 也能被 Cursor、Claude Code 直接接走。

## 三道护栏

- **步数**：默认 20 步（`AGENT_MAX_STEPS`），到顶就停并告诉用户。
- **时间**：单步 180s（`AGENT_STEP_TIMEOUT`）；`bash` 自己还有超时，超时用 `taskkill /T` 杀进程树。
- **预算**：消息总量超过 `context_budget_chars` 时压缩中间的工具输出，只保留开头和最近 8 条。

中断是第三道护栏的入口：点「停止」只设置一个事件，循环在下一个检查点退出，工具结果照常落库。

## 目录

```
desktop-agent/
├── app.py                 入口：uvicorn 线程 + pywebview 窗口
├── agent/
│   ├── loop.py            循环、护栏、上下文压缩、会话持久化
│   ├── llm.py             OpenAI 兼容流式客户端（含 mock）
│   ├── tools.py           四个工具
│   ├── mcp_client.py      MCP 客户端（独立 task + 队列）
│   └── config.py          配置与 .env
├── server/api.py          FastAPI + WebSocket 事件流
├── ui/                    三栏界面（原生 JS，无构建步骤）
├── mcp_servers/notes_server/   独立的 MCP server
├── tests/                 工具行为测试
└── docs/                  build.md / trace.md / screenshots
```

## 打包

```bash
pyinstaller build.spec
```

产物在 `dist/DesktopAgent/`，双击 `DesktopAgent.exe` 出窗口。
细节与两个必踩的坑（`sys._MEIPASS`、可写目录）见 [docs/build.md](docs/build.md)。

## 开发

```bash
python app.py --headless --port 8756   # 只起后端
pytest                                  # 工具测试
```

后端起来后，`http://127.0.0.1:8756/` 也能用浏览器调试前端 —— 只是正式交付走的是桌面窗口。

## 常见问题

**双击 exe 没反应 / 窗口闪退？**
看日志：`%USERPROFILE%\.desktop-agent\app.log`（打包后没有控制台，一切信息都在这里）。

**端口被占用？**
默认自动找空闲端口（8756 起）。指定端口被占时会启动失败，换个 `--port` 即可。

**Windows Defender 提示未知发布者？**
PyInstaller 打包没有代码签名，属正常提示。点「更多信息 → 仍要运行」，或自己从源码 `pyinstaller build.spec` 打一个。

**想换模型服务商？**
右上角「设置」里改 Base URL 和模型名即可，任何 OpenAI 兼容接口都行（DeepSeek / 百炼 / Moonshot…）。Key 只写本机 `%USERPROFILE%\.desktop-agent\config.json`，不进仓库、不进前端。

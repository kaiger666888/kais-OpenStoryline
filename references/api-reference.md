# kais-OpenStoryline - References

## API 接口速查

Base URL: `http://127.0.0.1:7860`

| 方法 | 路径 | 功能 |
|------|------|------|
| POST | `/api/sessions` | 创建新会话 |
| GET | `/api/sessions/{sid}` | 获取会话状态 |
| POST | `/api/sessions/{sid}/clear` | 清空会话历史 |
| POST | `/api/sessions/{sid}/cancel` | 取消当前执行 |
| POST | `/api/sessions/{sid}/media` | 上传素材（multipart） |
| POST | `/api/sessions/{sid}/media/init` | 分片上传初始化 |
| POST | `/api/sessions/{sid}/media/{uid}/chunk` | 分片上传 |
| POST | `/api/sessions/{sid}/media/{uid}/complete` | 分片上传完成 |
| POST | `/api/sessions/{sid}/media/{uid}/cancel` | 取消分片上传 |
| GET | `/api/sessions/{sid}/media/{mid}/thumb` | 获取缩略图 |
| GET | `/api/sessions/{sid}/media/{mid}/file` | 下载原文件 |
| WS | `/ws/sessions/{sid}/chat` | WebSocket 剪辑对话 |
| GET | `/api/meta/tts` | TTS provider 配置 schema |
| GET | `/api/meta/ai_transition` | AI转场 provider 配置 schema |

## WebSocket 协议

连接后先接收 `session.snapshot` 消息，然后发送：

```json
{"type": "chat.send", "data": {"text": "剪辑需求", "lang": "zh"}}
```

接收消息类型：
- `chat.user` — 用户消息回显
- `assistant.start/delta/flush/end` — 助手回复流
- `tool.progress` — 工具调用进度
- `error` — 错误

## 目录结构

```
FireRed-OpenStoryline/
├── config.toml          # 配置文件
├── run.sh               # 一键启动脚本
├── agent_fastapi.py     # FastAPI Web 服务
├── cli.py               # CLI 交互模式
├── src/open_storyline/
│   ├── agent.py         # LangChain Agent 构建
│   ├── config.py        # 配置加载
│   ├── mcp/server.py    # MCP Server
│   ├── nodes/core_nodes/ # 剪辑节点
│   └── skills/          # 技能系统
├── outputs/             # 输出目录（session 隔离）
├── resource/            # BGM、字体、TTS 配置
├── .storyline/          # 模型缓存、MCP 缓存
└── .claude/skills/      # Claude Code/OpenClaw Skills
```

## 节点清单

| 节点 | 功能 |
|------|------|
| LoadMediaNode | 加载素材 |
| SearchMediaNode | Pexels 素材搜索 |
| SplitShotsNode | 镜头分割 |
| LocalASRNode | 语音识别 |
| SpeechRoughCutNode | 口播粗剪 |
| UnderstandClipsNode | 画面理解 |
| FilterClipsNode | 素材筛选 |
| GroupClipsNode | 镜头分组 |
| GenerateScriptNode | 文案生成 |
| ScriptTemplateRecomendation | 文案模板推荐 |
| GenerateVoiceoverNode | 配音生成 |
| SelectBGMNode | BGM 选择 |
| RecommendTransitionNode | 转场推荐 |
| RecommendTextNode | 字体推荐 |
| PlanTimelineProNode | 时间线编排 |
| PlanTimelineAITransitionNode | AI转场时间线 |
| GenerateAITransitionNode | AI 转场生成 |
| RenderVideoNode | 视频渲染 |

## TTS Provider 配置

在 config.toml 的 `[generate_voiceover]` 段配置（三选一）：

- **302.AI**: `base_url` + `api_key`
- **字节跳动**: `uid` + `appid` + `access_token`
- **MiniMax**: `base_url` + `api_key`

## AI 转场 Provider 配置

在 config.toml 的 `[generate_ai_transition]` 段配置（二选一）：

- **阿里万相**: `model_name` + `api_key`
- **MiniMax 海螺**: `model_name` + `api_key`

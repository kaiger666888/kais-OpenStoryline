---
name: kais-OpenStoryline
version: 1.0.0
description: "智能视频剪辑 Agent 控制。通过 FireRed-OpenStoryline 的 FastAPI 接口，完成素材上传、多轮对话剪辑、视频渲染和二次编辑。触发词：剪视频, 用OpenStoryline剪辑, 视频剪辑, AI剪辑, 智能剪辑, OpenStoryline, start storyline, edit video, clip video, 帮我剪个视频, 做个vlog, 生成剪辑, 视频制作, 口播剪辑, 种草视频, AI视频剪辑, 剪辑助手, 视频创作"
---

# kais-OpenStoryline

通过 OpenClaw Agent 控制 FireRed-OpenStoryline 进行智能化视频剪辑。

## 前置条件

<!-- FREEDOM:low -->

### 环境检查（每次执行前）

```bash
# 1. 确认仓库存在
ls /home/kai/workspace/FireRed-OpenStoryline/config.toml

# 2. 确认 conda 环境（或 venv）
conda activate storyline && python -c "import open_storyline; print('OK')"

# 3. 确认没有残留进程占用端口
lsof -i :7860 2>/dev/null && echo "PORT 7860 IN USE" || echo "PORT 7860 FREE"
```

如果环境不存在，先执行 `openstoryline-install` skill 安装流程。

### 配置检查

`config.toml` 中以下 6 个字段必须有值（位于仓库内 scripts/ 目录）：

- `[llm].model` / `[llm].base_url` / `[llm].api_key`
- `[vlm].model` / `[vlm].base_url` / `[vlm].api_key`

检查方法：
```bash
cd /home/kai/workspace/FireRed-OpenStoryline && conda activate storyline && \
  python scripts/update_config.py --config ./config.toml --get llm.model && \
  python scripts/update_config.py --config ./config.toml --get vlm.model
```

如果为空，向用户询问 LLM/VLM 的 model、base_url、api_key，然后写入（工具脚本位于仓库 scripts/ 目录）：
```bash
cd /home/kai/workspace/FireRed-OpenStoryline && conda activate storyline && \
  python scripts/update_config.py --config ./config.toml --set llm.model="<model>" && \
  python scripts/update_config.py --config ./config.toml --set llm.base_url="<url>" && \
  python scripts/update_config.py --config ./config.toml --set llm.api_key="<key>"
```

## 核心流程

### Phase 1: 启动服务

<!-- FREEDOM:low -->
**必须按长驻进程方式启动两个服务，使用 exec + pty，不要用 timeout/sleep/grep 截断。**

**定义常量**（后续命令引用）：
- `REPO_ROOT` = `/home/kai/workspace/FireRed-OpenStoryline`
- `WEB_PORT` = `7860`（默认）
- `MCP_PORT` 从 config.toml 的 `local_mcp_server.port` 读取（默认 8001）

#### 1.1 启动 MCP Server

```bash
cd /home/kai/workspace/FireRed-OpenStoryline && conda activate storyline && \
  PYTHONPATH=src python -m open_storyline.mcp.server
```

**成功标志**：日志中出现 `Uvicorn running on http://127.0.0.1:<MCP_PORT>`

**MCP 启动可能需要 1-3 分钟，耐心等待。**

#### 1.2 启动 Web 服务

```bash
cd /home/kai/workspace/FireRed-OpenStoryline && conda activate storyline && \
  uvicorn agent_fastapi:app --host 127.0.0.1 --port 7860
```

**成功标志**：`Uvicorn running on http://127.0.0.1:7860`

#### 1.3 服务健康检查

```bash
curl -s http://127.0.0.1:7860/ | head -5
```

如果端口冲突，换端口：将 `7860` 改为 `7861` 或其他空闲端口。

### Phase 2: 创建会话 & 上传素材

#### 2.1 创建 Session

```bash
SESSION_ID=$(curl -s -X POST http://127.0.0.1:7860/api/sessions | python3 -c "import sys,json; print(json.load(sys.stdin)['session_id'])")
echo "SESSION_ID=$SESSION_ID"
```

**`SESSION_ID` 必须保存，后续所有操作都依赖它。**

#### 2.2 上传素材

**小文件（<500MB）直接 curl：**
```bash
curl -s -X POST "http://127.0.0.1:7860/api/sessions/$SESSION_ID/media" \
  -F "files=@/path/to/video1.mp4" \
  -F "files=@/path/to/image1.jpg"
```

**大文件（>500MB）直接拷贝到 media 目录：**
```bash
cp /path/to/large_video.mp4 /home/kai/workspace/FireRed-OpenStoryline/outputs/$SESSION_ID/media/
```

#### 2.3 验证素材

```bash
curl -s "http://127.0.0.1:7860/api/sessions/$SESSION_ID" | python3 -c "
import sys,json
d=json.load(sys.stdin)
print(f'Media count: {len(d.get(\"load_media\",{}))}')
print(f'Pending: {len(d.get(\"pending_media\",[]))}')
"
```

### Phase 3: 剪辑对话

<!-- FREEDOM:low -->
**使用 bridge 脚本进行对话。bridge 脚本位于 OpenStoryline 仓库的 `.claude/skills/openstoryline-use/scripts/` 目录下。**

```bash
cd /home/kai/workspace/FireRed-OpenStoryline && conda activate storyline && \
  python .claude/skills/openstoryline-use/scripts/bridge_openstoryline.py \
    --session-id "$SESSION_ID" \
    --base-url http://127.0.0.1:7860 \
    --prompt "<用户的剪辑需求>" \
    --lang "zh" \
    --timeout 1800
```

**prompt 示例**：
- `"剪一个小红书风格的种草视频"`
- `"用这些素材做一个旅行Vlog，风格轻松愉快"`
- `"把视频剪成口播短视频，自动去除废话"`
- `"制作一个年终总结视频"`

#### 3.1 观察进度

剪辑可能需要 3-15 分钟，取决于素材量和功能（文案生成、配音、渲染等）。

**正确的做法**：
1. 用 `process poll` 观察 bridge 进程输出
2. 同时用 `process log` 观察 Web 服务日志（uvicorn 进程）
3. 常见节点进度：`load_media` → `split_shots` → `understand_clips` → `filter_clips` → `group_clips` → `generate_script` → `generate_voiceover` → `select_bgm` → `plan_timeline` → `render_video`
4. 只要日志在推进就继续等待

**错误判断**：
- ❌ "上一条消息尚未完成" → 等待，不要新建 session
- ❌ bridge 卡住但 Web 日志不动超过 5 分钟 → 可能卡住，考虑 cancel

### Phase 4: 验证产出 & 二次编辑

#### 4.1 查找输出视频

```bash
find /home/kai/workspace/FireRed-OpenStoryline/outputs/$SESSION_ID -name "output_*.mp4" -type f
```

有 `output_*.mp4` 即视为剪辑成功。检查文件大小确认不是空文件：
```bash
ls -lh $(find /home/kai/workspace/FireRed-OpenStoryline/outputs/$SESSION_ID -name "output_*.mp4" -type f | tail -1)
```

#### 4.2 发送视频给用户

将最终视频路径发送给用户，发送视频文件本身。

#### 4.3 二次编辑

**复用同一个 SESSION_ID，不要创建新 session。**

```bash
cd /home/kai/workspace/FireRed-OpenStoryline && conda activate storyline && \
  python .claude/skills/openstoryline-use/scripts/bridge_openstoryline.py \
    --session-id "$SESSION_ID" \
    --base-url http://127.0.0.1:7860 \
    --prompt "<修改指令>" \
    --timeout 1800
```

**二次编辑示例**：
- `"把BGM换成更欢快的"`
- `"文案改得更简洁"`
- `"去掉第3个片段"`
- `"字体换成手写体"`
- `"重新渲染，分辨率改为1080p"`

每次二次编辑后，重新执行 4.1 查找新的 output_*.mp4。

### Phase 5: 清理

用户明确要求停止时，终止服务进程：
```bash
# 通过 process kill 终止 uvicorn 和 MCP server 进程
```

## 特殊功能

### AI 转场（需额外配置）

config.toml 中需配置 AI 转场 provider：
```bash
cd /home/kai/workspace/FireRed-OpenStoryline && conda activate storyline && \
  python scripts/update_config.py --config ./config.toml \
    --set generate_ai_transition.providers.dashscope.model_name="<model>" && \
  python scripts/update_config.py --config ./config.toml \
    --set generate_ai_transition.providers.dashscope.api_key="<key>"
```

### 取消当前剪辑

```bash
curl -s -X POST "http://127.0.0.1:7860/api/sessions/$SESSION_ID/cancel"
```

### 清空会话历史

```bash
curl -s -X POST "http://127.0.0.1:7860/api/sessions/$SESSION_ID/clear"
```

### 口播视频粗剪

针对演讲/口播类视频，自动去除口头禅、重复表达：
```bash
cd /home/kai/workspace/FireRed-OpenStoryline && conda activate storyline && \
  python .claude/skills/openstoryline-use/scripts/bridge_openstoryline.py \
    --session-id "$SESSION_ID" \
    --base-url http://127.0.0.1:7860 \
    --prompt "这是一个口播视频，请用speech_rough_cut功能自动去除口头禅和重复，然后输出粗剪版本" \
    --lang "zh" --timeout 1800
```

## 故障排查

| 症状 | 原因 | 解决方案 |
|------|------|---------|
| MCP Server 启动失败 | 端口占用 / 依赖缺失 | 换端口 / `pip install -r requirements.txt` |
| API 返回 401 | LLM/VLM API key 无效 | 检查 config.toml 中的 key |
| bridge 超时 | 剪辑时间过长 | 增大 `--timeout`，或检查素材量 |
| 无 output_*.mp4 | 剪辑未完成 / 渲染失败 | 查看 Web 日志中的 render_video 节点 |
| "上一条消息尚未完成" | 上一轮还在执行 | 等待完成或 cancel 后重试 |

## 完成检查清单

每次任务结束前确认：
- [ ] 视频文件存在且非空（`ls -lh output_*.mp4`）
- [ ] SESSION_ID 已告知用户（用于后续继续编辑）
- [ ] 服务进程状态已明确（运行中 / 已按用户要求停止）
- [ ] 如有二次编辑，新 output 文件路径已告知

---
name: zhipu-text
description: >
  智谱AI文生文模型选型与调用指南。当用户需要调用智谱(Zhipu/BigModel)的文本生成模型时使用此skill，
  包括 GLM-5、GLM-4.7、GLM-4.6、GLM-4.5 系列及其免费/轻量变体。
  触发条件：用户提到智谱文生文、GLM文本模型、glm-5、glm-4.7、glm-4.6、glm-4.5、
  智谱对话补全、BigModel chat completions，或需要选择智谱文本模型时。
---

# 智谱 AI 文生文模型 (Text Generation)

## 模型总览

| 模型 | Model ID | 参数规模 | 上下文 | 最大输出 | 定价(输入/输出) |
|---|---|---|---|---|---|
| GLM-5 | `glm-5` | 744B/40B激活 | 200K | 128K | 未公开 |
| GLM-4.7 | `glm-4.7` | 未公开 | 200K | 128K | 未公开 |
| GLM-4.7-FlashX | `glm-4.7-FlashX` | 未公开 | 200K | 128K | 未公开 |
| GLM-4.6 | `glm-4.6` | 355B/32B激活 | 200K | 128K | 未公开 |
| GLM-4.5 | `glm-4.5` | 355B/32B激活 | 128K | 96K | 未公开 |
| GLM-4.5-Air | `glm-4.5-Air` | 106B/12B激活 | 128K | 96K | 未公开 |
| GLM-4.5-X | `glm-4.5-X` | 355B/32B激活 | 128K | 96K | 未公开 |
| GLM-4.5-AirX | `glm-4.5-AirX` | 106B/12B激活 | 128K | 96K | 未公开 |
| **GLM-4.7-Flash** | `glm-4.7-flash` | 30B | 200K | 128K | **免费** |
| **GLM-4.5-Flash** | `glm-4.5-Flash` | - | 128K | 96K | **免费** |
| **GLM-4-Flash-250414** | `GLM-4-Flash-250414` | - | 128K | - | **免费** |

## 模型选型建议

- **旗舰首选**: `glm-5` — Agentic Engineering 定位，编码和Agent任务最强，SWE-bench-Verified 77.8
- **性价比旗舰**: `glm-4.7` — Code Arena 开源第一，HLE 超越 GPT-5.1
- **高速推理**: `glm-4.7-FlashX` — 轻量高速变体
- **成熟稳定**: `glm-4.6` — 代码能力对齐 Claude Sonnet 4，token 消耗比 4.5 减少 30%+
- **多变体灵活**: `glm-4.5` 系列 — 5个变体覆盖不同性能/成本需求
- **免费体验**: `glm-4.7-flash` (30B) — 免费且拥有 200K 上下文，同尺寸 SOTA

## 共同能力

所有文生文模型均支持：
- **思考模式**: 多种推理策略 (`thinking.type`: `enabled`/`disabled`)
- **流式输出**: `stream: true`
- **Function Calling**: 工具集成
- **上下文缓存**: 长对话优化
- **结构化输出**: JSON Schema 约束
- **MCP 支持**: 外部工具集成

## API Key 配置

默认从 `~/.glm/.env` 文件读取：

```
ZHIPU_API_KEY=your_api_key_here
```

获取地址: https://open.bigmodel.cn/usercenter/apikeys

代码中加载：
```python
from dotenv import load_dotenv
import os

load_dotenv(os.path.expanduser("~/.glm/.env"))
api_key = os.environ.get("ZHIPU_API_KEY")
```

## API 调用

**Endpoint**: `POST https://open.bigmodel.cn/api/paas/v4/chat/completions`

**Headers**:
```
Authorization: Bearer {ZHIPU_API_KEY}
Content-Type: application/json
```

**请求体**:
```json
{
  "model": "glm-5",
  "messages": [
    {"role": "system", "content": "你是一个有帮助的助手"},
    {"role": "user", "content": "你好"}
  ],
  "stream": false,
  "temperature": 1.0,
  "max_tokens": 4096
}
```

**启用思考模式**:
```json
{
  "model": "glm-5",
  "messages": [...],
  "thinking": {"type": "enabled"}
}
```

## SDK 调用

**Python (zai-sdk)**:
```python
from zai import ZhipuAI

load_dotenv(os.path.expanduser("~/.glm/.env"))
client = ZhipuAI(api_key=os.environ.get("ZHIPU_API_KEY"))
response = client.chat.completions.create(
    model="glm-5",
    messages=[{"role": "user", "content": "你好"}],
    stream=False
)
print(response.choices[0].message.content)
```

**Python (legacy zhipuai)**:
```python
from zhipuai import ZhipuAI

load_dotenv(os.path.expanduser("~/.glm/.env"))
client = ZhipuAI(api_key=os.environ.get("ZHIPU_API_KEY"))
response = client.chat.completions.create(
    model="glm-5",
    messages=[{"role": "user", "content": "你好"}]
)
```

## 推荐使用场景

- Agentic Coding / 自主编程
- 长链路自主 Agent 任务
- 办公自动化工作流
- 角色扮演 / 剧本生成
- 专业翻译（含小语种）
- 结构化数据抽取
- 客服话术质检

## 文档参考

- 模型文档: https://docs.bigmodel.cn/cn/guide/models/text/glm-5
- API 文档: https://docs.bigmodel.cn/api-reference/模型-api/对话补全
- 体验中心: https://bigmodel.cn/trialcenter/modeltrial/text

---
name: zhipu-humanoid
description: >
  智谱AI角色扮演与拟人模型选型与调用指南。当用户需要调用智谱的角色扮演或心理咨询模型时使用此skill，
  包括 CharGLM-4 和 Emohaa。
  触发条件：用户提到智谱角色扮演、CharGLM、Emohaa、虚拟角色、数字人、NPC、
  心理咨询、情感陪伴、拟人对话、BigModel humanoid，
  或需要角色一致性/情感对话能力时。
---

# 智谱 AI 角色/拟人模型 (Humanoid)

## 模型总览

| 模型 | Model ID | 上下文 | 定价 | 定位 |
|---|---|---|---|---|
| CharGLM-4 | `charglm-4` | 8K | 1元/百万token | 角色扮演专用模型 |
| Emohaa | `emohaa` | 8K | 15元/百万token | 专业心理咨询模型 |

## 模型选型建议

- **角色扮演/虚拟人**: `charglm-4` — 人设一致性强，支持多样人格创建
- **心理咨询/情感支持**: `emohaa` — 基于Hill帮助理论，专业心理咨询技术

---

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

## CharGLM-4

### 核心能力
- 根据人设描述维持角色一致性
- 多轮长记忆对话
- 多样化人格创建
- 复杂情感表达
- 流式输出

### API 调用
```json
{
  "model": "charglm-4",
  "messages": [
    {
      "role": "system",
      "content": "你是一个名叫小雪的温柔女孩，性格开朗，喜欢旅行和美食，说话带有治愈感。"
    },
    {
      "role": "user",
      "content": "小雪，你最近去了哪里旅行呀？"
    }
  ],
  "stream": true
}
```

### 使用场景
- 情感陪伴
- 游戏NPC创建
- 明星/IP数字分身
- 虚拟主播/数字人
- 文字冒险游戏
- 教育培训模拟

---

## Emohaa

### 核心能力
- 专业倾听技术（咨询师级别）
- 情绪状态识别与映射
- 共情能力培养
- 专业心理咨询术语
- Hill帮助理论应用
- 积极引导至乐观心理状态

### 特殊参数 — meta 对象
```json
{
  "model": "emohaa",
  "messages": [
    {"role": "user", "content": "最近工作压力好大，感觉很焦虑"}
  ],
  "meta": {
    "user_info": "28岁，互联网从业者，工作3年",
    "bot_info": "专业心理咨询师，温和耐心，善于倾听",
    "bot_name": "李老师",
    "user_name": "小明"
  },
  "stream": true
}
```

### meta 字段说明
| 字段 | 说明 |
|---|---|
| `user_info` | 用户背景信息（可选） |
| `bot_info` | 咨询师角色定义（可选） |
| `bot_name` | 咨询师名称（可选） |
| `user_name` | 用户标识（可选） |

### 使用场景
- 情感陪伴与支持
- 心理咨询服务
- 情绪识别与管理
- 压力缓解与应对策略
- 人际关系改善

---

## 通用 API 信息

**Endpoint**: `POST https://open.bigmodel.cn/api/paas/v4/chat/completions`

**Headers**:
```
Authorization: Bearer {ZHIPU_API_KEY}
Content-Type: application/json
```

## SDK 调用

```python
from zai import ZhipuAI

load_dotenv(os.path.expanduser("~/.glm/.env"))
client = ZhipuAI(api_key=os.environ.get("ZHIPU_API_KEY"))

# CharGLM-4 角色扮演
response = client.chat.completions.create(
    model="charglm-4",
    messages=[
        {"role": "system", "content": "你是一个智慧的老者，说话富有哲理。"},
        {"role": "user", "content": "人生的意义是什么？"}
    ],
    stream=True
)
for chunk in response:
    print(chunk.choices[0].delta.content, end="")

# Emohaa 心理咨询
response = client.chat.completions.create(
    model="emohaa",
    messages=[
        {"role": "user", "content": "我最近总是失眠"}
    ],
    meta={
        "bot_name": "心理咨询师",
        "user_name": "来访者"
    }
)
```

## 文档参考

- CharGLM-4: https://docs.bigmodel.cn/cn/guide/models/humanoid/charglm-4
- Emohaa: https://docs.bigmodel.cn/cn/guide/models/humanoid/emohaa

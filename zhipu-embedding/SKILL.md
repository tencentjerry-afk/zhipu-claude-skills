---
name: zhipu-embedding
description: >
  智谱AI文本向量模型选型与调用指南。当用户需要调用智谱的Embedding模型时使用此skill，
  包括 Embedding-3 和 Embedding-2。
  触发条件：用户提到智谱向量、Embedding、文本嵌入、语义搜索、向量检索、
  BigModel embedding，或需要将文本转换为向量时。
---

# 智谱 AI 向量模型 (Embedding)

## 模型总览

| 模型 | Model ID | 维度 | 上下文 | 单次最大输入 | 定价 |
|---|---|---|---|---|---|
| Embedding-3 | `embedding-3` | 256-2048 可调 | 8K | 64条/次, 每条≤3072 token | 0.5元/百万token |
| Embedding-2 | `embedding-2` | 1024 固定 | 8K | 每条≤512 token | 0.5元/百万token |

## 模型选型建议

- **推荐**: `embedding-3` — 维度可调，精度更高，单条支持更长文本
- **兼容场景**: `embedding-2` — 固定1024维，适合已有系统兼容

## Embedding-3 维度选择

| 维度 | 适用场景 |
|---|---|
| 2048 (默认) | 最高精度，对准确率要求极高的场景 |
| 1024 | 精度与效率平衡 |
| 512 | 大规模部署，中等精度 |
| 256 | 高实时性要求，存储敏感场景 |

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

**Endpoint**: `POST https://open.bigmodel.cn/api/paas/v4/embeddings`

**Headers**:
```
Authorization: Bearer {ZHIPU_API_KEY}
Content-Type: application/json
```

### 单条文本
```json
{
  "model": "embedding-3",
  "input": "这是一段需要向量化的文本",
  "dimensions": 1024
}
```

### 批量文本
```json
{
  "model": "embedding-3",
  "input": [
    "第一段文本",
    "第二段文本",
    "第三段文本"
  ],
  "dimensions": 1024
}
```

### 响应格式
```json
{
  "object": "list",
  "data": [
    {
      "object": "embedding",
      "embedding": [0.0123, -0.0456, ...],
      "index": 0
    }
  ],
  "model": "embedding-3",
  "usage": {
    "prompt_tokens": 10,
    "total_tokens": 10
  }
}
```

## SDK 调用

**Python**:
```python
from zai import ZhipuAI

load_dotenv(os.path.expanduser("~/.glm/.env"))
client = ZhipuAI(api_key=os.environ.get("ZHIPU_API_KEY"))
response = client.embeddings.create(
    model="embedding-3",
    input=["你好世界", "今天天气不错"],
    dimensions=1024
)
for item in response.data:
    print(f"Index {item.index}: {len(item.embedding)} dims")
```

## 并发限制

| 等级 | 并发数 |
|---|---|
| V0 | 50 |
| V1 | 100 |
| V2 | 300 |
| V3 | 500 |

## 文本重排序 (Reranking)

智谱还提供文本重排序 API，用于对检索结果按相关性重新排序。
- API 文档: https://docs.bigmodel.cn/api-reference/模型-api/文本重排序

## 推荐使用场景

- 高精度语义搜索
- 文档检索与推荐
- RAG (检索增强生成)
- 文本聚类分析
- 情感监测 / 内容分析
- 知识图谱构建
- 异常检测

## 文档参考

- Embedding-3: https://docs.bigmodel.cn/cn/guide/models/embedding/embedding-3
- Embedding-2: https://docs.bigmodel.cn/cn/guide/models/embedding/embedding-2
- API 文档: https://docs.bigmodel.cn/api-reference/模型-api/文本嵌入

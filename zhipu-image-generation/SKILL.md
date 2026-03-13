---
name: zhipu-image-generation
description: >
  智谱AI图像生成模型选型与调用指南。当用户需要调用智谱的文生图模型时使用此skill，
  包括 CogView-4、GLM-Image 及免费的 CogView-3-Flash。
  触发条件：用户提到智谱生图、CogView、GLM-Image、智谱文生图、BigModel image generation、
  或需要用智谱API生成图片时。
---

# 智谱 AI 图像生成模型 (Image Generation)

## 模型总览

| 模型 | Model ID | 参数 | 特点 | 定价 |
|---|---|---|---|---|
| CogView-4 | `cogView-4-250304` | 未公开 | 开源SOTA，支持中文文字渲染，DPG-Bench第一 | 0.06元/次 |
| GLM-Image | `glm-image` | 9B+7B (16B) | 旗舰生图，混合架构，高精度文字渲染 | 0.1元/次 |
| **CogView-3-Flash** | `cogview-3-flash` | 未公开 | 7种分辨率，快速推理 | **免费** |

## 模型选型建议

- **高性价比**: `cogView-4-250304` — 0.06元/次，开源，中文文字渲染能力强
- **最高质量**: `glm-image` — 混合架构(自回归+扩散)，文字渲染精度最高
- **免费使用**: `cogview-3-flash` — 完全免费，7种分辨率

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

## CogView-4

- 首个支持中文文字渲染的开源生图模型
- 用 GLM-4 编码器替代 T5，双语理解
- 支持任意分辨率（混合分辨率训练）
- DPG-Bench 开源第一

### API 调用
```json
{
  "model": "cogView-4-250304",
  "prompt": "一只可爱的猫咪坐在窗台上看雨",
  "size": "1024x1024"
}
```

## GLM-Image

- 混合架构: 9B 自回归组件（语义理解+全局构图）+ 7B DiT 扩散解码器（Glyph Encoder增强）
- 国产芯片训练（华为昇腾 Atlas 800T A2）
- 文字渲染: CVTG-2K Word Accuracy 0.9116, NED 0.9557

### 支持比例
1:1, 3:4, 4:3, 16:9

### 推荐尺寸
1280x1280, 1568x1056, 1056x1568, 1472x1088, 1728x960, 960x1728

### 自定义分辨率
512-2048px，必须是32的倍数

### API 调用
```json
{
  "model": "glm-image",
  "prompt": "商业海报：新品咖啡上市，标题'醇香时光'",
  "size": "1280x1280"
}
```

## CogView-3-Flash (免费)

### 支持分辨率
1024x1024, 768x1344, 864x1152, 1344x768, 1152x864, 1440x720, 720x1440

### API 调用
```json
{
  "model": "cogview-3-flash",
  "prompt": "夕阳下的海边小镇",
  "size": "1024x1024"
}
```

## 通用 API 信息

**同步 Endpoint**: `POST https://open.bigmodel.cn/api/paas/v4/images/generations`
**异步 Endpoint**: `POST https://open.bigmodel.cn/api/paas/v4/async/images/generations`

**Headers**:
```
Authorization: Bearer {ZHIPU_API_KEY}
Content-Type: application/json
```

**响应格式**: 返回图片 URL（需另行下载）

**并发限制**:
| 等级 | 并发数 |
|---|---|
| V0 | 5 |
| V1 | 10 |
| V2 | 15 |
| V3 | 20 |

## SDK 调用

**Python**:
```python
from zai import ZhipuAI

load_dotenv(os.path.expanduser("~/.glm/.env"))
client = ZhipuAI(api_key=os.environ.get("ZHIPU_API_KEY"))
response = client.images.generations(
    model="cogView-4-250304",
    prompt="一只可爱的猫咪"
)
print(response.data[0].url)
```

## 推荐使用场景

- 餐饮/电商带文字促销图
- 商业海报与广告设计
- 游戏素材创作
- 教育科普插画
- 旅游文化宣传
- PPT/演示文稿配图
- 漫画/多格图创作

## 文档参考

- CogView-4: https://docs.bigmodel.cn/cn/guide/models/image-generation/cogview-4
- GLM-Image: https://docs.bigmodel.cn/cn/guide/models/image-generation/glm-image
- API 文档: https://docs.bigmodel.cn/api-reference/模型-api/图像生成

---
name: zhipu-video-generation
description: >
  智谱AI视频生成模型选型与调用指南。当用户需要调用智谱的视频生成模型时使用此skill，
  包括 CogVideoX-3、Vidu 2、Vidu Q1 及免费的 CogVideoX-Flash。
  触发条件：用户提到智谱视频生成、CogVideoX、Vidu、文生视频、图生视频、
  BigModel video generation，或需要用智谱API生成视频时。
---

# 智谱 AI 视频生成模型 (Video Generation)

## 模型总览

| 模型 | Model ID | 分辨率 | 时长 | 帧率 | 定价 |
|---|---|---|---|---|---|
| CogVideoX-3 | `cogvideox-3` | 最高4K | 5s/10s | 30/60fps | 1元/次 |
| Vidu 2 (图生视频) | `vidu2-image` | 720P | 4s | - | 1.25元/次 |
| Vidu 2 (首尾帧) | `vidu2-start-end` | 720P | 4s | - | 1.25元/次 |
| Vidu 2 (参考生成) | `vidu2-reference` | 720P | 4s | - | 2.5元/次 |
| Vidu Q1 (文生视频) | `viduq1-text` | 1080P | 5s | 24fps | 2.5元/次 |
| Vidu Q1 (图生视频) | `viduq1-image` | 1080P | 5s | 24fps | 2.5元/次 |
| Vidu Q1 (首尾帧) | `viduq1-start-end` | 1080P | 5s | 24fps | 2.5元/次 |
| **CogVideoX-Flash** | `cogvideox-flash` | - | - | - | **免费** |

## 模型选型建议

- **最高画质**: `cogvideox-3` — 支持4K、60fps、可带音频、性价比高(1元/次)
- **高质量1080P**: `viduq1-*` — 支持动漫风格，写实/动漫双模式
- **快速低成本**: `vidu2-*` — 速度与质量平衡，比Q1便宜40%
- **参考人物/物体**: `vidu2-reference` — 输入参考图维持风格一致性
- **免费体验**: `cogvideox-flash` — 完全免费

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

## CogVideoX-3

### 特点
- 首尾帧生成，画面稳定清晰
- 运动自然流畅，物理模拟增强
- 指令遵循度高
- 可选音频输出

### API 调用 (文生视频)
```json
{
  "model": "cogvideox-3",
  "prompt": "一只金毛犬在草地上奔跑，阳光明媚",
  "quality": "quality",
  "size": "1920x1080",
  "fps": 30,
  "with_audio": true
}
```

### API 调用 (图生视频)
```json
{
  "model": "cogvideox-3",
  "prompt": "让画面中的人物微笑并挥手",
  "image_url": "https://example.com/first_frame.jpg",
  "quality": "quality",
  "size": "1920x1080"
}
```

### API 调用 (首尾帧)
```json
{
  "model": "cogvideox-3",
  "prompt": "平滑过渡",
  "image_url": ["https://example.com/start.jpg", "https://example.com/end.jpg"],
  "quality": "quality"
}
```

## Vidu 2

### 三种模式
1. **vidu2-image**: 首帧图+文本 → 视频
2. **vidu2-start-end**: 首尾帧 → 视频
3. **vidu2-reference**: 参考图+文本 → 视频（支持人物和物体参考）

### API 调用
```json
{
  "model": "vidu2-image",
  "image_url": "https://example.com/image.jpg",
  "prompt": "让人物转头微笑",
  "duration": 4,
  "size": "1280x720",
  "movement_amplitude": "auto"
}
```

## Vidu Q1

### 特点
- 1080P/24fps 高清
- 支持 `"general"` (写实) 和 `"anime"` (动漫) 两种风格
- 清晰度和细节渲染增强
- 手部畸变和画面抖动减少

### API 调用
```json
{
  "model": "viduq1-text",
  "prompt": "樱花树下，少女回眸微笑",
  "duration": 5,
  "size": "1920x1080",
  "style": "anime",
  "aspect_ratio": "16:9"
}
```

## 通用 API 信息

**异步 Endpoint**: `POST https://open.bigmodel.cn/api/paas/v4/async/videos/generations`
**查询结果**: `GET https://open.bigmodel.cn/api/paas/v4/async-result/{task_id}`

视频生成为异步任务，提交后需轮询结果。

**并发限制**: V0=5, V1=10, V2=15, V3=20

**注意**: 视频URL链接有效期为1天，需及时下载。

## SDK 调用

```python
from zai import ZhipuAI
import time

load_dotenv(os.path.expanduser("~/.glm/.env"))
client = ZhipuAI(api_key=os.environ.get("ZHIPU_API_KEY"))

# 提交异步任务
response = client.videos.generations(
    model="cogvideox-3",
    prompt="海浪拍打沙滩，夕阳西下"
)
task_id = response.id

# 轮询结果
while True:
    result = client.videos.retrieve(task_id)
    if result.task_status == "SUCCESS":
        print(result.video_result[0].url)
        break
    time.sleep(5)
```

## 推荐使用场景

- 电商营销视频
- 旅游宣传片
- 动画短片制作
- 影视/短剧制作
- 广告素材
- 文化旅游推广

## 文档参考

- CogVideoX-3: https://docs.bigmodel.cn/cn/guide/models/video-generation/cogvideox-3
- Vidu 2: https://docs.bigmodel.cn/cn/guide/models/video-generation/vidu2
- Vidu Q1: https://docs.bigmodel.cn/cn/guide/models/video-generation/viduq1
- API 文档: https://docs.bigmodel.cn/api-reference/模型-api/视频生成异步

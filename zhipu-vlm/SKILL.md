---
name: zhipu-vlm
description: >
  智谱AI视觉语言模型(VLM)选型与调用指南。当用户需要调用智谱的多模态视觉理解模型时使用此skill，
  包括图片理解、视频理解、文档OCR解析、手机自动化等能力。
  涵盖 GLM-4.6V、GLM-4.1V-Thinking、GLM-OCR、AutoGLM-Phone 及其免费变体。
  触发条件：用户提到智谱视觉模型、图片理解、视频分析、VLM、GLM-4.6V、GLM-4.1V、
  GLM-OCR、AutoGLM、智谱多模态、BigModel vision，或需要图文/视频理解能力时。
---

# 智谱 AI 视觉语言模型 (VLM)

## 模型总览

| 模型 | Model ID | 参数 | 输入 | 上下文 | 定价 |
|---|---|---|---|---|---|
| GLM-4.6V | `glm-4.6v` | 106B/12B激活 | 视频+图片+文本+文件 | 128K | 付费 |
| GLM-4.6V-FlashX | `glm-4.6v-FlashX` | 9B | 视频+图片+文本+文件 | 128K | 付费 |
| GLM-4.1V-Thinking | `glm-4.1v-thinking` | 10B | 视频+图片+文本 | 64K | 付费 |
| GLM-4.1V-Thinking-FlashX | `glm-4.1v-thinking-FlashX` | 10B | 视频+图片+文本 | 64K | 2元/百万token |
| GLM-OCR | `glm-ocr` | 0.9B | PDF/JPG/PNG | - | 0.2元/百万token |
| AutoGLM-Phone | `autoglm-phone` | - | 屏幕截图 | 20K | 限时免费 |
| **GLM-4.6V-Flash** | `glm-4.6v-flash` | - | 视频+图片+文本+文件 | 128K | **免费** |
| **GLM-4.1V-Thinking-Flash** | `glm-4.1v-thinking-flash` | - | 图片+视频+文本 | - | **免费** |
| **GLM-4V-Flash** | `glm-4v-flash` | - | 文本+图片 | - | **免费** |

## 模型选型建议

- **旗舰多模态**: `glm-4.6v` — 图片/视频/文件全能，30+评测SOTA
- **轻量高速**: `glm-4.6v-FlashX` (9B) — 超越 Qwen3-VL-8B
- **深度推理**: `glm-4.1v-thinking` — 内置思维链，数学/科学/GUI任务强
- **文档解析**: `glm-ocr` (0.9B) — 极低成本OCR，1元≈2000页A4
- **手机控制**: `autoglm-phone` — 自然语言控制Android设备
- **免费体验**: `glm-4.6v-flash` / `glm-4v-flash`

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

## GLM-4.6V 系列

### 能力
- 深度思考模式（可开关）
- 原生多模态 Function Calling
- 流式输出 / 上下文缓存
- MCP 工具（物体识别、图片搜索、图像处理）

### 限制
- 不能同时处理文件+视频+图片（三者选其一或二）

### API 调用
```json
{
  "model": "glm-4.6v",
  "messages": [
    {
      "role": "user",
      "content": [
        {"type": "text", "text": "描述这张图片"},
        {"type": "image_url", "image_url": {"url": "https://example.com/image.jpg"}}
      ]
    }
  ],
  "stream": false,
  "thinking": {"type": "enabled"}
}
```

### 视频输入
```json
{
  "model": "glm-4.6v",
  "messages": [
    {
      "role": "user",
      "content": [
        {"type": "text", "text": "总结视频内容"},
        {"type": "video_url", "video_url": {"url": "https://example.com/video.mp4"}}
      ]
    }
  ]
}
```

### Base64 图片
```json
{
  "type": "image_url",
  "image_url": {"url": "data:image/png;base64,{BASE64_DATA}"}
}
```

## GLM-4.1V-Thinking

### 特有能力
- 内置思维链推理（默认开启）
- 视觉定位 (Visual Grounding) — 语言到图像区域精确对齐
- GUI Agent — 界面理解与自动化操作
- 前端代码生成 — 从设计稿到 React 代码

### 使用场景
- 图表分析与数据提取
- 数学/科学题目解答
- GUI 自动化（界面导航、任务执行）
- 视觉设计转代码

## GLM-OCR

### 技术规格
- 参数: 0.9B（轻量级）
- OmniDocBench V1.5: 94.62 (SOTA)
- PDF 吞吐: 1.86页/秒，图片: 0.67张/秒
- 文件限制: 单图≤10MB，PDF≤50MB，最多100页

### 输出格式
- 纯文本 / Markdown / JSON（结构化） / HTML（表格）

### 支持语言
中文、英文、法语、西班牙语、俄语、德语、日语、韩语等

### API Endpoint
`POST https://open.bigmodel.cn/api/paas/v4/layout_parsing`

## AutoGLM-Phone

### 功能
- 通过自然语言指令自动控制 Android 设备
- 支持 50+ 主流中文 App
- 操作: 启动应用、点击、输入、滑动、长按、双击、返回、回主页

### 环境要求
- Python 3.10+，ADB，ADB Keyboard
- Android 7.0+ 设备，开启开发者模式和 USB 调试

### API Base URL
`https://open.bigmodel.cn/api/paas/v4`

## 推荐使用场景

- **图片理解**: OCR、发票/文档识别、表格解析、产品属性识别、质量缺陷检测
- **视频分析**: 内容标注、关键帧提取、事件时间线、场景分割、监控分析
- **文档问答**: 跨页逻辑重建、自然语言文档查询、多文档比较分析
- **GUI Agent**: 界面自动化、Web 任务执行
- **手机自动化**: 外卖点餐、商品购买、出行服务、新闻浏览

## 文档参考

- GLM-4.6V: https://docs.bigmodel.cn/cn/guide/models/vlm/glm-4.6v
- GLM-4.1V-Thinking: https://docs.bigmodel.cn/cn/guide/models/vlm/glm-4.1v-thinking
- GLM-OCR: https://docs.bigmodel.cn/cn/guide/models/vlm/glm-ocr
- AutoGLM-Phone: https://docs.bigmodel.cn/cn/guide/models/vlm/autoglm-phone

---
name: zhipu-audio
description: >
  智谱AI语音模型选型与调用指南。当用户需要调用智谱的语音相关模型时使用此skill，
  包括文本转语音(TTS)、声音克隆、语音识别(ASR)、端到端语音对话、实时音视频对话。
  涵盖 GLM-TTS、GLM-TTS-Clone、GLM-ASR-2512、GLM-4-Voice、GLM-Realtime。
  触发条件：用户提到智谱语音、TTS、ASR、语音合成、语音识别、声音克隆、
  实时对话、GLM-TTS、GLM-Voice、GLM-Realtime、BigModel audio，
  或需要语音合成/识别/对话能力时。
---

# 智谱 AI 语音模型 (Audio/Voice)

## 模型总览

| 模型 | Model ID | 类型 | 输入 | 输出 | 定价 |
|---|---|---|---|---|---|
| GLM-TTS | `glm-tts` | 文本转语音 | 文本 | 音频 | 未公开 |
| GLM-TTS-Clone | `glm-tts-clone` | 声音克隆 | 音频样本 | 声音ID | 未公开 |
| GLM-ASR-2512 | `glm-asr-2512` | 语音识别 | 音频 | 文本 | 未公开 |
| GLM-4-Voice | `glm-4-voice` | 端到端语音对话 | 音频+文本 | 音频 | 80元/百万token |
| GLM-Realtime | `glm-realtime` | 实时音视频对话 | 视频+音频+文本 | 音频 | 按分钟计费 |
| GLM-Realtime-Flash | `glm-realtime-flash` | 实时(轻量) | 视频+音频+文本 | 音频 | 音频0.18/视频1.20 元/分钟 |
| GLM-Realtime-Air | `glm-realtime-air` | 实时(高性能) | 视频+音频+文本 | 音频 | 音频0.30/视频2.10 元/分钟 |

## 模型选型建议

- **标准TTS**: `glm-tts` — 7种音色，首帧延迟≤400ms，支持流式
- **个性化音色**: `glm-tts-clone` — 3秒样本克隆声音，可用于TTS
- **语音转文字**: `glm-asr-2512` — 多语言+方言，CER 0.0717
- **语音聊天**: `glm-4-voice` — 端到端语音对话，可控情感/语调/语速
- **实时交互**: `glm-realtime` — WebSocket实时音视频，支持打断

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

## GLM-TTS

### 音色列表
| 音色ID | 说明 |
|---|---|
| `tong-tong` | 默认女声 |
| `xiao-chen` | 男声 |
| `chui-chui` | 女声 |
| `jam` | 男声 |
| `kazi` | 男声 |
| `douji` | 女声 |
| `luodo` | 男声 |

### 技术规格
- 架构: text2token LLM + token2wav 扩散模型，GRPO 强化学习训练
- 音频格式: WAV, PCM
- 编码: Base64（流式）
- 采样率: 24,000 Hz
- 首帧延迟: ≤400ms

### API 调用
```json
{
  "model": "glm-tts",
  "input": "今天天气真不错，适合出去走走。",
  "voice": "tong-tong",
  "speed": 1.0,
  "volume": 1.0,
  "response_format": "wav",
  "stream": true
}
```

### Python SDK
```python
from zai import ZhipuAI

load_dotenv(os.path.expanduser("~/.glm/.env"))
client = ZhipuAI(api_key=os.environ.get("ZHIPU_API_KEY"))
response = client.audio.speech.create(
    model="glm-tts",
    input="你好，很高兴认识你",
    voice="tong-tong"
)
response.stream_to_file("output.wav")
```

---

## GLM-TTS-Clone

### 功能
- 仅需3秒语音样本即可克隆说话人特征
- 保留个人语音节奏、停顿习惯、语气词
- 支持演讲、对话、播报、叙述等风格
- 克隆的声音ID可用于 GLM-TTS 合成

### API Endpoint
`POST https://open.bigmodel.cn/api/paas/v4/voice/clone`

### 参数
- `model`: "glm-tts-clone"
- `voice_name`: 自定义音色名称
- `file_id`: 上传的音频文件ID
- `text`: 参考文本（可选）

---

## GLM-ASR-2512

### 技术规格
- 输入限制: 最大 25MB，最长 30 秒
- CER: 0.0717
- 支持流式和非流式

### 语言支持
- 中文: 普通话 + 方言（四川话、粤语、闽南语、吴语）
- 外语: 英语（美式/英式）、法语、德语、日语、韩语、西班牙语、阿拉伯语等
- 支持中英混合、专业术语

### API Endpoint
`POST https://open.bigmodel.cn/api/paas/v4/audio/transcriptions`

### 请求格式
`multipart/form-data`

```python
response = client.audio.transcriptions.create(
    model="glm-asr-2512",
    file=open("audio.wav", "rb"),
    stream=False
)
print(response.text)
```

---

## GLM-4-Voice

### 技术规格
- 上下文: 8K tokens
- 最大输出: 4K tokens
- 音频格式: WAV, Base64, 单声道, 16bit, 44100Hz
- 语言: 中文（普通话）、英语

### 特有能力
- 可定制情感、语调、语速、方言
- 多轮对话支持
- 响应包含 `audio` 对象（base64数据 + 过期时间 + ID）

### API 调用
```json
{
  "model": "glm-4-voice",
  "messages": [
    {
      "role": "user",
      "content": [
        {"type": "text", "text": "用开心的语气说：今天是个好日子"}
      ]
    }
  ]
}
```

---

## GLM-Realtime

### 技术规格
- 协议: WebSocket (`wss://open.bigmodel.cn/api/paas/v4/realtime`)
- 最大输出: 1,024 tokens
- 上下文: 音频 8K tokens (~20轮), 视频 32K tokens
- 音频输入: WAV/PCM, 16kHz, 单声道, 16bit
- 音频输出: PCM, 24kHz, 单声道, 16bit
- VAD模式: Server VAD（自动检测）/ Client VAD（手动控制）

### 变体价格
| 变体 | 参数 | 音频(元/分钟) | 视频(元/分钟) |
|---|---|---|---|
| Flash (9B) | `glm-realtime-flash` | 0.18 | 1.20 |
| Air (32B) | `glm-realtime-air` | 0.30 | 2.10 |

### 特有能力
- 实时用户打断
- Function Call / 工具调用
- 清唱能力
- 屏幕共享阅读文档
- 摄像头表情/物体识别
- 对话记忆（约2分钟）

### 会话配置
```json
{
  "temperature": 0.7,
  "input_audio_noise_reduction": "near_field",
  "max_response_output_tokens": 1024,
  "chat_mode": "audio"
}
```

---

## 推荐使用场景

- **TTS**: 智能客服、有声书、交互助手、教育朗读
- **声音克隆**: 个人音色品牌、多角色有声书、广告配音
- **ASR**: 会议实时转写、客服质检、视频字幕、医疗录入
- **语音对话**: 虚拟形象陪伴、智能导游、英语教学
- **实时交互**: 口语练习纠音、实时翻译、模拟面试、智能眼镜/机器人

## 文档参考

- GLM-TTS: https://docs.bigmodel.cn/cn/guide/models/sound-and-video/glm-tts
- GLM-TTS-Clone: https://docs.bigmodel.cn/cn/guide/models/sound-and-video/glm-tts-clone
- GLM-ASR-2512: https://docs.bigmodel.cn/cn/guide/models/sound-and-video/glm-asr-2512
- GLM-4-Voice: https://docs.bigmodel.cn/cn/guide/models/sound-and-video/glm-4-voice
- GLM-Realtime: https://docs.bigmodel.cn/cn/guide/models/sound-and-video/glm-realtime

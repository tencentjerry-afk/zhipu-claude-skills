# Zhipu AI Claude Code Skills

智谱 AI 全模型 Claude Code Skill 集合，按官方文档分类整理。

## Skills 列表

| Skill | 目录 | 覆盖模型 |
|---|---|---|
| 文生文 | `zhipu-text/` | GLM-5, GLM-4.7, GLM-4.6, GLM-4.5 系列 |
| 视觉语言 | `zhipu-vlm/` | GLM-4.6V, GLM-4.1V-Thinking, GLM-OCR, AutoGLM-Phone |
| 图像生成 | `zhipu-image-generation/` | CogView-4, GLM-Image, CogView-3-Flash |
| 视频生成 | `zhipu-video-generation/` | CogVideoX-3, Vidu 2, Vidu Q1, CogVideoX-Flash |
| 语音 | `zhipu-audio/` | GLM-TTS, GLM-TTS-Clone, GLM-ASR, GLM-4-Voice, GLM-Realtime |
| 向量 | `zhipu-embedding/` | Embedding-3, Embedding-2 |
| 角色/拟人 | `zhipu-humanoid/` | CharGLM-4, Emohaa |

## 安装

将 skill 目录复制到 `~/.claude/skills/` 下即可：

```bash
cp -r zhipu-* ~/.claude/skills/
```

## API Key 配置

```bash
mkdir -p ~/.glm
cp config/.env.example ~/.glm/.env
# 编辑 ~/.glm/.env 填入你的 API Key
```

获取 API Key: https://open.bigmodel.cn/usercenter/apikeys

## 数据来源

基于 [智谱 AI 官方文档](https://docs.bigmodel.cn) 整理。

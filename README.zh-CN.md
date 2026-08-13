# Skill Recorder Analyzer

**将一次 Skill Recorder 会话转化为可复用的智能体 Skill。**

**语言：** [English](README.md) · 简体中文 · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português (Brasil)](README.pt-BR.md) · [Русский](README.ru.md) · [Italiano](README.it.md)

Skill Recorder Analyzer 是一个仅包含指令的 `SKILL.md`，供能够检查本地文件和图像的智能体使用。它读取录制的工作会话，重建用户意图和有序工作流，并将观察到的操作流程转化为可复用、经过泛化的 Skill。

本项目分析已有的会话数据，**不是**屏幕录制器，也不是操作回放引擎。它与 Microsoft、GitHub 或 Hermes Agent 没有隶属关系。

## 功能

- 读取会话时间线、可选的旁白、事件流和必要的屏幕关键帧。
- 交叉核对应用、窗口标题、URL、剪贴板变化和终端命令。
- 将用户真正的目标与无关的界面活动、录制噪声区分开。
- 输出包含意图、置信度、证据和有序步骤的结构化分析。
- 将一次具体录制泛化为可复用的 `SKILL.md`，把固定值替换成变量，并优先使用原生 API、CLI 和文件工具。

## 工作方式

1. 将 `bundle.json` 作为主要时间线读取。
2. 使用 `narration.json`，以用户明确表达的目标为分析依据。
3. 检查 `events.jsonl`，获取准确的 URL、命令、应用切换和剪贴板细节。
4. 仅在存在歧义时查看必要的屏幕关键帧。
5. 交叉关联证据，过滤无关活动，并描述真实工作流。
6. 提供经过泛化的 `SKILL.md`，包含可复用输入、边界情况和输出规则。

## 预期的会话目录结构

| 路径 | 用途 |
| --- | --- |
| `session.json` | 会话元数据，例如平台和时长 |
| `bundle.json` | 有序时间线和关联的关键帧 |
| `events.jsonl` | 原始应用、浏览器、剪贴板和终端事件 |
| `narration.json` | 可选的语音旁白转写文本 |
| `frames/` | 提取出的屏幕关键帧 |
| `video.json` | 可选的屏幕视频元数据 |
| `analysis.json` | 已存在的分析结果（如有） |

## 安装

将 `SKILL.md` 放入你的智能体所使用的 skills 目录。例如：

```bash
# Codex 风格的 skills 目录
mkdir -p ~/.codex/skills/skill-recorder-analyzer
curl -fsSL https://raw.githubusercontent.com/linming413589901/skill-recorder-analyzer/main/SKILL.md \
  -o ~/.codex/skills/skill-recorder-analyzer/SKILL.md
```

对于其他智能体，请将同一个 `SKILL.md` 文件放入其文档指定的 skills 目录。

## 使用示例

```text
分析这个 Skill Recorder 会话：/path/to/session
```

```text
将这个录制的工作流转换成可复用的 SKILL.md，并泛化其中的具体项目细节。
```

## 输出内容

分析结果包括：

- 简短标题和一句话意图；
- 意图置信度及基于证据的理由；
- 包含应用、证据引用和置信度的有序步骤；
- 包含输入处理和输出要求的可复用 Skill 流程。

## 隐私与安全

录制会话可能包含窗口标题、URL、剪贴板预览、屏幕截图、终端命令和语音旁白。在分享会话或要求智能体处理之前，请先检查会话内容。不要录制或发布密码、API key、访问令牌、私密文档或其他机密信息。

本仓库只包含指令文件，不包含任何录屏会话或用户数据。Skill 本身不会上传数据，但用于分析会话的智能体或服务可能会按照自身的设置和政策处理这些文件。

## 限制

- 会话应符合预期的 Skill Recorder 目录结构，否则需要手动映射输入。
- 录制不完整或缺少旁白时，用户意图和隐藏的业务规则可能存在歧义。
- 屏幕录制能显示发生了什么，但不一定能说明为什么这样做是正确的；对于重要或有后果的操作，请先审阅生成的 Skill。

## 来源说明

分析方法基于 Microsoft 开源的 [Skill Recorder](https://github.com/microsoft/skill-recorder) 项目，提示词由 Hermes Agent Skill 改编而来。本仓库提供的是分析器 Skill，不是 Skill Recorder 应用本身。

## 许可证

MIT。许可证声明见 [`SKILL.md`](SKILL.md)。

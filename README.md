<div align="center">

# PobBot

**随身本地优先 AI 工作台：玻璃盒 Markdown 笔记库 · iPhone / Mac 双端对称 · 本机离线模型 + BYOK + 远程桌面 ACP 算力**

[![Status](https://img.shields.io/badge/Stage-Early%20Access%20%2F%20Public%20Beta-111111?style=flat-square)](#当前阶段说明)
[![Platforms](https://img.shields.io/badge/Platforms-iOS%2017%2B%20%7C%20macOS%2015%2B-333333?style=flat-square)](#下载与试用)
[![Releases](https://img.shields.io/github/v/release/jqlong17/pobbot?include_prereleases&style=flat-square&color=111111)](https://github.com/jqlong17/pobbot/releases)

[简体中文](./README.md) · [English](./README.en.md) · [更新日志 (CHANGELOG)](./CHANGELOG.md) · [官网 pobbot.com](https://pobbot.com) · [问题反馈 (Issues)](https://github.com/jqlong17/pobbot/issues)

</div>

---

> **说明**：本仓库为 **PobBot** 的官方公开发布与版本归档仓库（产品介绍、更新日志、安装包分发与 Issue 反馈）。PobBot 客户端与核心引擎为原生商业独立软件（Rust + SwiftUI），源码暂不开源。

## 当前阶段说明

PobBot 目前处于 **Early Access / Public Beta** 高频迭代阶段：核心架构与日常工作流已跑通，但部分边缘场景与细节体验仍在持续打磨与修 Bug 中。我们选择公开迭代节奏与 [CHANGELOG](./CHANGELOG.md)，欢迎通过 [Bug 反馈模板](https://github.com/jqlong17/pobbot/issues/new?template=bug_report.yml) 一起把产品打磨稳定。

## 为什么做 PobBot？

- **玻璃盒 · 数据永远属于你**：所有助手档案、长期记忆与对话记录均以标准可读 Markdown 存于你自己的本地或 iCloud 文件夹（`PobBotVault`），随时可用 Obsidian、VS Code 或任意文本编辑器打开，绝不锁死在云端黑盒数据库里。
- **iPhone 与 Mac 双端对称**：共享同一套 Rust 内核与「雅纸 · 松烟墨」SwiftUI 界面，助手配置、对话记录、API 凭据与远程宿主档案经 iCloud 跨端无缝同步。
- **三模混合算力，随场景自由切换**：
  1. **自带 API Key（BYOK）**：直连 DeepSeek、Gemini、OpenAI、Claude、Ollama 及任意 OpenAI / Anthropic 兼容服务商，密钥仅存于 Apple 系统钥匙串；
  2. **本机离线小模型（零网可用）**：内置基于 `llama.cpp`（Metal GPU）的按需下载端侧引擎，支持 **MNN-Pocket 0.3B（Q4_1 · 约 183 MB）**，飞机与无网环境下仍可离线流式对话；
  3. **远程 AI 宿主（ACP / SSH）**：在手机上通过二维码一键配对家里的 Mac 或 Linux 工作站，直接驱动桌面端完整 AI 编程与执行代理（支持图片与文件附件透传、工具调用透明展示与后台断点续传）。

## 产品演示（即将上线）

> 我们将使用完全隔离的合成示例数据录制 1080p 中英文实机演示视频并同步至 `pobbot.com/bot/` 与本页：
> - 场景 1：玻璃盒 Markdown Vault 与 iPhone / Mac 跨端同步
> - 场景 2：手机远程连接桌面 ACP 宿主与多模态传图协作
> - 场景 3：飞行模式下运行本机离线模型（MNN-Pocket 0.3B）
> - 场景 4：会议语音副驾与结构化记忆沉淀

## 免费试用与 Pro 方案

PobBot 坚持**核心个人生产力永久免费、不锁死任何用户已有数据**：

| 能力 | PobBot Free（永久免费） | PobBot Pro |
| :--- | :---: | :---: |
| iPhone & Mac 完整本地 Markdown Vault（可读可导出） | 支持 | 支持 |
| iCloud 跨端笔记库与对话同步 | 支持 | 支持 |
| 自带 API Key（BYOK）直连各大模型 & 自定义服务商 | 支持 | 支持 |
| 本机离线小模型（MNN-Pocket 0.3B · 按需下载） | 支持 | 支持 |
| 基础语音输入与本地快捷对话 | 支持 | 支持 |
| 专属助手数量 | 最多 2 个 | 无限制 |
| 远程算力宿主（ACP / SSH 挂载 Mac / Linux 工作站） | — | 支持 |
| 会议语音副驾完整闭环与记忆自动演化 | — | 支持 |
| GitHub 笔记包一键分享/拉取 & 远程 MCP 服务器 | — | 支持 |

- **跨端权益同步**：在 iPhone 上通过 App Store（StoreKit 2）订阅或买断 Pro 后，macOS 客户端自动通过 iCloud 钥匙串同步解锁；macOS 公证版 DMG 也支持独立 License Key 离线激活。
- **不锁死老数据**：无论是否续费，你的本地 Markdown 文件、历史对话与已有助手永远完全可读、可导出。

## 下载与试用

- **iOS（iPhone / iPad，iOS 17+）**：当前通过 TestFlight 内测分发，正式版上架 App Store 后将第一时间在本页更新直达链接。
- **macOS（Apple Silicon，macOS 15+）**：即将随 Beta 里程碑在 [GitHub Releases](https://github.com/jqlong17/pobbot/releases) 提供经 Apple Developer ID 签名与公证的 `.dmg` 安装包与 SHA-256 校验值。

## 反馈与支持

- 遇到 Bug 或异常闪退：请提交 [Bug Report](https://github.com/jqlong17/pobbot/issues/new?template=bug_report.yml)
- 产品建议与新能力投票：请提交 [Feature Request](https://github.com/jqlong17/pobbot/issues/new?template=feature_request.yml)
- 安全与隐私漏洞私密上报：请参阅 [SECURITY.md](./SECURITY.md)

## 开源致谢

PobBot 本机离线推理能力基于以下优秀开源项目构建（按需下载权重，遵循其各自开源协议）：
- [llama.cpp](https://github.com/ggml-org/llama.cpp)（MIT License）
- [MNN-Pocket-0.3B](https://huggingface.co/taobao-mnn/MNN-Pocket-0.3B)（Apache-2.0 License）

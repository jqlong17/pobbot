<div align="center">

# PobBot

**Local-First Personal AI Workbench: Glass-Box Markdown Vault · Symmetric iPhone & Mac Apps · On-Device Offline LLM + BYOK + Remote ACP Hosts**

[![Status](https://img.shields.io/badge/Stage-Early%20Access%20%2F%20Public%20Beta-111111?style=flat-square)](#early-access-notice)
[![Platforms](https://img.shields.io/badge/Platforms-iOS%2017%2B%20%7C%20macOS%2015%2B-333333?style=flat-square)](#download--beta-access)
[![Releases](https://img.shields.io/github/v/release/jqlong17/pobbot?include_prereleases&style=flat-square&color=111111)](https://github.com/jqlong17/pobbot/releases)

[简体中文](./README.md) · [English](./README.en.md) · [Changelog](./CHANGELOG.md) · [Website pobbot.com](https://pobbot.com) · [Issues](https://github.com/jqlong17/pobbot/issues)

</div>

---

> **Note**: This is the official public release, changelog, and issue-tracking repository for **PobBot**. The native iOS/macOS applications and Rust core are proprietary commercial software; source code is not published here.

## Early Access Notice

PobBot is currently in **Early Access / Public Beta**. Core workflows are live and iterated rapidly, while edge cases and UI polish are actively being stabilized. Follow our release cadence in [CHANGELOG.md](./CHANGELOG.md) or file issues via [Bug Report](https://github.com/jqlong17/pobbot/issues/new?template=bug_report.yml).

## Why PobBot?

- **Glass-Box Local-First Vault**: Every assistant profile, memory note, and conversation lives as plain Markdown in your own local or iCloud folder (`PobBotVault`). Open it anytime with Obsidian, VS Code, or any editor—zero lock-in.
- **Symmetric iPhone & Mac Experience**: Powered by a shared Rust core and a unified SwiftUI paper-inspired design system, keeping assistants, chats, credentials, and host profiles in sync via iCloud.
- **Three Compute Modes in One Place**:
  1. **Bring Your Own Key (BYOK)**: Direct calls to DeepSeek, Gemini, OpenAI, Claude, Ollama, and custom OpenAI/Anthropic-compatible endpoints with keys stored strictly in Apple Keychain.
  2. **On-Device Offline LLM**: Built-in `llama.cpp` (Metal GPU) runtime with on-demand download of **MNN-Pocket 0.3B (Q4_1, ~183 MB)** for true airplane-mode streaming chat.
  3. **Remote AI Hosts (ACP / SSH)**: Pair your Mac or Linux workstation via QR code to run full desktop AI agents from your phone with multimodal image/file forwarding, transparent tool traces, and background turn recovery.

## Feature Demos (Coming Soon)

> 1080p bilingual demos recorded strictly with isolated synthetic mock data will be published to `pobbot.com/bot/` and embedded here once the current Beta bug-fix pass concludes.

## Free Tier & PobBot Pro

Core personal workflows are **free forever**, and your existing data is never locked behind a paywall:

| Capability | PobBot Free | PobBot Pro |
| :--- | :---: | :---: |
| Full local Markdown Vault on iPhone & Mac | Included | Included |
| iCloud Vault & conversation sync | Included | Included |
| BYOK model providers & custom endpoints | Included | Included |
| On-device offline LLM (MNN-Pocket 0.3B) | Included | Included |
| Basic voice input | Included | Included |
| Dedicated assistants | Up to 2 | Unlimited |
| Remote Compute Hosts (ACP / SSH) | — | Included |
| Meeting Voice Copilot & memory evolution | — | Included |
| GitHub Note Packs & Remote MCP servers | — | Included |

- **Cross-device unlock**: Subscribing or purchasing Lifetime Pro on iOS (StoreKit 2) automatically unlocks macOS via iCloud Keychain; standalone macOS DMG builds also support offline License Key activation.

## Download & Beta Access

- **iOS (iOS 17+)**: Distributed via TestFlight during Early Access; App Store link will be posted upon public launch.
- **macOS (Apple Silicon, macOS 15+)**: Apple Developer ID signed and notarized `.dmg` builds with SHA-256 checksums will be published under [GitHub Releases](https://github.com/jqlong17/pobbot/releases).

## Security & Support

- Bug reports: [Open a Bug Report](https://github.com/jqlong17/pobbot/issues/new?template=bug_report.yml)
- Feature requests: [Open a Feature Request](https://github.com/jqlong17/pobbot/issues/new?template=feature_request.yml)
- Security disclosures: See [SECURITY.md](./SECURITY.md)

## Open-Source Acknowledgements

On-device offline inference is powered by:
- [llama.cpp](https://github.com/ggml-org/llama.cpp) (MIT License)
- [MNN-Pocket-0.3B](https://huggingface.co/taobao-mnn/MNN-Pocket-0.3B) (Apache-2.0 License)
